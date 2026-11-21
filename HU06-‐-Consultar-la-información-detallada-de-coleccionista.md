# Historia de Usuario: HU06 · Consultar el detalle de un coleccionista

* **ID:** HU06
* **Prioridad:** Media
* **Estimación:** 8 puntos

## Descripción
**Como** usuario visitante,  
**quiero** ver el detalle de un coleccionista,  
**para** conocer sus gustos musicales.

## Criterios de Aceptación
- [x] Muestra el nombre del coleccionista y sus datos de contacto: teléfono y correo.
- [x] Muestra sus artistas favoritos; tocar uno abre su detalle (HU04).
- [x] Muestra los álbumes de su colección con precio y estado (Activo o Inactivo); tocar uno abre su detalle (HU02).
- [x] Muestra las reseñas que ha escrito, con su calificación y el álbum al que pertenecen.
- [x] Cada sección sin datos (favoritos, colección o reseñas) muestra un mensaje vacío.
- [x] Si el coleccionista no existe (respuesta 404), se muestra la pantalla de «no encontrado».
- [x] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra un mensaje de error con «Reintentar».

## Notas Técnicas / Adjuntos
* Endpoints asociados: `GET /collectors/{id}` y `GET /collectors/{id}/albums`
* El precio no trae moneda en el servicio, por lo que se muestra sin símbolo de moneda.
* Diseño de la HU06 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=3-9&t=eAkbsfly3dKv5HI9-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

## Implementación

* **Responsable:** Jhon Edman Linares Rivera · **Sprint:** SP03 · **PR:** [#51](https://github.com/jhon0520/Andes-Vynils-App/pull/51)
* **Cómo se llega:** desde el listado de coleccionistas (HU05). Los favoritos abren el detalle del artista (HU04) y los álbumes de la colección y de las reseñas abren el detalle del álbum (HU02).

| Capa | Clases |
|---|---|
| Pantalla y ViewModel | `CollectorDetailScreen`, `CollectorDetailViewModel` (`ui/collector/detail`) |
| Caso de uso | `GetCollectorDetailUseCase`: une el coleccionista con su colección y busca en el catálogo el álbum de cada reseña |
| Repository | `CollectorRepository.getCollector(id)`, `getCollectorAlbums(id)` en `CollectorRepositoryImpl`; `AlbumRepository.getAlbums()` |
| Service Adapter | `CollectorApi.getCollector(id)`, `CollectorApi.getCollectorAlbums(id)` |
| Modelo | `CollectorDetail` |
| Componente compartido | `RatingStars` (también en las reseñas de HU02) |
| Ruta | `CollectorDetailRoute(collectorId)` |

* Endpoint adicional: `GET /albums`, para saber a qué álbum pertenece cada reseña.

**Pruebas:**

| Tipo | Archivo | Casos |
|---|---|---|
| Unitarias | `GetCollectorDetailUseCaseTest`, `CollectorDetailViewModelTest`, más casos nuevos en `CollectorRepositoryImplTest` y `CollectorMapperTest` | 9 propias |
| UI de componente | `CollectorDetailContentTest` | 9 |
| E2E con backend real | `HU06CollectorDetailE2ETest`: contacto, favoritos, colección y reseñas; abrir un favorito; abrir un álbum de la colección; volver al listado | 4 |
| E2E con backend falso | `HU06CollectorDetailErrorE2ETest`: sin conexión y «Reintentar», 404 sin reintento, reseña con su álbum y la colección con precio y estado, secciones vacías | 4 |
| Kraken | `HU06-collector-detail.feature` | K-HU06-01 |

Resultados del 21/11/2026: 170 unitarias en verde en la JVM local (rama `develop`); 62 E2E Compose en verde en un Motorola moto e20 (API 30) contra BackVynils local en Docker. El escenario K-HU06-01 también pasó.
