# Historia de Usuario: HU03 · Consultar el listado de artistas

* **ID:** HU03
* **Prioridad:** Alta
* **Estimación:** 5 puntos

## Descripción
**Como** usuario visitante,  
**quiero** ver el listado de artistas,  
**para** escoger los que más me interesan.

## Criterios de Aceptación
- [x] La lista reúne músicos y bandas, obtenidos de los dos servicios, en una sola vista.
- [x] El filtro Todos / Músicos / Bandas limita la lista al tipo elegido.
- [x] La forma del avatar distingue el tipo: cuadrado para banda, redondo para músico.
- [x] Cada banda indica el musico que le pertenece o el texto «Sin musico».
- [x] Tocar un artista abre su detalle (HU04), en la variante de banda o de músico según el tipo.
- [x] Mientras carga se muestra un estado de carga; si alguno de los dos servicios falla, se muestra un mensaje de error con «Reintentar».
- [x] Si un filtro no tiene artistas, se muestra un mensaje de «sin resultados».

## Notas Técnicas / Adjuntos
* Endpoints asociados: `GET /musicians` y `GET /bands`
* Diseño de la HU03 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-5&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

## Implementación

* **Responsable:** Jesús Enrique Quesada Díaz · **Sprint:** SP01 · **PR:** [#20](https://github.com/jhon0520/Andes-Vynils-App/pull/20)
* **Cómo se llega:** pestaña Artistas de la barra inferior. Cada artista abre su detalle (HU04).

| Capa | Clases |
|---|---|
| Pantalla y ViewModel | `ArtistListScreen`, `ArtistListViewModel` (filtro por tipo) |
| Caso de uso | `GetArtistsUseCase`: une músicos y bandas y asigna la banda de cada músico |
| Repository | `ArtistRepository.getArtists()` en `ArtistRepositoryImpl` |
| Service Adapter | `ArtistApi.getMusicians()`, `ArtistApi.getBands()` |
| Ruta | `ArtistsRoute` |

Diagramas y secuencia en [SP01 · Diseño arquitectónico](SP01-Arquitectura#hu03--listado-de-artistas).

**Pruebas:**

| Tipo | Archivo | Casos |
|---|---|---|
| Unitarias | `GetArtistsUseCaseTest`, `ArtistListViewModelTest` | 12 |
| UI de componente | `ArtistListContentTest` | 7 |
| E2E con backend real | `HU03ArtistListE2ETest` | 3 |
| E2E con backend falso | `HU03ArtistListErrorE2ETest` | 2 |
| Kraken | `HU03-artist-list.feature` | K-HU03-01 |

Resultados del 21/11/2026: 170 unitarias en verde en la JVM local (rama `develop`); 62 E2E Compose en verde en un Motorola moto e20 (API 30) contra BackVynils local en Docker. En el moto e20 el escenario K-HU03-01 falló porque el músico semilla quedaba fuera de pantalla al volver a la pestaña Músicos; se agregó un paso de *scroll* (PR #51). Al volver a correrlo el mismo día en el moto e20 contra BackVynils local, K-HU03-01 pasó: 19 de 19 pasos en 57 s.
