# SP01 · Diseño arquitectónico

Diseño de **Wine Music (Vinilos)** para las historias del sprint 1: [HU01 Catálogo de álbumes](HU01-‐-Consultar-catálogo-de-álbumes), [HU02 Detalle de un álbum](HU02-‐-Consultar-la-información-detallada-de-un-álbum) y [HU03 Listado de artistas](HU03-‐-Consultar-el-listado-de-artistas).

La app es nativa para Android, en Kotlin con Jetpack Compose, y consume la API REST **BackVynils**. Sigue los patrones **MVVM**, **Repository** y **Service Adapter**, con una capa de casos de uso en el dominio (Clean Architecture). Hilt inyecta cada dependencia por constructor.

| Patrón | Dónde vive | Clases del sprint 1 |
|---|---|---|
| MVVM | `ui/` | `AlbumListScreen` + `AlbumListViewModel`, `AlbumDetailScreen` + `AlbumDetailViewModel`, `ArtistListScreen` + `ArtistListViewModel` |
| Casos de uso | `domain/usecase` | `GetAlbumsUseCase`, `GetAlbumDetailUseCase`, `GetArtistsUseCase` |
| Repository | interfaz en `domain/repository`, implementación en `data/repository` | `AlbumRepository` / `AlbumRepositoryImpl`, `ArtistRepository` / `ArtistRepositoryImpl` |
| Service Adapter | `data/remote/api` + `di/NetworkModule` | `AlbumApi`, `ArtistApi` (Retrofit) |

---

## Diagrama de componentes

Cada capa llama solo a la de abajo: las pantallas nunca tocan la red y el dominio no conoce Android ni Retrofit.

```mermaid
flowchart TB
    subgraph APP["App Android · Kotlin + Jetpack Compose"]
        UI["Pantallas Compose<br/>AlbumListScreen · AlbumDetailScreen · ArtistListScreen"]
        VM["ViewModels (@HiltViewModel)<br/>StateFlow&lt;UiState&gt; · búsqueda y filtros en memoria"]
        UC["Casos de uso<br/>GetAlbumsUseCase · GetAlbumDetailUseCase · GetArtistsUseCase"]
        REPO["Repositories<br/>AlbumRepository · ArtistRepository"]
        API["Service Adapter (Retrofit)<br/>AlbumApi · ArtistApi + DTO y mappers"]
        HILT["Hilt<br/>NetworkModule · RepositoryModule"]
        NAV["Navigation Compose<br/>WineMusicNavHost · rutas tipadas"]
    end
    subgraph BACK["BackVynils · NestJS (puerto 3000)"]
        REST["API REST<br/>/albums · /albums/{id} · /musicians · /bands"]
        DB[("PostgreSQL")]
    end

    NAV -- "muestra" --> UI
    UI -- "observa uiState" --> VM
    VM -- "invoca (corrutinas)" --> UC
    UC -- "depende de la interfaz" --> REPO
    REPO -- "suspend" --> API
    API -- "HTTP + JSON" --> REST
    REST --> DB
    HILT -. "inyecta" .-> VM
    HILT -. "inyecta" .-> REPO
    HILT -. "inyecta" .-> API
```

---

## Diagrama de paquetes

`domain` no depende de nadie; `ui` y `data` dependen de `domain`, nunca al revés. Solo `data` y `di` importan Retrofit, y ninguna pantalla importa `data`.

```mermaid
flowchart LR
    subgraph ROOT["com.dev.wine.music.app"]
        direction TB
        RAIZ["(raíz)<br/>MainActivity · WineMusicApp"]
        subgraph UIP["ui"]
            U1["album.list<br/>AlbumListScreen · AlbumListViewModel · AlbumCatalog"]
            U2["album.detail<br/>AlbumDetailScreen · AlbumDetailViewModel"]
            U3["artist<br/>ArtistListScreen · ArtistListViewModel"]
            U4["common · components<br/>UiState · AlbumCard · AlbumGenreLabel · StateViews"]
            U5["navigation · theme<br/>Routes · WineMusicNavHost · MainScreen"]
        end
        subgraph DOM["domain"]
            D1["model<br/>Album · Track · AlbumGenre · Artist · ArtistType"]
            D2["repository<br/>AlbumRepository · ArtistRepository"]
            D3["usecase<br/>GetAlbumsUseCase · GetAlbumDetailUseCase · GetArtistsUseCase"]
        end
        subgraph DAT["data"]
            A1["remote.api<br/>AlbumApi · ArtistApi"]
            A2["remote.dto<br/>AlbumDto · TrackDto · PerformerDto"]
            A3["mapper<br/>AlbumMapper · ArtistMapper"]
            A4["repository<br/>AlbumRepositoryImpl · ArtistRepositoryImpl"]
        end
        subgraph DI["di"]
            I1["NetworkModule · RepositoryModule"]
        end
    end

    RAIZ --> UIP
    UIP -- "usa casos de uso y modelos" --> DOM
    DAT -- "implementa interfaces" --> DOM
    DI -- "provee" --> DAT
    DI -- "une interfaz con implementación" --> DOM
```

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
        +releaseYear: String
        +genreType: AlbumGenre?
        +performerNames: String
    }
    class Track {
        +id: Int
        +name: String
        +duration: String
    }
    class AlbumGenre {
        <<enumeration>>
        SALSA
        ROCK
        CLASSICAL
        FOLK
        +fromApiValue(value) AlbumGenre?
    }
    class Artist {
        +id: Int
        +name: String
        +image: String
        +description: String
        +type: ArtistType
    }
    class ArtistType {
        <<enumeration>>
        MUSICIAN
        BAND
    }
    Album "1" *-- "*" Track : tracks
    Album "*" --> "*" Artist : performers
    Album ..> AlbumGenre : genreType
    Artist --> ArtistType
