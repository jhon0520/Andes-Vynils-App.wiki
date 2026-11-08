# SP01 · Diseño arquitectónico

Diseño de **Wine Music (Vinilos)** para las historias del sprint 1: [HU01 Catálogo de álbumes](HU01-‐-Consultar-catálogo-de-álbumes), [HU02 Detalle de un álbum](HU02-‐-Consultar-la-información-detallada-de-un-álbum) y [HU03 Listado de artistas](HU03-‐-Consultar-el-listado-de-artistas). Describe el código de la rama `develop` al cierre del sprint. Los diagramas están en inglés, igual que el código; los de componentes y paquetes usan notación UML 2.5.

La app es nativa para Android, en Kotlin con Jetpack Compose, y consume la API REST **BackVynils**. Sigue los patrones **MVVM**, **Repository** y **Service Adapter**, con una capa de casos de uso en el dominio (Clean Architecture). Hilt inyecta cada dependencia por constructor.

| Patrón | Dónde vive | Clases del sprint 1 |
|---|---|---|
| MVVM | `ui/` | `AlbumListScreen` + `AlbumListViewModel`, `AlbumDetailScreen` + `AlbumDetailViewModel`, `ArtistListScreen` + `ArtistListViewModel` |
| Casos de uso | `domain/usecase` | `GetAlbumsUseCase`, `GetAlbumDetailUseCase`, `GetArtistsUseCase` |
| Repository | interfaz en `domain/repository`, implementación en `data/repository` | `AlbumRepository` / `AlbumRepositoryImpl`, `ArtistRepository` / `ArtistRepositoryImpl`, `CollectorRepository` / `CollectorRepositoryImpl` |
| Service Adapter | `data/remote` + `di/NetworkModule` | `AlbumApi`, `ArtistApi`, `CollectorApi` (Retrofit) y `safeApiCall`, que traduce los fallos de red a errores del dominio |

> HU02 también usa `CollectorRepository`: el álbum trae las reseñas sin autor, y el autor se obtiene de `GET /collectors`. La pestaña Coleccionistas (`CollectorListScreen`) es la base de HU05 y se completa en el sprint 2.

---

## Diagrama de componentes (UML)

![Vinilos – UML Component Diagram](images/component-diagram.png)

> Diagrama en PlantUML: la fuente editable está en `uml/component-diagram.puml` y la imagen en `images/` de este repositorio de la wiki.

**Notación UML 2.5 usada**

| Elemento | Símbolo | Significado en el diagrama |
|---|---|---|
| Nodo `«device»` / `«executionEnvironment»` | Caja 3D | Dónde se despliega cada componente: el teléfono Android (API 21+) y el servidor de BackVynils. |
| Componente | Rectángulo con el icono de componente | Unidad reemplazable de la app que encapsula su implementación (p. ej. *Repositories*). |
| Interfaz provista | Círculo ("lollipop") unido al componente | Servicio que el componente ofrece a otros (p. ej. *Repositories* provee `AlbumRepository`, `ArtistRepository`, `CollectorRepository`). |
| Interfaz requerida | Semicírculo ("socket") | Servicio que el componente necesita. Cuando socket y lollipop se encuentran, es un **conector de ensamble**. |
| Dependencia `«inject»` | Flecha punteada | Hilt crea la instancia y la entrega al componente que la usa. |
| Dependencia `«use»` | Flecha continua | Un componente invoca a otro sin una interfaz explícita (arranque y navegación). |

**Cómo se lee**

1. `MainActivity` arranca la app y usa *Navigation* (`MainScreen` + `WineMusicNavHost`), que decide qué *Compose Screen* mostrar.
2. Cada pantalla **requiere** la interfaz `StateFlow<UiState<T>>` + funciones de evento, que **proveen** los *ViewModels*. La pantalla solo observa estado y envía eventos; no conoce la red.
3. Los *ViewModels* requieren `invoke()` de los *Use Cases*, y los casos de uso requieren las interfaces de repositorio del dominio. Esa interfaz es el punto de cambio: en el sprint 2 se puede poner una caché detrás sin tocar pantallas ni ViewModels.
4. *Repositories* requiere las llamadas `suspend` del **Service Adapter** (interfaces Retrofit `AlbumApi`, `ArtistApi`, `CollectorApi`). Además envuelve cada llamada con `safeApiCall`, que traduce errores HTTP/red a `AppError`.
5. El *Service Adapter* usa el *HTTP Client* (OkHttp + kotlinx.serialization), que es el único componente que sale del dispositivo: consume la interfaz REST/JSON de **BackVynils** (NestJS + PostgreSQL).
6. Las pantallas requieren `AsyncImage` del *Image Loader* (Coil), que descarga portadas y fotos desde los servidores de imágenes con caché en memoria y disco.
7. El *DI Container* (Hilt) construye la cadena: `ApiConfigModule` entrega la URL base (`BuildConfig.API_BASE_URL`), `NetworkModule` crea OkHttp, Retrofit y las APIs, y `RepositoryModule` enlaza cada interfaz de repositorio con su implementación. Las pruebas E2E de errores reemplazan solo `ApiConfigModule` para apuntar a un backend falso.

