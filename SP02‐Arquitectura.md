# SP02 · Diseño arquitectónico

Cambios de arquitectura de **Wine Music (Vinilos)** en el sprint 2. La arquitectura base (MVVM + Repository + Service Adapter con casos de uso, Hilt y Compose) es la misma del [diseño del sprint 1](SP01-Arquitectura); aquí se describe lo que se agrega sobre ella. Los diagramas están en inglés, igual que el código; los de componentes y paquetes usan notación UML 2.5, y lo nuevo del sprint aparece **resaltado en durazno** con el estereotipo `«new»`.

**Novedades del sprint:** la selección de perfil (onboarding) y las prácticas de desempeño (dispatchers, caché y micro-optimizaciones; ver [Desempeño](#desempeño-anr-memoria-y-micro-optimizaciones)).

**Selección de perfil (onboarding).** No es una HU del backlog (HU01–HU08), sino un habilitador transversal: las HU de coleccionista (crear álbum, agregar tracks, comentar, favoritos) necesitan saber quién usa la app. Entre el splash y el catálogo, la app pregunta «¿Cómo quieres ingresar?»:

- **Visitante** entra directo al catálogo de álbumes.
- **Coleccionista** pasa por «¿Quién eres?», escoge su perfil de la lista de `GET /collectors` (con búsqueda por nombre o correo) y continúa.

| Decisión | Motivo |
|---|---|
| El rol **no se recuerda**: cada vez que se abre la app se vuelve a preguntar. | Así lo definió el equipo; facilita las demostraciones y las pruebas con ambos perfiles. |
| La sesión vive **solo en memoria** (sin DataStore ni SharedPreferences). | Si el proceso muere, se vuelve a preguntar el perfil. No hay datos que migrar ni limpiar. |
| El ícono para cambiar de perfil desde las pantallas principales queda para una fase 2. | Fuera del alcance del sprint. `SessionRepository.clear()` ya existe para ese uso. |

| Patrón | Clases nuevas del sprint 2 |
|---|---|
| MVVM | `RoleSelectionScreen` + `RoleSelectionViewModel`, `CollectorPickerScreen` + `CollectorPickerViewModel`, `SessionViewModel` (en `ui.navigation`) |
| Casos de uso | `ObserveSessionUseCase`, `SelectVisitorUseCase`, `SelectCollectorUseCase` (y se reutiliza `GetCollectorsUseCase`) |
| Repository | `SessionRepository` / `InMemorySessionRepository` |
| Service Adapter | Sin cambios: se reutiliza `CollectorApi` (`GET /collectors`) |

---

## Diagrama de componentes (UML)

![Vinilos – UML Component Diagram (Sprint 2)](images/component-diagram-sp02.png)

> Diagrama en PlantUML: la fuente editable está en `uml/component-diagram-sp02.puml` y la imagen en `images/` de este repositorio de la wiki. El del sprint 1 se conserva sin cambios en `uml/component-diagram.puml`.

Es una **vista de componentes pura**: solo componentes, interfaces provistas («lollipop») y requeridas («socket») y dependencias `«use»` e `«inject»`. A diferencia de la versión anterior, **no tiene nodos** (dispositivo, servidor, nube), porque esos elementos son de un diagrama de despliegue. El backend y los servidores de imágenes aparecen como componentes externos (`«external»`) que proveen las interfaces REST y HTTPS.

**Qué cambia respecto al sprint 1**

1. *Navigation* ahora arranca en **Onboarding Screens** (`RoleSelection`, `CollectorPicker`) y, al terminar, pasa a las *Compose Screens* de siempre. `MainScreen` incluye `SessionViewModel`, que observa la sesión.
2. Las pantallas de onboarding requieren la misma interfaz `StateFlow<UiState<T>>` + funciones de evento que proveen los *ViewModels*: no hay un camino especial para ellas.
3. Los *Use Cases* suman `ObserveSession`, `SelectVisitor` y `SelectCollector`, que requieren la interfaz **`SessionRepository`**.
4. **Session Store** (`InMemorySessionRepository`, `@Singleton`) provee `SessionRepository`. Guarda la sesión en un `StateFlow<UserSession?>` y vive lo que vive el proceso. No sale del dispositivo ni usa la red.
5. El *DI Container* suma `SessionModule`, que enlaza `SessionRepository` con `InMemorySessionRepository`. Está en un módulo propio para poder reemplazarlo en pruebas.
6. La lista de «¿Quién eres?» viaja por el mismo camino que la pestaña Coleccionistas: `GetCollectorsUseCase` → `CollectorRepository` → `CollectorApi` → `GET /collectors`.
7. **Repository Cache** (`RepositoryCache`, `@Singleton`) provee las listas y los detalles ya cargados. Los *Repositories* la consultan antes de usar el *Service Adapter*.
8. **Coroutine Dispatchers** proveen `CoroutineDispatcher` (`@IoDispatcher`, `@DefaultDispatcher`). Los requieren los *Repositories* (red, parseo y mapeo en IO) y los *Use Cases* (orden y cruces en Default). Los entrega el *DI Container* con el nuevo `DispatchersModule`.
9. El *Image Loader* (Coil) queda configurado en `WineMusicApp` con caché de memoria y de disco acotadas y decodificación RGB_565.

| Componente nuevo o cambiado | Interfaz que provee | Interfaz que requiere |
|---|---|---|
| Onboarding Screens | Lo que ve el usuario | `StateFlow<UiState<T>>` |
| ViewModels | + `onVisitorSelect()`, `onQueryChange()`, `onCollectorSelect()`, `onContinue()`, `session` | `invoke()` de los casos de uso |
| Use Cases | + `ObserveSessionUseCase`, `SelectVisitorUseCase`, `SelectCollectorUseCase` | + `SessionRepository` |
| Session Store | `SessionRepository`: `session`, `selectVisitor()`, `selectCollector()`, `clear()` | — |
| Repository Cache | Listas y detalles en caché (`albums`, `albumDetails`, `artists`, `collectors`, `clear()`, `invalidateAlbums()`) | — |
| Coroutine Dispatchers | `CoroutineDispatcher` (`@IoDispatcher`, `@DefaultDispatcher`) | — |
| Repositories | (sin cambios) | + caché, + `@IoDispatcher` |
| DI Container | + `SessionModule`, + `DispatchersModule` | — |

## Diagrama de paquetes (UML)

![Vinilos – UML Package Diagram (Sprint 2)](images/package-diagram-sp02.png)

> Diagrama en PlantUML: la fuente editable está en `uml/package-diagram-sp02.puml` y la imagen en `images/` de este repositorio de la wiki. El del sprint 1 se conserva sin cambios en `uml/package-diagram.puml`.

**Qué cambia respecto al sprint 1**

- Paquete nuevo **`ui.onboarding`**, importado por `ui.navigation` (que lo usa como destino inicial). Importa `ui.common` (`UiState`), `ui.components` (vistas de carga, error, vacío y sin resultados) y `ui.theme` (colores y tipografía nuevos).
- Las clases de sesión entran en los paquetes que ya existían: `UserSession` en `domain.model`, `SessionRepository` en `domain.repository`, los tres casos de uso en `domain.usecase`, `InMemorySessionRepository` en `data.repository` y `SessionModule` en `di`.
- Paquetes nuevos de desempeño: **`domain.coroutines`** (calificadores de dispatcher, importado por `domain.usecase`, `data.repository` y `di`), **`data.cache`** (`RepositoryCache`, importado por `data.repository` y por la raíz para `onTrimMemory`) y **`util`** (`fastMap` y `fastForEach`, importado por mappers, casos de uso y el detalle de álbum).
- La regla de dependencias se mantiene: `ui.onboarding` solo importa `domain` (casos de uso y modelos), **nunca `data`**, y todas las flechas internas siguen apuntando hacia `domain`.

| Paquete | Clases nuevas | Responsabilidad |
|---|---|---|
| `ui.onboarding` | `RoleSelectionScreen`, `RoleSelectionContent`, `RoleSelectionViewModel`, `CollectorPickerScreen`, `CollectorPickerContent`, `CollectorPickerViewModel`, `CollectorPickerUiState` | «¿Cómo quieres ingresar?» y «¿Quién eres?» |
| `ui.navigation` | `SessionViewModel`; rutas `OnboardingGraph`, `RoleSelectionRoute`, `CollectorPickerRoute` | Grafo de onboarding y regreso al onboarding si no hay sesión |
| `ui.theme` | `Terracotta`, `RecordGreen`, `RecordBlack`, `RecordGroove`, `SleeveText`, `LabelMono` | Colores y rótulo monoespaciado del diseño |
| `domain.model` | `UserSession` (`Visitor`, `Collector`) | Quién usa la app |
| `domain.repository` | `SessionRepository` | Contrato de la sesión |
| `domain.usecase` | `ObserveSessionUseCase`, `SelectVisitorUseCase`, `SelectCollectorUseCase` | Acciones sobre la sesión |
| `data.repository` | `InMemorySessionRepository` | Sesión en memoria (`@Singleton`) |
| `di` | `SessionModule` | `@Binds` de `SessionRepository` |

---

## Diagrama de clases

### Selección de perfil

```mermaid
classDiagram
    direction TB
    class RoleSelectionScreen {
        <<Composable>>
        +RoleSelectionScreen(onVisitorSelected, onCollectorClick, viewModel)
        +RoleSelectionContent(onVisitorClick, onCollectorClick)
    }
    class RoleSelectionViewModel {
        <<HiltViewModel>>
        -selectVisitor: SelectVisitorUseCase
        +onVisitorSelect()
    }
    class CollectorPickerScreen {
        <<Composable>>
        +CollectorPickerScreen(onBack, onCollectorSelected, viewModel)
        +CollectorPickerContent(uiState, onBack, onQueryChange, onCollectorSelect, onContinue, onRetry)
    }
    class CollectorPickerViewModel {
        <<HiltViewModel>>
        -getCollectors: GetCollectorsUseCase
        -selectCollector: SelectCollectorUseCase
        -savedStateHandle: SavedStateHandle
        +uiState: StateFlow~CollectorPickerUiState~
        +loadCollectors()
        +onQueryChange(value)
        +onCollectorSelect(collectorId)
        +onContinue() Boolean
    }
    class CollectorPickerUiState {
        +collectors: UiState~List~Collector~~
        +totalCount: Int
        +query: String
        +selected: Collector?
        +canContinue: Boolean
    }
    class SessionViewModel {
        <<HiltViewModel>>
        +session: StateFlow~UserSession?~
    }
    class UserSession {
        <<sealed interface>>
    }
    class Visitor {
        <<data object>>
    }
    class SessionCollector["UserSession.Collector"] {
        +id: Int
        +name: String
        +email: String
    }
    class SessionRepository {
        <<interface>>
        +session: StateFlow~UserSession?~
        +selectVisitor()
        +selectCollector(collector)
        +clear()
    }
    class InMemorySessionRepository {
        <<Singleton>>
        -_session: MutableStateFlow~UserSession?~
    }
    class ObserveSessionUseCase {
        +invoke() StateFlow~UserSession?~
    }
    class SelectVisitorUseCase {
        +invoke()
    }
    class SelectCollectorUseCase {
        +invoke(collector)
    }
    class GetCollectorsUseCase {
        +invoke() List~Collector~
    }

    RoleSelectionScreen ..> RoleSelectionViewModel
    CollectorPickerScreen ..> CollectorPickerViewModel : collectAsStateWithLifecycle
    CollectorPickerViewModel ..> CollectorPickerUiState : emits
    RoleSelectionViewModel ..> SelectVisitorUseCase
    CollectorPickerViewModel ..> GetCollectorsUseCase
    CollectorPickerViewModel ..> SelectCollectorUseCase
    SessionViewModel ..> ObserveSessionUseCase
    ObserveSessionUseCase ..> SessionRepository
    SelectVisitorUseCase ..> SessionRepository
    SelectCollectorUseCase ..> SessionRepository
    InMemorySessionRepository ..|> SessionRepository
    SessionRepository ..> UserSession
    Visitor ..|> UserSession
    SessionCollector ..|> UserSession
```

**Cómo funciona «¿Quién eres?»**

| Paso | Clase | Qué hace |
|---|---|---|
| 1. Cargar | `CollectorPickerViewModel` | En `init` llama a `GetCollectorsUseCase` (`GET /collectors`, ordenado por nombre). Los errores se traducen a `ErrorType` como en el resto de la app. |
| 2. Buscar | `CollectorPickerViewModel` | `combine` de la lista cargada, la búsqueda y la selección. Filtra por nombre o correo sin distinguir mayúsculas ni tildes (`Normalizer`). No vuelve a llamar a la API. |
| 3. Seleccionar | `CollectorPickerViewModel` | Guarda el id en `SavedStateHandle`, junto con la búsqueda, para que sobrevivan a la rotación. Si una búsqueda oculta al coleccionista elegido, la selección se borra. |
| 4. Continuar | `CollectorPickerViewModel` | `onContinue()` solo actúa con selección: llama a `SelectCollectorUseCase`, que guarda `UserSession.Collector(id, name, email)`. El botón dice «Continuar como {nombre}» y está deshabilitado sin selección (`canContinue`). |
| 5. Pintar | `CollectorPickerContent` | Buscador, lista con avatar de iniciales y radio (accesible como `Role.RadioButton` dentro de un `selectableGroup`), y pie con el botón. |

| Estado | Lo que ve el usuario | `testTag` |
|---|---|---|
| Selección de rol | Ilustración, lema y las opciones Visitante y Coleccionista | `role_selection`, `role_visitor`, `role_collector` |
| Cargando | Indicador de carga | `loading_view` |
| Error de red o del servidor | Mensaje según `ErrorType` y «Reintentar» | `error_view`, `retry_button` |
| Sin coleccionistas | Estado vacío | `empty_view` |
| Búsqueda sin resultados | Mensaje con la búsqueda y opción de limpiarla | `no_results_view`, `clear_search_button` |
| Datos | Buscador, lista y botón | `collector_picker`, `collector_search`, `collector_list`, `collector_row_{id}`, `collector_continue`, `back_button` |

---

## Navegación

El onboarding es un **grafo anidado** (`OnboardingGraph`) y es el destino inicial de la app. Al terminar, se navega al catálogo quitando el onboarding de la pila (`popUpTo<OnboardingGraph> { inclusive = true }`), así el botón atrás en el catálogo sale de la app.

```mermaid
flowchart LR
    START(("Start")) --> RS
    subgraph OnboardingGraph
        RS["RoleSelectionRoute<br/>How do you want to enter?"]
        CP["CollectorPickerRoute<br/>Who are you?"]
        RS -- "Collector" --> CP
        CP -- "Back" --> RS
    end
    RS -- "Visitor · selectVisitor()" --> A["AlbumsRoute<br/>HU01 Catalog"]
    CP -- "Continue · selectCollector()" --> A
    A -- "taps an album" --> D["AlbumDetailRoute(albumId)<br/>HU02 Detail"]
    A <-- "bottom bar" --> R["ArtistsRoute<br/>HU03 Artists"]
    A <-- "bottom bar" --> C["CollectorsRoute"]
    A -. "session == null (process death)" .-> RS
```

- La barra inferior no aparece en el onboarding, porque solo se muestra en las pestañas principales.
- **Muerte del proceso:** si Android cierra la app en segundo plano, Navigation restaura las pantallas, pero la sesión en memoria se pierde. `MainScreen` lo detecta en un solo lugar (un `LaunchedEffect` sobre la sesión) y vuelve a «¿Cómo quieres ingresar?» limpiando la pila.
- El botón atrás de «¿Quién eres?» y del detalle de álbum ignora un segundo toque mientras la pantalla se cierra (`dropUnlessResumed`), para que un doble toque no deje la pantalla en blanco.

---

## Secuencias

### Ingresar como coleccionista

```mermaid
sequenceDiagram
    actor U as User
    participant RS as RoleSelectionScreen
    participant CP as CollectorPickerScreen
    participant VM as CollectorPickerViewModel
    participant UC as GetCollectorsUseCase
    participant S as SessionRepository
    participant B as BackVynils

    U->>RS: opens the app (after the splash)
    U->>RS: taps "Coleccionista"
    RS->>CP: navigate(CollectorPickerRoute)
    CP->>VM: hiltViewModel() · init
    VM-->>CP: Loading
    VM->>UC: invoke()
    UC->>B: GET /collectors
    B-->>UC: 200 · collectors
    UC-->>VM: List<Collector> sorted by name
    VM-->>CP: Success (all collectors)
    U->>CP: types "monsalve"
    CP->>VM: onQueryChange("monsalve")
    VM-->>CP: filtered list (accent and case insensitive, no API call)
    U->>CP: taps "Jaime Monsalve"
    CP->>VM: onCollectorSelect(id)
    VM-->>CP: button "Continuar como Jaime Monsalve" enabled
    U->>CP: taps the button
    CP->>VM: onContinue()
    VM->>S: selectCollector(collector)
    CP->>CP: navigate(AlbumsRoute) · popUpTo(OnboardingGraph, inclusive)
    Note over VM,B: If GET /collectors fails → UiState.Error with "Reintentar"; the button stays disabled
```

Ingresar como visitante es más corto: «Visitante» llama a `SelectVisitorUseCase` (`UserSession.Visitor`) y navega al catálogo sin pedir nada al backend.

---

## Pruebas del sprint para el onboarding

| Nivel | Clases |
|---|---|
| Unitarias | `InMemorySessionRepositoryTest`, `RoleSelectionViewModelTest`, `CollectorPickerViewModelTest` (carga, error, filtros, selección, selección borrada por la búsqueda, continuar, rotación) |
| Compose (sin backend) | `RoleSelectionContentTest`, `CollectorPickerContentTest` |
| E2E (Compose sobre `MainActivity`) | `OnboardingVisitorE2ETest`, `OnboardingCollectorE2ETest` (backend real), `OnboardingCollectorErrorE2ETest` (500 y reintento, sin red, lista vacía con `FakeBackendRule`) |
| Kraken | `ONB-enter-as-visitor.feature`, `ONB-enter-as-collector.feature` |

Como la app ahora siempre abre en el onboarding, las E2E de HU01–HU03 empiezan con `enterAsVisitor()` y los escenarios Kraken con `When I tap the element with id "role_visitor"`.

---

## Trazabilidad

| Funcionalidad | Pantalla y ViewModel | Caso de uso | Repository · Service Adapter | Endpoint | Ruta |
|---|---|---|---|---|---|
| Selección de rol | `RoleSelectionScreen` · `RoleSelectionViewModel` | `SelectVisitorUseCase` | `SessionRepository.selectVisitor()` | — | `RoleSelectionRoute` |
| Perfil de coleccionista | `CollectorPickerScreen` · `CollectorPickerViewModel` | `GetCollectorsUseCase`, `SelectCollectorUseCase` | `CollectorRepository.getCollectors()` · `CollectorApi.getCollectors()`; `SessionRepository.selectCollector()` | `GET /collectors` | `CollectorPickerRoute` |
| Sesión en toda la app | `MainScreen` · `SessionViewModel` | `ObserveSessionUseCase` | `SessionRepository.session` | — | `OnboardingGraph` |

La documentación técnica completa está en [`docs/App-technical-documentation.md`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/docs/App-technical-documentation.md) (sección «Habilitador transversal: selección de perfil»).

## Desempeño: ANR, memoria y micro-optimizaciones

Cambios de diseño del sprint para cumplir las prácticas de desempeño de la iteración 2. El detalle, con el código antes y después, está en [SP02 · Micro-optimizaciones](SP02‐Micro‐optimizaciones).

| Práctica | Diseño | Clases |
|---|---|---|
| Evitar ANRs | Los dispatchers se inyectan con calificadores. Los repositorios hacen la red, el parseo y el mapeo en IO, y los casos de uso ordenan y cruzan listas en Default. | `DispatcherQualifiers`, `DispatchersModule`, `*RepositoryImpl`, `Get*UseCase` |
| Memoria | Hay una caché en memoria compartida por los repositorios (listas y `LruCache` de detalles), liberada en `onTrimMemory`, y las imágenes usan la caché de Coil con RGB_565. | `RepositoryCache`, `WineMusicApp` |
| Micro-optimizaciones | Los ciclos son indexados (`fastMap`, `fastForEach`), los mapas usan claves `int` (`SparseArrayCompat`), el orden no crea copias y los valores derivados se calculan una vez. | `FastCollections`, `GetArtistsUseCase`, `GetAlbumDetailUseCase`, `Album` |

```mermaid
sequenceDiagram
    participant VM as AlbumListViewModel (main)
    participant UC as GetAlbumsUseCase
    participant R as AlbumRepositoryImpl
    participant C as RepositoryCache
    participant API as AlbumApi (Retrofit)
    VM->>UC: invoke()
    UC->>R: getAlbums()
    R->>C: albums?
    alt already cached
        C-->>R: List<Album>
    else first time
        R->>API: getAlbums() on IO dispatcher
        API-->>R: List<AlbumDto>
        R->>R: fastMap toDomain() on IO
        R->>C: albums = result
    end
    R-->>UC: List<Album>
    UC->>UC: sortedWith(CASE_INSENSITIVE) on Default
    UC-->>VM: List<Album>
```

## Decisiones de diseño

- **Sesión como repositorio del dominio.** `SessionRepository` es una interfaz en `domain`, igual que los repositorios de datos. Si más adelante se quiere recordar el perfil (DataStore), solo cambia la implementación en `data` y el `@Binds` de `SessionModule`; pantallas, ViewModels y casos de uso no cambian.
- **Un solo lugar decide si hay sesión.** `MainScreen` observa la sesión y vuelve al onboarding cuando es `null` fuera de él. Las pantallas no revisan la sesión una por una.
- **Onboarding como grafo anidado.** Agrupa las dos pantallas y permite sacarlas de la pila con un solo `popUpTo`.
- **Búsqueda en memoria y estado que sobrevive a la rotación.** La búsqueda y la selección viven en `SavedStateHandle`; el filtro se calcula con `combine` sobre la lista cargada, como en HU01 y HU03.
- **Sin colores fijos en las pantallas.** Los colores del diseño (terracota, verde de la funda, negro del disco) se definieron en `ui.theme`; la fila seleccionada usa terracota translúcido para que funcione también en tema oscuro.
- **Compatibilidad con API 21.** No se usan APIs nuevas de Android: la ilustración del vinilo se dibuja con `Canvas` (sin imágenes) y el filtro sin tildes usa `java.text.Normalizer`.
