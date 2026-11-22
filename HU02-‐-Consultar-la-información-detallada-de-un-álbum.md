# Historia de Usuario: HU02 · Consultar el detalle de un álbum

* **ID:** HU02
* **Prioridad:** Alta
* **Estimación:** 5 puntos

## Descripción
**Como** usuario visitante o coleccionista,  
**quiero** ver el detalle de un álbum,  
**para** ampliar la información sobre él.

## Criterios de Aceptación
- [x] Muestra la portada con el vinilo, el sello, la fecha de lanzamiento (dd/mm/aaaa), el género y la cantidad de tracks.
- [x] Muestra el intérprete; tocar uno abre su detalle (HU04).
- [x] La descripción aparece recortada.
- [x] El tracklist muestra cada track numerado por lado (A1, A2…, An) con su duración en mm:ss; si no hay tracks, se muestra un estado vacío.
- [x] Las reseñas muestran el texto, el autor y la calificación de 0 a 5 estrellas; si no hay reseñas, se muestra un estado vacío.
- [x] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra una ilustración asociado a un error y un botón de  «Reintentar».
- [x] Con perfil coleccionista se muestra el botón «Agregar track» (HU08); el visitante no lo ve.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `GET /albums/{id}`
* Diseño de la HU02 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-4&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

## Implementación

* **Responsable:** Jhon Edman Linares Rivera · **Sprint:** SP01 · **PR:** [#21](https://github.com/jhon0520/Andes-Vynils-App/pull/21) y [#22](https://github.com/jhon0520/Andes-Vynils-App/pull/22); rediseño en [#36](https://github.com/jhon0520/Andes-Vynils-App/pull/36) (SP02) y botón «Agregar track» con HU08 en [#50](https://github.com/jhon0520/Andes-Vynils-App/pull/50) (SP03)
* **Cómo se llega:** desde el catálogo (HU01), la discografía de un artista (HU04), la colección o las reseñas de un coleccionista (HU06) y la confirmación de HU07.
* **Intérprete → HU04 (SP03):** cada intérprete es un enlace a su detalle de artista (`album_performer_{id}`). Corrige el defecto D-07 en [`1d63515`](https://github.com/jhon0520/Andes-Vynils-App/commit/1d63515).

| Capa | Clases |
|---|---|
| Pantalla y ViewModel | `AlbumDetailScreen`, `AlbumDetailViewModel` |
| Caso de uso | `GetAlbumDetailUseCase`: cruza el autor de cada reseña con `GET /collectors` |
| Repository | `AlbumRepository.getAlbum(id)`, `CollectorRepository.getCollectors()` |
| Service Adapter | `AlbumApi.getAlbum(id)`, `CollectorApi.getCollectors()` |
| Ruta | `AlbumDetailRoute(albumId, openAddTrack)` |

Diagramas y secuencia en [SP01 · Diseño arquitectónico](SP01-Arquitectura#hu02--detalle-de-un-álbum).

**Pruebas:**

| Tipo | Archivo | Casos |
|---|---|---|
| Unitarias | `GetAlbumDetailUseCaseTest`, `AlbumDetailViewModelTest` | 10 |
| UI de componente | `AlbumDetailContentTest` | 13 |
| E2E con backend real | `HU02AlbumDetailE2ETest`, `HU02AlbumDetailCollectorE2ETest` | 6 |
| E2E con backend falso | `HU02AlbumDetailErrorE2ETest` | 3 |
| Kraken | `HU02-album-detail.feature`, `HU02-album-detail-collector.feature` | K-HU02-01, K-HU02-02 |

Resultados del 21/11/2026: 170 unitarias en verde en la JVM local (rama `develop`); 62 E2E Compose en verde en un Motorola moto e20 (API 30) contra BackVynils local en Docker. Los dos escenarios Kraken también pasaron.