| Componente | Interfaz que provee | Interfaz que requiere |
|---|---|---|
| Compose Screens | Lo que ve el usuario | `StateFlow<UiState<T>>`, `AsyncImage` |
| ViewModels | `StateFlow<UiState<T>>` + `loadAlbums()`, `onQueryChange()`, `onGenreSelect()`… | `invoke()` de los casos de uso |
| Use Cases | `operator fun invoke()` | `AlbumRepository`, `ArtistRepository`, `CollectorRepository` |
| Repositories | `getAlbums()`, `getAlbum(id)`, `getArtists()`, `getCollectors()` | Llamadas `suspend` del Service Adapter |
| Service Adapter | Una función `suspend` por endpoint (`GET /albums`, `/albums/{id}`, `/musicians`, `/bands`, `/collectors`) | `Call.Factory` (OkHttp) |
| HTTP Client | `Call.Factory` | REST/JSON de BackVynils |
| Image Loader | `AsyncImage` | HTTPS de los servidores de imágenes |

## Diagrama de paquetes (UML)

![Vinilos – UML Package Diagram](images/package-diagram.png)

> Diagrama en PlantUML: la fuente editable está en `uml/package-diagram.puml` y la imagen en `images/` de este repositorio de la wiki.

**Notación UML 2.5 usada**

| Elemento | Símbolo | Significado |
|---|---|---|
| Paquete | Carpeta con pestaña | Paquete Kotlin real del código (`com.dev.wine.music.app.<nombre>`). Los paquetes anidados se dibujan dentro de su paquete padre. |
| Dependencia `«import»` | Flecha punteada con estereotipo | Las clases del paquete origen importan elementos públicos del paquete destino. |
| Dependencia `«access»` | Flecha punteada con estereotipo | Uso de una librería externa sin reexportarla. |

**Cómo se lee**

- Paquete raíz `com.dev.wine.music.app`: `MainActivity` y `WineMusicApp` (`@HiltAndroidApp`) importan `ui.navigation` y `ui.theme`.
- **`ui`** (presentación): un subpaquete por HU (`ui.album.list` → HU01, `ui.album.detail` → HU02, `ui.artist` → HU03 y `ui.collector`, base de HU05 para el sprint 2), más `ui.navigation` (rutas tipadas y barra inferior), `ui.common` (`UiState`, `ErrorType`), `ui.components` (tarjetas y vistas de carga/error/vacío) y `ui.theme`. `ui` importa solo `domain.usecase` y `domain.model`; **nunca importa `data`**.
- **`domain`**: Kotlin puro. `usecase` importa `repository` (interfaces) y `model`. No depende de Android, Retrofit ni Compose.
- **`data`**: `data.repository` implementa las interfaces de `domain.repository`, usa `data.remote.api` (Service Adapter Retrofit) y `data.mapper` para convertir `data.remote.dto` en `domain.model`.
- **`di`**: único paquete que conoce a la vez `data` y `domain`; con Hilt conecta cada interfaz con su implementación.
- **Regla de dependencias**: todas las flechas internas apuntan hacia `domain`, por lo que no hay ciclos y cada capa se puede probar con dobles (fakes) de la capa inferior.

