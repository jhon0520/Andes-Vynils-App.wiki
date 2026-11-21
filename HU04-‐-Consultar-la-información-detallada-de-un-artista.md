# Historia de Usuario: HU04 · Consultar el detalle de un artista

* **ID:** HU04
* **Prioridad:** Media
* **Estimación:** 8 puntos

## Descripción
**Como** usuario visitante,  
**quiero** ver el detalle de un artista,  
**para** ampliar la información sobre él.

## Criterios de Aceptación
- [x] La variante banda muestra imagen cuadrada, nombre, fecha de creación, descripción, integrantes, discografía y premios.
- [x] La variante músico muestra imagen redonda, nombre, fecha de nacimiento, descripción, discografía y premios.
- [x] Si la banda no tiene integrantes o el músico no pertenece a una banda, se muestra un mensaje vacío en esa sección.
- [x] Cada premio muestra nombre, organización y fecha de premiación (dd/mm/aaaa).
- [x] Cada álbum de la discografía muestra portada, nombre, año y sello, y al tocarlo abre su detalle (HU02).
- [x] Si el artista no existe (respuesta 404), se muestra la pantalla de «no encontrado».
- [x] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra un mensaje de error con «Reintentar».

## Notas Técnicas / Adjuntos
* Endpoints asociados: `GET /bands/{id}`, `GET /musicians/{id}` y `GET /performerprizes`
* El artista trae sus premios solo con id y fecha; el nombre y la organización se obtienen de `GET /performerprizes`.
* Diseño de la HU04 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-6&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

## Implementación

* **Responsable:** Juan Martín Santos (@JMarts32) · **Sprint:** SP02 · **Issue:** [#4](https://github.com/jhon0520/Andes-Vynils-App/issues/4)
* **Cómo se llega:** desde la lista de artistas (HU03), tocando un músico o una banda. Desde la discografía se abre el detalle del álbum (HU02).

| Capa | Clases |
|---|---|
| Pantalla y ViewModel | `ArtistDetailScreen`, `ArtistDetailContent`, `ArtistDetailViewModel` (`ui/artist/detail`) |
| Caso de uso | `GetArtistDetailUseCase`: cruza los premios con `GET /performerprizes` y busca la banda del músico |
| Repository | `ArtistRepository.getArtist(id, type)`, `getBands()`, `getPerformerPrizes()` en `ArtistRepositoryImpl` |
| Service Adapter | `ArtistApi.getMusician(id)`, `getBand(id)`, `getPerformerPrizes()` |
| Modelo | `ArtistDetail`, `ArtistPrize` |
| Ruta | `ArtistDetailRoute(artistId, type)` |

Diagramas, decisiones y secuencia en [SP02 · Diseño arquitectónico](SP02‐Arquitectura#hu04--detalle-de-artista).

**Pruebas** (detalle en [SP02 · Estrategia de pruebas](SP02‐Estrategia‐de‐pruebas#hu04--detalle-de-artista)):

| Tipo | Archivo | Casos |
|---|---|---|
| Unitarias | `ArtistRepositoryImplTest`, `GetArtistDetailUseCaseTest`, `ArtistDetailViewModelTest` | 15 |
| UI de componente | `ArtistDetailContentTest` | 6 |
| E2E con backend falso | `HU04ArtistDetailErrorE2ETest` | E2E-HU04-04 a 07 |
| E2E con backend real | `HU04ArtistDetailE2ETest` | E2E-HU04-01, 02, 03 y 08 |
| Kraken | `HU04-artist-detail.feature` | K-HU04-01 |

Resultados del 21/11/2026: 170 unitarias en verde en la JVM local (rama `develop`); 62 E2E Compose en verde en un Motorola moto e20 (API 30) contra BackVynils local en Docker. El escenario K-HU04-01 también pasó. Desde el sprint 3 también se llega a esta pantalla desde los artistas favoritos de un coleccionista (HU06).