```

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
    class AlbumRepositoryImpl {
        -api: AlbumApi
        +getAlbums() List~Album~
        +getAlbum(albumId) Album
    }
    class AlbumApi {
        <<Retrofit>>
        +getAlbums() List~AlbumDto~
        +getAlbum(albumId) AlbumDto
    }
    class AlbumDto {
        <<Serializable>>
        +toDomain() Album
    }
    class UiState~T~ {
        <<sealed interface>>
        Loading
        Success(data)
        Error(message)
    }

    AlbumListScreen ..> AlbumListViewModel : collectAsStateWithLifecycle
    AlbumListViewModel ..> AlbumCatalog : emite
    AlbumListViewModel ..> GetAlbumsUseCase
    AlbumDetailScreen ..> AlbumDetailViewModel : collectAsStateWithLifecycle
    AlbumDetailViewModel ..> GetAlbumDetailUseCase
    AlbumListViewModel ..> UiState
    AlbumDetailViewModel ..> UiState
    GetAlbumsUseCase ..> AlbumRepository
    GetAlbumDetailUseCase ..> AlbumRepository
    AlbumRepositoryImpl ..|> AlbumRepository
    AlbumRepositoryImpl ..> AlbumApi
    AlbumApi ..> AlbumDto
```

### HU03 · Listado de artistas

```mermaid
classDiagram
    direction TB
    class ArtistListScreen {
        <<Composable>>
        +ArtistListScreen(viewModel)
        +ArtistListContent(uiState, onRetry)
    }
    class ArtistListViewModel {
        <<HiltViewModel>>
        -getArtists: GetArtistsUseCase
        +uiState: StateFlow~UiState~List~Artist~~~
        +loadArtists()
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
        +toDomain(type) Artist
    }

    ArtistListScreen ..> ArtistListViewModel : collectAsStateWithLifecycle
    ArtistListViewModel ..> GetArtistsUseCase
    GetArtistsUseCase ..> ArtistRepository
    ArtistRepositoryImpl ..|> ArtistRepository
    ArtistRepositoryImpl ..> ArtistApi : músicos y bandas en paralelo (async)
    ArtistApi ..> PerformerDto
```

---

## Secuencia de una consulta (HU01)

La búsqueda y el filtro por género trabajan sobre la lista ya cargada: escribir en el buscador no vuelve a llamar a la API.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant S as AlbumListScreen
    participant VM as AlbumListViewModel
    participant UC as GetAlbumsUseCase
    participant R as AlbumRepositoryImpl
    participant A as AlbumApi
    participant B as BackVynils

    U->>S: abre la app
    S->>VM: hiltViewModel() · init
    VM-->>S: UiState.Loading
    VM->>UC: invoke() en viewModelScope
    UC->>R: getAlbums()
    R->>A: getAlbums() (suspend)
    A->>B: GET /albums
    B-->>A: 200 · JSON
    A-->>R: List<AlbumDto>
    R-->>UC: List<Album> (toDomain)
    UC-->>VM: ordenada por nombre
    VM-->>S: UiState.Success(AlbumCatalog)
    U->>S: escribe "rubén" y elige «Salsa»
    S->>VM: onQueryChange · onGenreSelect
    VM-->>S: AlbumCatalog filtrado (sin llamar a la API)
```

---

## Trazabilidad HU → código → API

| HU | Pantalla y ViewModel | Caso de uso | Repository · Service Adapter | Endpoint | Ruta |
|---|---|---|---|---|---|
| HU01 | `AlbumListScreen` · `AlbumListViewModel` | `GetAlbumsUseCase` | `AlbumRepository.getAlbums()` · `AlbumApi.getAlbums()` | `GET /albums` | `AlbumsRoute` |
| HU02 | `AlbumDetailScreen` · `AlbumDetailViewModel` | `GetAlbumDetailUseCase` | `AlbumRepository.getAlbum(id)` · `AlbumApi.getAlbum(id)` | `GET /albums/{id}` | `AlbumDetailRoute(albumId)` |
| HU03 | `ArtistListScreen` · `ArtistListViewModel` | `GetArtistsUseCase` | `ArtistRepository.getArtists()` · `ArtistApi.getMusicians()`, `getBands()` | `GET /musicians`, `GET /bands` | `ArtistsRoute` |

La documentación técnica completa, con las HU de los sprints siguientes, está en [`docs/App-technical-documentation.md`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/docs/App-technical-documentation.md).

## Decisiones de diseño

- **Estado de pantalla único.** Cada ViewModel expone un `StateFlow<UiState<T>>` (`Loading`, `Success`, `Error`) que la pantalla observa con `collectAsStateWithLifecycle()`. Así la pantalla siempre sabe si mostrar carga, error con «Reintentar» o datos.
- **Screen + Content.** `XxxScreen` obtiene el ViewModel; `XxxContent` es una función sin estado que solo pinta. Esto permite probar la interfaz sin red.
- **Filtros en memoria.** HU01 busca por álbum o intérprete y filtra por género con `combine` sobre la lista cargada, sin peticiones nuevas.
- **Artistas en paralelo.** HU03 pide `/musicians` y `/bands` a la vez con `async` y une los resultados con su `ArtistType`.
- **Corrutinas.** Toda la red es `suspend` y corre en `viewModelScope`, fuera del hilo principal, para evitar ANR.