| Paquete | Clases | Responsabilidad |
|---|---|---|
| *(raíz)* | `WineMusicApp`, `MainActivity` | Arranque de Hilt, splash y contenido Compose |
| `ui.album.list` | `AlbumListScreen`, `AlbumListContent`, `AlbumListViewModel`, `AlbumCatalog` | HU01: catálogo con búsqueda y filtro por género |
| `ui.album.detail` | `AlbumDetailScreen`, `AlbumDetailContent`, `AlbumDetailViewModel` | HU02: detalle de álbum |
| `ui.artist` | `ArtistListScreen`, `ArtistListContent`, `ArtistListViewModel` | HU03: listado de artistas |
| `ui.collector` | `CollectorListScreen`, `CollectorListContent`, `CollectorListViewModel` | Pestaña Coleccionistas, base de HU05 (sprint 2) |
| `ui.navigation` | `MainScreen`, `WineMusicNavHost`, `Routes`, `TopLevelDestination` | Barra inferior, grafo y rutas tipadas |
| `ui.common` | `UiState`, `ErrorType`, `toUiError()` | Estados Loading / Success / Error y tipo de error |
| `ui.components` | `AlbumCard`, `LoadingView`, `ErrorView`, `EmptyView`, `NoResultsView`, `AlbumGenre.labelRes()` | Componentes reutilizables |
| `ui.theme` | `WineMusicAppTheme`, colores, tipografía | Sistema de diseño |
| `domain.model` | `Album`, `Track`, `NumberedTrack`, `Comment`, `AlbumGenre`, `Artist`, `ArtistType`, `Collector`, `AppError` | Entidades y errores del negocio |
| `domain.repository` | `AlbumRepository`, `ArtistRepository`, `CollectorRepository` | Contratos de acceso a datos |
| `domain.usecase` | `GetAlbumsUseCase`, `GetAlbumDetailUseCase`, `GetArtistsUseCase`, `GetCollectorsUseCase` | Acciones de negocio |
| `data.remote` | `safeApiCall` | Traduce excepciones HTTP/red a `AppError` |
| `data.remote.api` | `AlbumApi`, `ArtistApi`, `CollectorApi` | Service Adapter (Retrofit) |
| `data.remote.dto` | `AlbumDto`, `TrackDto`, `PerformerDto`, `CommentDto`, `CollectorDto` | Forma del JSON del backend |
| `data.mapper` | `AlbumDto.toDomain()`, `PerformerDto.toDomain()`, `CollectorDto.toDomain()` | DTO → modelo de dominio |
| `data.repository` | `AlbumRepositoryImpl`, `ArtistRepositoryImpl`, `CollectorRepositoryImpl` | Implementación de los contratos |
| `di` | `ApiConfigModule`, `NetworkModule`, `RepositoryModule` | Grafo de dependencias de Hilt |

---

## Diagrama de clases

### Modelo de dominio

```mermaid
classDiagram
    direction LR
    class Album {
        +id: Int
        +name: String
        +cover: String
        +releaseDate: String
        +description: String
        +genre: String
        +recordLabel: String
        +tracks: List~Track~
        +performers: List~Artist~
        +comments: List~Comment~
        +releaseYear: String
        +releaseDay: String
        +genreType: AlbumGenre?
        +performerNames: String
        +numberedTracks: List~NumberedTrack~
    }
    class Track {
        +id: Int
        +name: String
        +duration: String
    }
    class NumberedTrack {
        +position: String
        +track: Track
    }
    class Comment {
        +id: Int
        +description: String
        +rating: Int
        +author: String?
    }
    class AlbumGenre {
        <<enumeration>>
        SALSA
        ROCK
        CLASSICAL
        FOLK
        +apiValue: String
        +fromApiValue(value) AlbumGenre?
    }
    class Artist {
        +id: Int
        +name: String
        +image: String
        +description: String
        +type: ArtistType
        +memberIds: List~Int~
        +bandName: String?
    }
    class ArtistType {
        <<enumeration>>
        MUSICIAN
        BAND
    }
    class Collector {
        +id: Int
        +name: String
        +telephone: String
        +email: String
        +commentIds: List~Int~
    }
    Album "1" *-- "*" Track : tracks
    Album "1" *-- "*" Comment : comments
    Album ..> NumberedTrack : numberedTracks
    NumberedTrack --> Track
    Album "*" --> "*" Artist : performers
    Album ..> AlbumGenre : genreType
    Artist --> ArtistType
    Collector ..> Comment : commentIds (autor)
```

- `releaseDay` muestra la fecha como dd/mm/aaaa y `numberedTracks` reparte los tracks por lado del vinilo: la primera mitad en A y el resto en B (cinco tracks quedan A1, A2, A3, B1, B2).
- `bandName` de un músico y `author` de una reseña no vienen del servicio: los calculan los casos de uso (ver «Decisiones de diseño»).

### Estados y errores

Todas las pantallas que cargan datos comparten el mismo estado. La capa `data` convierte cada fallo en un `AppError`; el ViewModel lo traduce a un `ErrorType` que la pantalla sabe dibujar.

