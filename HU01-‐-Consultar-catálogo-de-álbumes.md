# Historia de Usuario: HU01 · Consultar catálogo de álbumes

* **ID:** HU01
* **Prioridad:** Alta
* **Estimación:** 5 puntos

## Descripción
**Como** usuario visitante,  
**quiero** navegar el catálogo de los álbumes,  
**para** escoger los que más me interesan.

## Criterios de Aceptación
- [x] El catálogo muestra todos los álbumes en una cuadrícula de dos columnas, con portada, nombre, intérprete, año y género.
- [x] Si el catálogo no carga, se muestra una funda con mensaje de error asociado al fallo.
- [x] La búsqueda por nombre de álbum o de intérprete filtra la lista ya cargada, sin hacer nuevas llamadas al servicio.
- [x] El filtro por género ofrece categorías de acuerdo a la colección de álbumes presentes en la lista.
- [x] Si la búsqueda o el filtro no tienen resultados, se muestra una ilustración asociada al mensaje «sin resultados».
- [x] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra una ilustración asociada a un error con el botón «Reintentar».
- [x] Tocar un álbum abre su detalle (HU02).
- [x] El botón «Crear álbum» solo aparece con el perfil coleccionista y abre el formulario de HU07.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `GET /albums`
* Diseño de la HU01 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-3&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

## Implementación

* **Responsable:** Nicolas Zambrano Madero · **Sprint:** SP01 · **PR:** [#19](https://github.com/jhon0520/Andes-Vynils-App/pull/19); rediseño en [#36](https://github.com/jhon0520/Andes-Vynils-App/pull/36) (SP02) y botón «Crear álbum» con HU07 en [#50](https://github.com/jhon0520/Andes-Vynils-App/pull/50) (SP03)
* **Cómo se llega:** es la pantalla inicial después de elegir el perfil (pestaña Álbumes).

| Capa | Clases |
|---|---|
| Pantalla y ViewModel | `AlbumListScreen`, `AlbumListViewModel` (búsqueda y filtro por género sobre la lista cargada) |
| Caso de uso | `GetAlbumsUseCase` |
| Repository | `AlbumRepository.getAlbums()` en `AlbumRepositoryImpl` (con `RepositoryCache`) |
| Service Adapter | `AlbumApi.getAlbums()` |
| Ruta | `AlbumsRoute` |

Diagramas y secuencia en [SP01 · Diseño arquitectónico](SP01-Arquitectura#hu01--catálogo-de-álbumes-y-hu02--detalle-de-álbum).

**Pruebas:**

| Tipo | Archivo | Casos |
|---|---|---|
| Unitarias | `GetAlbumsUseCaseTest`, `AlbumListViewModelTest` | 14 |
| UI de componente | `AlbumListContentTest` | 12 |
| E2E con backend real | `HU01AlbumCatalogE2ETest` | 5 |
| E2E con backend falso | `HU01AlbumCatalogErrorE2ETest` | 3 |
| Kraken | `HU01-album-catalog.feature`, `HU01-open-detail-from-catalog.feature` | K-HU01-01, K-HU01-02 |

Resultados del 21/11/2026: 170 unitarias en verde en la JVM local (rama `develop`); 62 E2E Compose en verde en un Motorola moto e20 (API 30) contra BackVynils local en Docker. Los dos escenarios Kraken también pasaron.
