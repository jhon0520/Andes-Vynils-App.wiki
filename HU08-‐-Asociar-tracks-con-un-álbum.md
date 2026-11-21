# Historia de Usuario: HU08 · Asociar tracks a un álbum

* **ID:** HU08
* **Prioridad:** Media
* **Estimación:** 5 puntos

## Descripción
**Como** coleccionista,  
**quiero** agregar tracks a un álbum,  
**para** actualizar el catálogo.

## Criterios de Aceptación
- [x] El botón «Agregar track» aparece en el detalle del álbum solo con perfil coleccionista, y también se llega desde la confirmación de HU07.
- [x] La hoja de agregar track muestra el álbum, los tracks actuales y la posición que ocupará el nuevo (por ejemplo, A3).
- [x] Nombre y duración son obligatorios; la duración usa el formato mm:ss con segundos entre 00 y 59.
- [x] El botón «Agregar track» queda deshabilitado mientras falte un dato o la duración no sea válida.
- [x] Al guardar, la hoja se cierra y el detalle del álbum muestra el track nuevo en el tracklist.
- [x] Si el servicio falla, se muestra el mensaje de error y se conservan los datos ingresados.
- [x] «Cancelar» cierra la hoja sin cambios.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `POST /albums/{id}/tracks`
* Diseño de la HU08 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=3-13&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

## Implementación

* **Responsable:** Juan Martin Santos Ayala · **Sprint:** SP03 · **PR:** [#49](https://github.com/jhon0520/Andes-Vynils-App/pull/49), integrado en [#50](https://github.com/jhon0520/Andes-Vynils-App/pull/50)
* **Cómo se llega:** botón «Agregar track» del detalle del álbum (HU02) con perfil coleccionista, o «Agregar tracks» en la confirmación de HU07. No tiene ruta propia: es una hoja inferior dentro del detalle.

| Capa | Clases |
|---|---|
| Hoja y ViewModel | `AddTrackSheet`, `AddTrackViewModel` (`ui/album/track`): posición del nuevo track y duración mm:ss |
| Caso de uso | `AddTrackUseCase` |
| Repository | `AlbumRepository.addTrack(albumId, newTrack)` en `AlbumRepositoryImpl` |
| Service Adapter | `AlbumApi.addTrack(id, body)` con `TrackRequestDto` |
| Modelo | `NewTrack` |
| Ruta | `AlbumDetailRoute(albumId, openAddTrack = true)` abre el detalle con la hoja abierta |

**Pruebas:**

| Tipo | Archivo | Casos |
|---|---|---|
| Unitarias | `AddTrackUseCaseTest`, `AddTrackViewModelTest`, más casos de `addTrack` en `AlbumRepositoryImplTest` | 10 propias |
| UI de componente | `AddTrackContentTest` | 6 |
| E2E con backend real | `HU08AddTrackE2ETest`: el track nuevo aparece en el tracklist, «Cancelar» cierra sin cambios | 2 |
| E2E con backend falso | `HU08AddTrackErrorE2ETest`: 500 conserva los datos y reintenta, sin conexión, rechazo del servicio | 3 |
| Kraken | `HU08-add-track.feature` | K-HU08-01 |

Resultados del 21/11/2026: 170 unitarias en verde en la JVM local (rama `develop`); 62 E2E Compose en verde en un Motorola moto e20 (API 30) contra BackVynils local en Docker. El escenario K-HU08-01 también pasó.