```mermaid
classDiagram
    direction LR
    class UiState~T~ {
        <<sealed interface>>
        Loading
        Success(data: T)
        Error(message: String?, type: ErrorType)
    }
    class ErrorType {
        <<enumeration>>
        NETWORK
        NOT_FOUND
        VALIDATION
        SERVER
        UNKNOWN
    }
    class AppError {
        <<sealed class>>
        Network
        NotFound(message)
        Validation(message)
        Server(message)
    }
    class safeApiCall {
        <<function>>
        +safeApiCall(block) T
    }
    class ErrorView {
        <<Composable>>
        +ErrorView(onRetry, type)
    }
    safeApiCall ..> AppError : throws
    UiState ..> ErrorType
    AppError ..> ErrorType : toUiError()
    ErrorView ..> ErrorType : picks message
```

| Fallo | `safeApiCall` lanza | `ErrorType` | Lo que ve el usuario |
|---|---|---|---|
| Sin conexión (`IOException`) | `AppError.Network` | `NETWORK` | «No hay conexión…» y «Reintentar» |
| HTTP 404 | `AppError.NotFound` | `NOT_FOUND` | «No encontramos lo que buscas…», sin «Reintentar» |
| HTTP 400 o 412 | `AppError.Validation` | `VALIDATION` | «Algo salió mal.» y «Reintentar» (se usará en los formularios de HU07 y HU08) |
| HTTP 5xx o JSON inválido | `AppError.Server` | `SERVER` | «Algo salió mal.» y «Reintentar» |

`safeApiCall` también lee el `message` que envía BackVynils en el cuerpo del error y deja pasar la `CancellationException`, para no romper la cancelación de corrutinas.

### HU01 · Catálogo de álbumes y HU02 · Detalle de álbum

```mermaid
classDiagram
    direction TB
    class AlbumListScreen {
        <<Composable>>
        +AlbumListScreen(onAlbumClick, viewModel)
        +AlbumListContent(uiState, query, selectedGenre, onQueryChange, onGenreSelect, onClearFilters, onAlbumClick, onRetry)
    }
    class AlbumListViewModel {
        <<HiltViewModel>>
        -getAlbums: GetAlbumsUseCase
        +uiState: StateFlow~UiState~AlbumCatalog~~
        +query: StateFlow~String~
        +selectedGenre: StateFlow~AlbumGenre?~
        +loadAlbums()
        +onQueryChange(query)
        +onGenreSelect(genre)
        +clearFilters()
    }
    class AlbumCatalog {
        +albums: List~Album~
        +totalCount: Int
    }
    class AlbumDetailScreen {
        <<Composable>>
        +AlbumDetailScreen(onBack, viewModel)
        +AlbumDetailContent(uiState, onBack, onRetry)
    }
    class AlbumDetailViewModel {
        <<HiltViewModel>>
        -albumId: Int
        -getAlbumDetail: GetAlbumDetailUseCase
        +uiState: StateFlow~UiState~Album~~
        +loadAlbum()
    }
    class GetAlbumsUseCase {
        +invoke() List~Album~
    }
    class GetAlbumDetailUseCase {
        +invoke(albumId) Album
    }
    class AlbumRepository {
        <<interface>>
        +getAlbums() List~Album~
        +getAlbum(albumId) Album
    }
    class CollectorRepository {
        <<interface>>
        +getCollectors() List~Collector~
    }
    class AlbumRepositoryImpl {
        -api: AlbumApi
    }
    class CollectorRepositoryImpl {
        -api: CollectorApi
    }
    class AlbumApi {
        <<Retrofit>>
        +getAlbums() List~AlbumDto~
        +getAlbum(albumId) AlbumDto
    }
    class CollectorApi {
        <<Retrofit>>
        +getCollectors() List~CollectorDto~
    }

    AlbumListScreen ..> AlbumListViewModel : collectAsStateWithLifecycle
    AlbumListViewModel ..> AlbumCatalog : emite
    AlbumListViewModel ..> GetAlbumsUseCase
    AlbumDetailScreen ..> AlbumDetailViewModel : collectAsStateWithLifecycle
    AlbumDetailViewModel ..> GetAlbumDetailUseCase
    GetAlbumsUseCase ..> AlbumRepository
    GetAlbumDetailUseCase ..> AlbumRepository
    GetAlbumDetailUseCase ..> CollectorRepository : review authors
    AlbumRepositoryImpl ..|> AlbumRepository
    CollectorRepositoryImpl ..|> CollectorRepository
    AlbumRepositoryImpl ..> AlbumApi : safeApiCall
    CollectorRepositoryImpl ..> CollectorApi : safeApiCall
```

