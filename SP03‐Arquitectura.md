# SP03 · Diseño arquitectónico

Arquitectura de **Wine Music (Vinilos)** al cierre del MVP, con las 8 HU (HU01–HU08). La base sigue siendo la misma de los sprints anteriores: MVVM + Repository + Service Adapter con casos de uso, Hilt y Compose (ver el diseño del [sprint 1](SP01-Arquitectura) y del [sprint 2](SP02‐Arquitectura)). Aquí se describe lo que se agrega en el sprint 3.

Los diagramas están en inglés, igual que el código. Los de componentes y paquetes usan notación UML 2.5, y lo nuevo del sprint aparece **resaltado en durazno** con el estereotipo `«new»`.

**Novedades del sprint:**
- [HU06 · Detalle de coleccionista](#hu06--detalle-de-coleccionista);
- [HU07 · Crear un álbum](#hu07--crear-un-álbum) y [HU08 · Asociar tracks a un álbum](#hu08--asociar-tracks-a-un-álbum), las primeras HU que **escriben** en el backend (`POST`).

## Cobertura de las 8 HU

| HU | Pantalla | Diagrama de clases | Componentes y paquetes |
|---|---|---|---|
| HU01 · Catálogo de álbumes | `AlbumListScreen` | [SP01 · Arquitectura](SP01-Arquitectura) | Este sprint (Query Screens · `ui.album.list`) |
| HU02 · Detalle de álbum | `AlbumDetailScreen` | [SP01 · Arquitectura](SP01-Arquitectura) | Este sprint (Query Screens · `ui.album.detail`) |
| HU03 · Listado de artistas | `ArtistListScreen` | [SP01 · Arquitectura](SP01-Arquitectura) | Este sprint (Query Screens · `ui.artist`) |
| HU04 · Detalle de artista | `ArtistDetailScreen` | [SP02 · Arquitectura › HU04](SP02‐Arquitectura#hu04--detalle-de-artista) | Este sprint (Query Screens · `ui.artist.detail`) |
| HU05 · Listado de coleccionistas | `CollectorListScreen` | [SP02 · Arquitectura › HU05](SP02‐Arquitectura#hu05--listado-de-coleccionistas) | Este sprint (Query Screens · `ui.collector`) |
| HU06 · Detalle de coleccionista | `CollectorDetailScreen` | [Esta página](#hu06--detalle-de-coleccionista) | Collector Detail Screen · `ui.collector.detail` |
| HU07 · Crear un álbum | `AlbumCreateScreen` | [Esta página](#hu07--crear-un-álbum) | Album Create Screen · `ui.album.create` |
| HU08 · Asociar tracks | `AddTrackSheet` | [Esta página](#hu08--asociar-tracks-a-un-álbum) | Add Track Sheet · `ui.album.track` |

Los diagramas de componentes y de paquetes de esta página cubren las 8 HU. Los de los sprints anteriores se conservan sin cambios.

## Decisiones del sprint

| Decisión | Motivo |
|---|---|
| El detalle de coleccionista hace **tres llamadas en paralelo**: `GET /collectors/{id}`, `GET /collectors/{id}/albums` y el catálogo (`GET /albums`, normalmente desde la caché). | `GET /collectors/{id}` no trae el álbum de cada comentario ni el precio y el estado de la colección. El catálogo se usa para encontrar el álbum de cada comentario; si falla, el detalle se muestra igual, sin el álbum en los comentarios. |
| El cruce comentario → álbum usa `SparseArrayCompat` y corre en el dispatcher Default. | Es trabajo de CPU sobre listas: se saca del hilo principal (ANR) y se evita el *boxing* de las claves `Int` (micro-optimización). |
| Las HU de escritura **invalidan la caché del catálogo** (`RepositoryCache.invalidateAlbums()`) después de un `POST` exitoso. | El álbum o el track nuevo deben verse en el catálogo y en el detalle sin reiniciar la app. |
| El formulario de HU07 valida en el ViewModel (`AlbumCreateUiState.fieldErrors`) y muestra solo los errores de los campos que el usuario ya tocó (`touched`). | El botón se deshabilita desde el inicio sin llenar la pantalla de errores antes de que el usuario escriba. |
| La fecha y la duración guardan **solo los dígitos**, y `MaskedDigitsTransformation` dibuja las barras (dd/mm/aaaa) y los dos puntos (mm:ss). | El teclado numérico basta, y el cursor no salta al escribir. |
| Género y sello son `enum` con su `apiValue` (`AlbumGenre`, `RecordLabel`). | El backend valida el texto exacto (`Classical`, `Sony Music`…); la app nunca envía un valor fuera de la lista. |
| HU08 es una **hoja inferior** (`AddTrackSheet`) dentro del detalle del álbum, no una pantalla aparte. | El usuario ve el álbum y su tracklist mientras agrega el track. El ViewModel de la hoja comparte el id del álbum con el del detalle (`ALBUM_ID_KEY`). |
| Tras crear un álbum, «Agregar tracks» navega a `AlbumDetailRoute(albumId, openAddTrack = true)`. | La hoja de HU08 se abre al llegar: así se conectan HU07 y HU08 sin una ruta nueva. |
| Los botones «Crear álbum» y «Agregar track» se muestran solo si la sesión es `UserSession.Collector`. | Los ViewModels del catálogo y del detalle ya observan la sesión (`ObserveSessionUseCase`) desde el sprint 2. |

| Patrón | Clases nuevas del sprint 3 |
|---|---|
| MVVM | `CollectorDetailScreen` + `CollectorDetailViewModel`; `AlbumCreateScreen` + `AlbumCreateViewModel` + `AlbumCreateUiState`; `AddTrackSheet` + `AddTrackViewModel` + `AddTrackUiState` |
| Casos de uso | `GetCollectorDetailUseCase`, `CreateAlbumUseCase`, `AddTrackUseCase` |
| Repository | `CollectorRepository`: nuevos `getCollector(id)` y `getCollectorAlbums(id)`. `AlbumRepository`: nuevos `createAlbum(newAlbum)` y `addTrack(albumId, newTrack)` |
| Service Adapter | `CollectorApi`: `GET collectors/{id}` y `GET collectors/{id}/albums`. `AlbumApi`: `POST albums` y `POST albums/{id}/tracks`. DTO nuevos: `AlbumRequestDto`, `TrackRequestDto`, `CollectorAlbumDto` y `CommentDto` |

---

## Diagrama de componentes (UML)

![Vinilos – UML Component Diagram (Sprint 3)](images/component-diagram-sp03.png)

> Diagrama en PlantUML: la fuente editable está en `uml/component-diagram-sp03.puml` y la imagen en `images/` de este repositorio de la wiki. Los de los sprints 1 y 2 se conservan en `uml/component-diagram.puml` y `uml/component-diagram-sp02.puml`.

Es una **vista de componentes pura**: solo componentes, interfaces provistas («lollipop») y requeridas («socket») y dependencias `«use»` e `«inject»`, sin nodos de despliegue. El backend y los servidores de imágenes aparecen como componentes externos (`«external»`).

**Qué cambia respecto al sprint 2**

1. Las pantallas de consulta de HU01–HU05 se agrupan en **Query Screens**. Las tres pantallas nuevas son componentes propios: **Collector Detail Screen** (HU06), **Album Create Screen** (HU07) y **Add Track Sheet** (HU08).
2. *Navigation* usa Collector Detail Screen (desde la lista de coleccionistas) y Album Create Screen (desde el catálogo). Add Track Sheet no tiene ruta propia: la usa el detalle del álbum, que está dentro de Query Screens.
3. Las tres pantallas nuevas requieren la misma interfaz `StateFlow<UiState<T>>` + funciones de evento que proveen los *ViewModels*. El formulario y la hoja usan un estado propio (`AlbumCreateUiState`, `AddTrackUiState`) que incluye el envío y su error.
4. Los *Use Cases* suman `GetCollectorDetail`, `CreateAlbum` y `AddTrack`. `GetCollectorDetail` requiere dos repositorios (coleccionistas y álbumes) y el dispatcher Default.
5. El **Service Adapter** (resaltado) es el cambio principal: por primera vez envía datos (`POST`). Por eso la interfaz REST con BackVynils pasa de «HTTP GET» a «HTTP GET and POST».
6. **Repository Cache** sigue proveyendo las listas y los detalles, y ahora los *Repositories* también la invalidan (`invalidateAlbums()`) después de crear un álbum o un track.
7. El *DI Container* no cambia: los casos de uso y ViewModels nuevos se inyectan por constructor, y las APIs y repositorios ya estaban enlazados.

| Componente nuevo o cambiado | Interfaz que provee | Interfaz que requiere |
|---|---|---|
| Collector Detail Screen | Lo que ve el usuario | `StateFlow<UiState<CollectorDetail>>`, `AsyncImage` |
| Album Create Screen | Lo que ve el usuario | `StateFlow<AlbumCreateUiState>`, `AsyncImage` (vista previa de la portada) |
| Add Track Sheet | Lo que ve el usuario | `StateFlow<AddTrackUiState>` |
| ViewModels | + `loadCollector()`, `on…Change()`, `onFieldBlur()`, `submit()`, `save()`, `reset()` | `invoke()` de los casos de uso |
| Use Cases | + `GetCollectorDetailUseCase`, `CreateAlbumUseCase`, `AddTrackUseCase` | `CollectorRepository`, `AlbumRepository`, `@DefaultDispatcher` |
| Repositories | + `getCollector()`, `getCollectorAlbums()`, `createAlbum()`, `addTrack()` | `suspend API calls`, caché (`invalidateAlbums()`), `@IoDispatcher` |
| Service Adapter | + `getCollector()`, `getCollectorAlbums()`, `createAlbum()`, `addTrack()` | `Call.Factory` |

## Diagrama de paquetes (UML)

![Vinilos – UML Package Diagram (Sprint 3)](images/package-diagram-sp03.png)

> Diagrama en PlantUML: la fuente editable está en `uml/package-diagram-sp03.puml` y la imagen en `images/` de este repositorio de la wiki. Cada paquete de `ui` indica la HU que implementa.

**Qué cambia respecto al sprint 2**

- Paquete nuevo **`ui.collector.detail`** (HU06), importado por `ui.navigation`. Importa `ui.common`, `ui.components` (secciones de ficha y `RatingStars`), `ui.theme` y `util` (`fastForEach`).
- Paquete nuevo **`ui.album.create`** (HU07), importado por `ui.navigation`. Importa `ui.common` y `ui.components` (`MaskedDigitsTransformation`, `DetailTopBar`, botones).
- Paquete nuevo **`ui.album.track`** (HU08), importado por `ui.album.detail`, que abre la hoja. A su vez importa `ui.album.detail` para leer `ALBUM_ID_KEY`: los dos ViewModels comparten el argumento de la misma entrada de navegación. Esta dependencia mutua es intencional y queda dentro de `ui.album`.
- `ui.components` suma `RatingStars` (calificación de los comentarios en HU06) y `MaskedDigitsTransformation` (fecha y duración en HU07 y HU08).
- La regla de dependencias se mantiene: los paquetes nuevos de `ui` solo importan `domain` (casos de uso y modelos), **nunca `data`**, y todas las flechas internas siguen apuntando hacia `domain`.

| Paquete | Clases nuevas | Responsabilidad |
|---|---|---|
| `ui.collector.detail` | `CollectorDetailScreen`, `CollectorDetailContent`, `CollectorDetailViewModel` | HU06: contacto, favoritos, colección y comentarios |
| `ui.album.create` | `AlbumCreateScreen`, `AlbumCreateContent`, `AlbumCreateActions`, `AlbumCreateViewModel`, `AlbumCreateUiState`, `AlbumField` | HU07: formulario de creación y confirmación |
| `ui.album.track` | `AddTrackSheet`, `AddTrackContent`, `AddTrackViewModel`, `AddTrackUiState` | HU08: hoja para agregar un track |
| `ui.components` | `RatingStars`, `MaskedDigitsTransformation` | Calificación con estrellas; máscara de dígitos para fecha y duración |
| `ui.navigation` | Rutas `CollectorDetailRoute(collectorId)`, `AlbumCreateRoute`; `AlbumDetailRoute` suma `openAddTrack` | Navegación a las pantallas nuevas |
| `domain.model` | `CollectorDetail`, `CollectorAlbum`, `CollectorAlbumStatus`, `CollectorReview`, `NewAlbum`, `RecordLabel`, `NewTrack` | Datos del detalle del coleccionista y de lo que se crea |
| `domain.usecase` | `GetCollectorDetailUseCase`, `CreateAlbumUseCase`, `AddTrackUseCase` | Detalle del coleccionista con el álbum de cada comentario; crear álbum; agregar track |
| `data.remote.dto` | `AlbumRequestDto`, `TrackRequestDto`, `CollectorAlbumDto`, `CommentDto` | Cuerpos de los `POST` y respuestas del coleccionista |
| `data.mapper` | `CollectorDto.toDetail()`, `CollectorAlbumDto.toDomain()`, `NewAlbum.toRequest()`, `NewTrack.toTrackRequest()` | Conversión entre DTO y modelos |

---

## Diagrama de clases

### HU06 · Detalle de coleccionista

```mermaid
classDiagram
    direction TB
    class CollectorDetailScreen {
        <<Composable>>
        +CollectorDetailScreen(onBack, onArtistClick, onAlbumClick, viewModel)
        +CollectorDetailContent(uiState, onBack, onRetry, onArtistClick, onAlbumClick)
    }
    class CollectorDetailViewModel {
        <<HiltViewModel>>
        -collectorId: Int
        -getCollectorDetail: GetCollectorDetailUseCase
        +uiState: StateFlow~UiState~CollectorDetail~~
        +loadCollector()
    }
    class GetCollectorDetailUseCase {
        -collectorRepository: CollectorRepository
        -albumRepository: AlbumRepository
        -defaultDispatcher: CoroutineDispatcher
        +invoke(collectorId) CollectorDetail
        -catalogOrEmpty() List~Album~
    }
    class CollectorRepository {
        <<interface>>
        +getCollectors() List~Collector~
        +getCollector(collectorId) CollectorDetail
        +getCollectorAlbums(collectorId) List~CollectorAlbum~
    }
    class CollectorRepositoryImpl {
        -api: CollectorApi
        -cache: RepositoryCache
        -ioDispatcher: CoroutineDispatcher
    }
    class AlbumRepository {
        <<interface>>
        +getAlbums() List~Album~
    }
    class CollectorApi {
        <<Retrofit>>
        +getCollectors() List~CollectorDto~
        +getCollector(id) CollectorDto
        +getCollectorAlbums(id) List~CollectorAlbumDto~
    }
    class CollectorDetail {
        +collector: Collector
        +favoriteArtists: List~Artist~
        +albums: List~CollectorAlbum~
        +reviews: List~CollectorReview~
    }
    class CollectorAlbum {
        +id: Int
        +price: Int
        +status: CollectorAlbumStatus
        +album: Album
    }
    class CollectorReview {
        +id: Int
        +description: String
        +rating: Int
        +album: Album?
    }
    class CollectorAlbumStatus {
        <<enumeration>>
        ACTIVE
        INACTIVE
    }
    class RatingStars {
        <<Composable>>
        +RatingStars(rating, modifier)
    }

    CollectorDetailScreen --> CollectorDetailViewModel
    CollectorDetailScreen ..> RatingStars
    CollectorDetailViewModel --> GetCollectorDetailUseCase
    GetCollectorDetailUseCase --> CollectorRepository
    GetCollectorDetailUseCase --> AlbumRepository
    CollectorRepositoryImpl ..|> CollectorRepository
    CollectorRepositoryImpl --> CollectorApi
    GetCollectorDetailUseCase ..> CollectorDetail
    CollectorDetail *-- CollectorAlbum
    CollectorDetail *-- CollectorReview
    CollectorAlbum --> CollectorAlbumStatus
```

**Estados de la pantalla y `testTag`:**

| Estado | Qué se ve |
|---|---|
| Cargando | Indicador de carga (`loading_view`) |
| Error de red o del servidor | Mensaje según `ErrorType` y «Reintentar» (`error_view`, `retry_button`) |
| Coleccionista inexistente (404) | «No encontramos lo que buscas», sin «Reintentar» (`not_found_view`) |
| Datos | Contacto, favoritos (abren HU04), colección con precio y estado (abre HU02) y comentarios con estrellas y su álbum (`collector_detail_body`, `collector_name`, `favorite_item_{id}`, `collector_album_{id}`, `collector_review_{id}`) |
| Secciones vacías | Mensaje en cada sección sin datos |

### HU07 · Crear un álbum

```mermaid
classDiagram
    direction TB
    class AlbumCreateScreen {
        <<Composable>>
        +AlbumCreateScreen(onBack, onAddTracks, onViewAlbum, onNotNow, viewModel)
        +AlbumCreateContent(uiState, actions)
    }
    class AlbumCreateActions {
        +onCoverChange, onNameChange, onReleaseDateChange
        +onGenreChange, onRecordLabelChange, onDescriptionChange
        +onFieldBlur, onSubmit, onBack, onAddTracks
    }
    class AlbumCreateViewModel {
        <<HiltViewModel>>
        -createAlbum: CreateAlbumUseCase
        +uiState: StateFlow~AlbumCreateUiState~
        +onCoverChange(value)
        +onNameChange(value)
        +onReleaseDateChange(value)
        +onGenreChange(value)
        +onRecordLabelChange(value)
        +onDescriptionChange(value)
        +onFieldBlur(field)
        +submit()
    }
    class AlbumCreateUiState {
        +cover, name, releaseDate, description: String
        +genre: AlbumGenre?
        +recordLabel: RecordLabel?
        +fieldErrors: Map~AlbumField, Int~
        +touched: Set~AlbumField~
        +isSubmitting: Boolean
        +submitError: UiState.Error?
        +createdAlbumId: Int?
        +visibleErrors: Map~AlbumField, Int~
        +canSubmit: Boolean
    }
    class AlbumField {
        <<enumeration>>
        COVER
        NAME
        RELEASE_DATE
        GENRE
        RECORD_LABEL
        DESCRIPTION
    }
    class CreateAlbumUseCase {
        -repository: AlbumRepository
        +invoke(newAlbum) Album
    }
    class AlbumRepository {
        <<interface>>
        +createAlbum(newAlbum) Album
    }
    class AlbumRepositoryImpl {
        -api: AlbumApi
        -cache: RepositoryCache
        -ioDispatcher: CoroutineDispatcher
    }
    class AlbumApi {
        <<Retrofit>>
        +createAlbum(body: AlbumRequestDto) AlbumDto
    }
    class NewAlbum {
        +name, cover, releaseDate, description: String
        +genre: AlbumGenre
        +recordLabel: RecordLabel
    }
    class RecordLabel {
        <<enumeration>>
        SONY_MUSIC
        EMI
        DISCOS_FUENTES
        ELEKTRA
        FANIA_RECORDS
        +apiValue: String
    }
    class AlbumRequestDto {
        <<Serializable>>
        +name, cover, releaseDate, description, genre, recordLabel: String
    }
    class MaskedDigitsTransformation {
        <<VisualTransformation>>
        +filter(text) TransformedText
    }
    class RepositoryCache {
        <<Singleton>>
        +invalidateAlbums()
    }

    AlbumCreateScreen --> AlbumCreateViewModel
    AlbumCreateScreen ..> AlbumCreateActions
    AlbumCreateScreen ..> MaskedDigitsTransformation
    AlbumCreateViewModel --> AlbumCreateUiState
    AlbumCreateUiState --> AlbumField
    AlbumCreateViewModel --> CreateAlbumUseCase
    CreateAlbumUseCase --> AlbumRepository
    AlbumRepositoryImpl ..|> AlbumRepository
    AlbumRepositoryImpl --> AlbumApi
    AlbumRepositoryImpl --> RepositoryCache
    CreateAlbumUseCase ..> NewAlbum
    NewAlbum --> RecordLabel
    AlbumApi ..> AlbumRequestDto
```

El ViewModel arma el `NewAlbum` con la fecha ya en formato ISO (`aaaa-mm-ddT00:00:00-05:00`, a partir de los dígitos dd/mm/aaaa), y `NewAlbum.toRequest()` (en `data.mapper`) lo convierte en `AlbumRequestDto` con el `apiValue` del género y del sello.

### HU08 · Asociar tracks a un álbum

```mermaid
classDiagram
    direction TB
    class AlbumDetailScreen {
        <<Composable>>
        -showAddTrack: Boolean
    }
    class AlbumDetailViewModel {
        <<HiltViewModel>>
        +session: StateFlow~UserSession?~
        +uiState: StateFlow~UiState~Album~~
        +openAddTrackOnArrival: Boolean
        +loadAlbum()
    }
    class AddTrackSheet {
        <<Composable>>
        +AddTrackSheet(album, onDismiss, onSaved, viewModel)
        +AddTrackContent(album, uiState, onNameChange, onDurationChange, onNameBlur, onDurationBlur, onSave, onCancel)
    }
    class AddTrackViewModel {
        <<HiltViewModel>>
        -albumId: Int
        -addTrack: AddTrackUseCase
        +uiState: StateFlow~AddTrackUiState~
        +onNameChange(value)
        +onDurationChange(value)
        +onNameBlur()
        +onDurationBlur()
        +save()
        +reset()
    }
    class AddTrackUiState {
        +name: String
        +duration: String
        +nameTouched: Boolean
        +durationTouched: Boolean
        +isSubmitting: Boolean
        +submitError: UiState.Error?
        +isSaved: Boolean
        +nameError: Int?
        +durationError: Int?
        +canSave: Boolean
    }
    class AddTrackUseCase {
        -repository: AlbumRepository
        +invoke(albumId, newTrack) Track
    }
    class AlbumRepository {
        <<interface>>
        +addTrack(albumId, newTrack) Track
        +getAlbum(albumId) Album
    }
    class AlbumApi {
        <<Retrofit>>
        +addTrack(id, body: TrackRequestDto) TrackDto
    }
    class NewTrack {
        +name: String
        +duration: String
    }
    class TrackRequestDto {
        <<Serializable>>
        +name: String
        +duration: String
    }

    AlbumDetailScreen --> AlbumDetailViewModel
    AlbumDetailScreen --> AddTrackSheet : opens if session is Collector
    AddTrackSheet --> AddTrackViewModel
    AddTrackViewModel --> AddTrackUiState
    AddTrackViewModel --> AddTrackUseCase
    AddTrackUseCase --> AlbumRepository
    AlbumRepository ..> NewTrack
    AlbumApi ..> TrackRequestDto
```

Al guardar, la hoja llama a `onSaved`, y el detalle vuelve a cargar el álbum (`loadAlbum()`). Como el repositorio invalidó la caché, el detalle se pide de nuevo al backend y el track nuevo aparece en el tracklist.

---

## Navegación

```mermaid
flowchart LR
    ONB["Onboarding<br/>(RoleSelection, CollectorPicker)"] --> AL["AlbumsRoute<br/>HU01"]
    AL -->|album| AD["AlbumDetailRoute<br/>HU02"]
    AD -->|performer| ARD
    AL -->|"Create album (collector)"| AC["AlbumCreateRoute<br/>HU07"]
    AC -->|"View album"| AD
    AC -->|"Add tracks"| ADT["AlbumDetailRoute(openAddTrack = true)<br/>+ AddTrackSheet HU08"]
    AD -->|"Add track (collector)"| ADT
    AR["ArtistsRoute<br/>HU03"] -->|artist| ARD["ArtistDetailRoute<br/>HU04"]
    ARD -->|album| AD
    CL["CollectorsRoute<br/>HU05"] -->|collector| CD["CollectorDetailRoute<br/>HU06"]
    CD -->|"favorite artist"| ARD
    CD -->|"album of the collection or review"| AD
```

## Secuencias

### HU07 · Crear un álbum

```mermaid
sequenceDiagram
    actor U as Collector
    participant S as AlbumCreateScreen
    participant VM as AlbumCreateViewModel
    participant UC as CreateAlbumUseCase
    participant R as AlbumRepositoryImpl
    participant API as AlbumApi
    participant C as RepositoryCache
    U->>S: Fills in the form
    S->>VM: on…Change() / onFieldBlur()
    VM-->>S: AlbumCreateUiState (fieldErrors, canSubmit)
    U->>S: Taps "Create album"
    S->>VM: submit()
    VM-->>S: isSubmitting = true
    VM->>UC: invoke(newAlbum)
    UC->>R: createAlbum(newAlbum)
    R->>API: POST /albums (AlbumRequestDto) on IO
    API-->>R: AlbumDto
    R->>C: invalidateAlbums()
    R-->>UC: Album
    UC-->>VM: Album
    VM-->>S: createdAlbumId
    S-->>U: Confirmation: Add tracks · View album · Not now
```

### HU08 · Agregar un track

```mermaid
sequenceDiagram
    actor U as Collector
    participant D as AlbumDetailScreen
    participant S as AddTrackSheet
    participant VM as AddTrackViewModel
    participant R as AlbumRepositoryImpl
    participant API as AlbumApi
    U->>D: Taps "Add track"
    D->>S: Opens the sheet
    U->>S: Types name and mm:ss
    S->>VM: onNameChange() / onDurationChange()
    U->>S: Taps "Add track"
    S->>VM: save()
    VM->>R: addTrack(albumId, newTrack) via AddTrackUseCase
    R->>API: POST /albums/{id}/tracks (TrackRequestDto) on IO
    API-->>R: TrackDto
    R->>R: cache.invalidateAlbums()
    VM-->>S: isSaved = true
    S->>D: onSaved()
    D->>D: loadAlbum() shows the new track
```

## Trazabilidad

| HU | Endpoints | Caso de uso | Repositorio | Pantalla / ViewModel | Pruebas |
|---|---|---|---|---|---|
| HU06 | `GET /collectors/{id}`, `GET /collectors/{id}/albums`, `GET /albums` | `GetCollectorDetailUseCase` | `CollectorRepository`, `AlbumRepository` | `CollectorDetailScreen` / `CollectorDetailViewModel` | Ver [SP03 · Estrategia de pruebas › HU06](SP03‐Estrategia‐de‐pruebas#hu06--detalle-de-coleccionista) |
| HU07 | `POST /albums` | `CreateAlbumUseCase` | `AlbumRepository` | `AlbumCreateScreen` / `AlbumCreateViewModel` | Ver [SP03 · Estrategia de pruebas › HU07](SP03‐Estrategia‐de‐pruebas#hu07--crear-un-álbum) |
| HU08 | `POST /albums/{id}/tracks` | `AddTrackUseCase` | `AlbumRepository` | `AddTrackSheet` / `AddTrackViewModel` | Ver [SP03 · Estrategia de pruebas › HU08](SP03‐Estrategia‐de‐pruebas#hu08--asociar-tracks-a-un-álbum) |

La trazabilidad completa de HU01–HU08 (clases, endpoints y rutas) está en `docs/App-technical-documentation.md` del repositorio.
