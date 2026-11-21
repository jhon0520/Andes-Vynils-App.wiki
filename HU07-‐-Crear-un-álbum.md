# Historia de Usuario: HU07 · Crear un álbum

* **ID:** HU07
* **Prioridad:** Alta
* **Estimación:** 8 puntos

## Descripción
**Como** coleccionista,  
**quiero** agregar un álbum al listado,  
**para** que quede disponible en el catálogo de Vinilos.

## Criterios de Aceptación
- [x] El formulario se abre desde el botón «Crear álbum» del catálogo, visible solo con perfil coleccionista.
- [x] Son obligatorios: URL de la portada, nombre, fecha de lanzamiento, género, sello y descripción.
- [x] La URL de la portada debe empezar por https://; al pegarla se muestra una vista previa de la portada.
- [x] La fecha de lanzamiento usa el formato dd/mm/aaaa y no puede ser futura.
- [x] El género se elige entre Clásica, Salsa, Rock y Folk (valores del servicio: Classical, Salsa, Rock, Folk); el sello, entre Sony Music, EMI, Discos Fuentes, Elektra y Fania Records.
- [x] La descripción admite hasta 500 caracteres y muestra el contador.
- [x] El botón «Crear álbum» permanece deshabilitado hasta que el formulario sea válido.
- [x] Cada error aparece bajo su campo, y un aviso arriba indica cuántos campos revisar.
- [x] Durante el envío el botón muestra que está enviando y no permite un segundo envío.
- [x] Si el servicio rechaza o falla (400, 412 o 500), se muestra el mensaje y se conservan los datos ingresados.
- [x] Al crear el álbum se confirma con las opciones «Agregar tracks» (HU08), «Ver álbum» y «Ahora no», y el álbum aparece en el catálogo.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `POST /albums`
* Diseño de la HU07 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-9&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

## Implementación

* **Responsable:** Juan Martin Santos Ayala · **Sprint:** SP03 · **PR:** [#48](https://github.com/jhon0520/Andes-Vynils-App/pull/48), integrado en [#50](https://github.com/jhon0520/Andes-Vynils-App/pull/50)
* **Cómo se llega:** botón «Crear álbum» del catálogo (HU01), solo con perfil coleccionista. Al terminar, «Agregar tracks» abre el detalle con la hoja de HU08 y «Ver álbum» abre el detalle (HU02).

| Capa | Clases |
|---|---|
| Pantalla y ViewModel | `AlbumCreateScreen`, `AlbumCreateViewModel` (`ui/album/create`): validación por campo, errores solo en campos ya tocados y estado de envío |
| Caso de uso | `CreateAlbumUseCase` |
| Repository | `AlbumRepository.createAlbum(newAlbum)` en `AlbumRepositoryImpl` |
| Service Adapter | `AlbumApi.createAlbum(body)` con `AlbumRequestDto` |
| Modelo | `NewAlbum` |
| Componente compartido | `MaskedDigitsTransformation` (fecha dd/mm/aaaa) |
| Ruta | `AlbumCreateRoute` |

**Pruebas:**

| Tipo | Archivo | Casos |
|---|---|---|
| Unitarias | `CreateAlbumUseCaseTest`, `AlbumCreateViewModelTest`, más casos de `createAlbum` en `AlbumRepositoryImplTest` y `AlbumTest` | 13 propias |
| UI de componente | `AlbumCreateContentTest` | 8 |
| E2E con backend real | `HU07AlbumCreateE2ETest`: botón deshabilitado hasta completar, el álbum creado aparece en el catálogo, «Ver álbum» y volver | 3 |
| E2E con backend falso | `HU07AlbumCreateErrorE2ETest`: 400 conserva los datos y reintenta, 412, 500 | 3 |
| Kraken | `HU07-album-create.feature` | K-HU07-01 |

Resultados del 21/11/2026: 170 unitarias en verde en la JVM local (rama `develop`); 62 E2E Compose en verde en un Motorola moto e20 (API 30) contra BackVynils local en Docker. El escenario K-HU07-01 también pasó.