`AlbumDetailViewModel` lee el `albumId` de la ruta `AlbumDetailRoute` mediante `SavedStateHandle`, así el detalle sobrevive a la rotación sin volver a pedir el id.

### HU02 · Detalle de un álbum

**DTO que consume HU02.** Los campos opcionales tienen valor por defecto, así un dato que falte en el JSON no rompe la carga.

```mermaid
classDiagram
    direction LR
    class AlbumDto {
        <<Serializable>>
        +id: Int
        +name: String
        +cover: String
        +releaseDate: String
        +description: String
        +genre: String
        +recordLabel: String
        +tracks: List~TrackDto~
        +performers: List~PerformerDto~
        +comments: List~CommentDto~
    }
    class TrackDto {
        <<Serializable>>
        +id: Int
        +name: String
        +duration: String
    }
    class CommentDto {
        <<Serializable>>
        +id: Int
        +description: String
        +rating: Int
    }
    class PerformerDto {
        <<Serializable>>
        +birthDate: String?
        +creationDate: String?
    }
    class CollectorDto {
        <<Serializable>>
        +id: Int
        +name: String
        +telephone: String
        +email: String
        +comments: List~CommentDto~
    }
    AlbumDto *-- TrackDto
    AlbumDto *-- CommentDto
    AlbumDto *-- PerformerDto
    CollectorDto *-- CommentDto : same ids as in the album
```

**Cómo se arma el detalle**

| Paso | Clase | Qué hace |
|---|---|---|
| 1. Leer el id | `AlbumDetailViewModel` | Toma `albumId` de `SavedStateHandle` (lo pone la ruta `AlbumDetailRoute`) y llama a `loadAlbum()` en `init`. «Reintentar» vuelve a llamar a `loadAlbum()`. |
| 2. Pedir los datos | `GetAlbumDetailUseCase` | Pide `GET /albums/{id}` y `GET /collectors` en paralelo con `async`. Si falla el álbum, el error llega al ViewModel; si fallan los coleccionistas, sigue con una lista vacía. |
| 3. Convertir a dominio | `AlbumMapper` | `AlbumDto.toDomain()` convierte tracks, intérpretes y comentarios. La calificación se limita a 0–5 (`coerceIn`). El tipo de cada intérprete se deduce de sus fechas: `creationDate` → banda, si no → músico. |
| 4. Poner el autor | `GetAlbumDetailUseCase` | Arma un mapa «id de comentario → nombre del coleccionista» con los `comments` de cada coleccionista y lo asigna en `Comment.author`. Sin coincidencia, el autor queda `null`. |
| 5. Calcular lo que se muestra | `Album` | `releaseDay` pasa `1984-08-01T05:00:00.000Z` a `01/08/1984`; `numberedTracks` numera por lado del vinilo (primera mitad en A, el resto en B). |
| 6. Pintar | `AlbumDetailContent` | El botón «Volver» se ve en todos los estados, incluso en error. El cuerpo se desplaza verticalmente. |

**Secciones de la pantalla**

| Sección | Qué muestra | `testTag` |
|---|---|---|
| Portada | La portada con el vinilo asomando detrás, como en el wireframe. La imagen la carga Coil y lleva la descripción «Portada de {nombre}». | — |
| Encabezado | Nombre del álbum e intérpretes separados por coma (solo si hay intérpretes) | `album_performers` |
| Datos | Sello, fecha de lanzamiento (dd/mm/aaaa), género en español (o el valor del servicio si la app no lo conoce) y número de tracks | `album_record_label`, `album_release_date`, `album_genre`, `album_track_count` |
| Descripción | Primeras 4 líneas. «Leer más» aparece solo si el texto se corta, y cambia a «Leer menos». El estado sobrevive a la rotación (`rememberSaveable`). | `album_description`, `read_more_button` |
| Tracks | Cada track con su posición (A1, A2… B1…), nombre y duración. Sin tracks: «Este álbum aún no tiene tracks.» | `album_tracklist`, `track_item_{id}`, `album_tracks_empty` |
| Reseñas | Estrellas (★ llenas hasta la calificación, ☆ el resto), texto y autor («Anónimo» si no se conoce). TalkBack lee «Calificación: 4 de 5». Sin reseñas: «Aún no hay reseñas de este álbum.» | `album_reviews`, `review_item_{id}`, `album_reviews_empty` |

**Estados**

| Estado | Lo que ve el usuario | `testTag` |
|---|---|---|
| Cargando | «Volver» e indicador de carga | `back_button`, `loading_view` |
| Sin conexión | «No hay conexión. Revisa tu red e intenta de nuevo.» y «Reintentar» | `error_view`, `retry_button` |
| Error del servidor | «Algo salió mal.» y «Reintentar» | `error_view`, `retry_button` |
| Álbum no encontrado (404) | «No encontramos lo que buscas. Puede que ya no exista.», sin «Reintentar» | `not_found_view` |
| Datos | El cuerpo con todas las secciones | `album_detail_body` |

**Datos del backend que condicionan el diseño**

- Los comentarios de `/albums/{id}` llegan sin autor; por eso se cruzan con `/collectors`. Los autores son un complemento: si `/collectors` falla, el álbum se muestra igual.
- Las fechas llegan en ISO 8601 UTC y la medianoche de Colombia queda a las 05:00 UTC, así que la parte de la fecha del texto ya es el día correcto y no hace falta convertir la zona horaria.
- El servicio no trae los lados del vinilo; la numeración A/B la calcula la app.

Tocar un intérprete para abrir su detalle, y el botón «Agregar track» del perfil coleccionista, llegan con HU04 y HU08.

### HU03 · Listado de artistas

```mermaid
classDiagram
    direction TB
    class ArtistListScreen {
        <<Composable>>
        +ArtistListScreen(viewModel)
        +ArtistListContent(uiState, selectedType, onTypeSelect, onRetry)
    }
    class ArtistListViewModel {
        <<HiltViewModel>>
        -getArtists: GetArtistsUseCase
        +uiState: StateFlow~UiState~ArtistCatalog~~
        +selectedType: StateFlow~ArtistType?~
        +loadArtists()
        +onTypeSelect(type)
    }
    class ArtistCatalog {
        +artists: List~Artist~
        +totalCount: Int
    }
    class GetArtistsUseCase {
        +invoke() List~Artist~
    }
    class ArtistRepository {
        <<interface>>
        +getArtists() List~Artist~
    }
    class ArtistRepositoryImpl {
        -api: ArtistApi
        +getArtists() List~Artist~
    }
    class ArtistApi {
        <<Retrofit>>
        +getMusicians() List~PerformerDto~
        +getBands() List~PerformerDto~
    }
    class PerformerDto {
        <<Serializable>>
        +id: Int
        +name: String
        +image: String
        +description: String
        +birthDate: String?
        +creationDate: String?
        +musicians: List~PerformerDto~
    }
    class ArtistMapper {
        <<extension>>
        +PerformerDto.toDomain(type) Artist
    }

    ArtistListScreen ..> ArtistListViewModel : collectAsStateWithLifecycle
    ArtistListViewModel ..> ArtistCatalog : emite
    ArtistListViewModel ..> GetArtistsUseCase
    GetArtistsUseCase ..> ArtistRepository : assigns each musician's band
    ArtistRepositoryImpl ..|> ArtistRepository
    ArtistRepositoryImpl ..> ArtistApi : musicians and bands in parallel (async)
    ArtistRepositoryImpl ..> ArtistMapper : safeApiCall
    ArtistApi ..> PerformerDto
    ArtistMapper ..> PerformerDto
```

**Cómo se arma la lista de HU03**

| Paso | Clase | Qué hace |
|---|---|---|
| 1. Pedir los datos | `ArtistRepositoryImpl` | Llama a `GET /musicians` y `GET /bands` a la vez con `async` dentro de `coroutineScope` y `safeApiCall`. Si cualquiera de los dos falla, la carga completa falla y la pantalla muestra el error con «Reintentar». |
| 2. Convertir a dominio | `ArtistMapper` | `PerformerDto.toDomain(type)` crea cada `Artist` con su `ArtistType` según el endpoint del que vino. De cada banda guarda los ids de sus integrantes (`memberIds`, desde `musicians`). |
| 3. Completar la banda del músico | `GetArtistsUseCase` | `/musicians` no trae la banda. El caso de uso arma un mapa «id de músico → nombre de banda» con los `memberIds` de las bandas y lo asigna en `bandName`. Luego ordena todo por nombre sin importar mayúsculas. |
| 4. Filtrar por tipo | `ArtistListViewModel` | Combina la lista cargada con `selectedType` (`null` = Todos) y emite un `ArtistCatalog` con los artistas visibles y el total cargado. Cambiar de pestaña no llama a la API. |
| 5. Pintar | `ArtistListContent` | Pestañas Todos / Músicos / Bandas. Cada fila muestra avatar cuadrado para banda y redondo para músico, y el texto «Banda» o «Músico · nombre de la banda» («Sin banda» si no tiene). Si el filtro no tiene artistas, muestra «No hay artistas de este tipo todavía.» con «Ver todos». |

| Estado | Lo que ve el usuario | `testTag` |
|---|---|---|
| Cargando | Indicador de carga | `loading_view` |
| Error de red o del servidor | Mensaje según `ErrorType` y «Reintentar» | `error_view`, `retry_button` |
| Lista vacía (el servicio no trae artistas) | Estado vacío | `empty_view` |
| Filtro sin artistas | «No hay artistas de este tipo todavía.» y «Ver todos» | `no_results_view`, `clear_search_button` |
| Datos | Pestañas y lista | `artist_type_tab_all`, `artist_type_tab_musician`, `artist_type_tab_band`, `artist_list`, `artist_item_{id}`, `artist_avatar_band`, `artist_avatar_musician` |

Músicos y bandas comparten la secuencia de ids en el backend, así que la lista usa como clave `tipo-id` para que Compose no confunda dos filas.

Tocar un artista para abrir su detalle se conecta con HU04 en el sprint 2.

---

## Navegación

La barra inferior (`TopLevelDestination`) tiene tres pestañas. Las rutas son objetos `@Serializable` (navegación tipada de Navigation Compose).

```mermaid
flowchart LR
    START(("Start")) --> A["AlbumsRoute<br/>HU01 Catalog"]
    A -- "taps an album" --> D["AlbumDetailRoute(albumId)<br/>HU02 Detail"]
    D -- "Back (popBackStack)" --> A
    A <-- "bottom bar" --> R["ArtistsRoute<br/>HU03 Artists"]
    R <-- "bottom bar" --> C["CollectorsRoute<br/>HU05 base"]
    A <-- "bottom bar" --> C
```

Abrir el detalle de un artista desde HU02 o HU03 queda para HU04 (sprint 2).

---

## Secuencias

### HU01 · Consultar y filtrar el catálogo

La búsqueda y el filtro por género trabajan sobre la lista ya cargada: escribir en el buscador no vuelve a llamar a la API.

```mermaid
sequenceDiagram
    actor U as User
    participant S as AlbumListScreen
    participant VM as AlbumListViewModel
    participant UC as GetAlbumsUseCase
    participant R as AlbumRepositoryImpl
    participant A as AlbumApi
    participant B as BackVynils

    U->>S: opens the app
    S->>VM: hiltViewModel() · init
    VM-->>S: UiState.Loading
    VM->>UC: invoke() in viewModelScope
    UC->>R: getAlbums()
    R->>A: safeApiCall { getAlbums() }
    A->>B: GET /albums
    B-->>A: 200 · JSON
    A-->>R: List<AlbumDto>
    R-->>UC: List<Album> (toDomain)
    UC-->>VM: sorted by name
    VM-->>S: UiState.Success(AlbumCatalog)
    U->>S: types "ruben" and picks "Salsa"
    S->>VM: onQueryChange · onGenreSelect
    VM-->>S: filtered AlbumCatalog (accent and case insensitive, no API call)
```

### HU02 · Detalle con autores de las reseñas

El álbum y los coleccionistas se piden en paralelo. Si `/collectors` falla, el detalle se muestra igual y las reseñas quedan como «Anónimo».

```mermaid
sequenceDiagram
    participant VM as AlbumDetailViewModel
    participant UC as GetAlbumDetailUseCase
    participant AR as AlbumRepository
    participant CR as CollectorRepository
    participant B as BackVynils

    VM->>UC: invoke(albumId)
    par in parallel (async)
        UC->>AR: getAlbum(albumId)
        AR->>B: GET /albums/{id}
        B-->>AR: 200 · album with tracks and comments
    and
        UC->>CR: getCollectors()
        CR->>B: GET /collectors
        B-->>CR: 200 · each collector with their comments
    end
    UC->>UC: joins author by comment id
    UC-->>VM: Album with reviews and authors
    VM-->>VM: UiState.Success(album)
    Note over VM,B: If GET /albums/{id} returns 404 → AppError.NotFound → ErrorType.NOT_FOUND ("not found" screen)
```

### HU03 · Listado de artistas y filtro por tipo

Músicos y bandas se piden en paralelo. La banda de cada músico se deduce de los integrantes de las bandas, y el filtro por tipo trabaja en memoria.

```mermaid
sequenceDiagram
    actor U as User
    participant S as ArtistListScreen
    participant VM as ArtistListViewModel
    participant UC as GetArtistsUseCase
    participant R as ArtistRepositoryImpl
    participant A as ArtistApi
    participant B as BackVynils

    U->>S: taps the Artists tab
    S->>VM: hiltViewModel() · init
    VM-->>S: UiState.Loading
    VM->>UC: invoke() in viewModelScope
    UC->>R: getArtists()
    par in parallel (async, inside safeApiCall)
        R->>A: getMusicians()
        A->>B: GET /musicians
        B-->>A: 200 · musicians with birthDate
    and
        R->>A: getBands()
        A->>B: GET /bands
        B-->>A: 200 · bands with creationDate and musicians
    end
    R-->>UC: List<Artist> (MUSICIAN + BAND, with memberIds)
    UC->>UC: bandName of each musician from memberIds · sort by name
    UC-->>VM: List<Artist>
    VM-->>S: UiState.Success(ArtistCatalog)
    U->>S: picks "Bands"
    S->>VM: onTypeSelect(BAND)
    VM-->>S: ArtistCatalog with bands only (no API call)
    Note over R,B: If /musicians or /bands fails, the other request is cancelled → AppError → UiState.Error with "Retry"
```

---

## Trazabilidad HU → código → API

| HU | Pantalla y ViewModel | Caso de uso | Repository · Service Adapter | Endpoint | Ruta |
|---|---|---|---|---|---|
| HU01 | `AlbumListScreen` · `AlbumListViewModel` | `GetAlbumsUseCase` | `AlbumRepository.getAlbums()` · `AlbumApi.getAlbums()` | `GET /albums` | `AlbumsRoute` |
| HU02 | `AlbumDetailScreen` · `AlbumDetailViewModel` | `GetAlbumDetailUseCase` | `AlbumRepository.getAlbum(id)` · `AlbumApi.getAlbum(id)`; `CollectorRepository.getCollectors()` · `CollectorApi.getCollectors()` | `GET /albums/{id}`, `GET /collectors` | `AlbumDetailRoute(albumId)` |
| HU03 | `ArtistListScreen` · `ArtistListViewModel` | `GetArtistsUseCase` | `ArtistRepository.getArtists()` · `ArtistApi.getMusicians()`, `getBands()` | `GET /musicians`, `GET /bands` | `ArtistsRoute` |

La documentación técnica completa, con las HU de los sprints siguientes, está en [`docs/App-technical-documentation.md`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/docs/App-technical-documentation.md).

## Decisiones de diseño

- **Estado de pantalla único.** Cada ViewModel expone un `StateFlow<UiState<T>>` (`Loading`, `Success`, `Error`) que la pantalla observa con `collectAsStateWithLifecycle()`. Así la pantalla siempre sabe si mostrar carga, error o datos.
- **Errores por tipo.** `safeApiCall` convierte las excepciones de Retrofit en `AppError`, y `toUiError()` las convierte en `ErrorType`. La interfaz nunca ve clases de Retrofit, y un 404 se distingue de una caída de red: el 404 muestra «no encontrado» sin «Reintentar».
- **Screen + Content.** `XxxScreen` obtiene el ViewModel; `XxxContent` es una función sin estado que solo pinta. Esto permite probar la interfaz sin red.
- **Filtros en memoria.** HU01 busca por álbum o intérprete (sin distinguir tildes ni mayúsculas) y filtra por género con `combine` sobre la lista cargada. HU03 filtra por tipo de la misma forma. Ninguno hace peticiones nuevas.
- **Datos que el servicio no trae.** `/musicians` no dice a qué banda pertenece cada músico: `GetArtistsUseCase` lo deduce de los integrantes de cada banda. `/albums/{id}` no dice quién escribió cada reseña: `GetAlbumDetailUseCase` lo cruza con `/collectors`.
- **Peticiones en paralelo.** HU03 pide `/musicians` y `/bands` a la vez, y HU02 pide el álbum y los coleccionistas a la vez, con `async`.
- **Corrutinas.** Toda la red es `suspend` y corre en `viewModelScope`, fuera del hilo principal, para evitar ANR. `CancellationException` siempre se vuelve a lanzar.
- **Dominio configurable.** La URL del backend vive en `api.base.url` y llega a Retrofit por `ApiConfigModule`. Las pruebas E2E de error reemplazan solo ese módulo para apuntar la app real a un backend falso.

