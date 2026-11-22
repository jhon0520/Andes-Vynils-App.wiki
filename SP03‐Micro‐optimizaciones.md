# SP03 · Micro-optimizaciones

Esta página sigue a [SP02 · Micro-optimizaciones](SP02‐Micro‐optimizaciones). Cubre lo que agregaron HU06, HU07 y HU08 (PR [#50](https://github.com/jhon0520/Andes-Vynils-App/pull/50) y [#51](https://github.com/jhon0520/Andes-Vynils-App/pull/51)) y el cierre del sprint en la rama `feature/sp3-accesibilidad`. Las prácticas generales de memoria, ANR y accesibilidad están en [SP03 · Buenas prácticas](SP03‐Buenas‐prácticas).

## A. Lo que trajeron HU06–HU08

| # | Micro-optimización | Dónde | Por qué |
|---|---|---|---|
| A1 | **Tres peticiones en paralelo** para el detalle del coleccionista: el coleccionista, su colección y el catálogo (para saber de qué álbum es cada reseña) | `GetCollectorDetailUseCase` (`coroutineScope { async { } }`) | El tiempo de carga es el de la petición más lenta, no la suma de las tres. |
| A2 | **El catálogo sale de la caché** para cruzar las reseñas | `GetCollectorDetailUseCase` → `AlbumRepository.getAlbums()` | Quien llega al coleccionista desde el catálogo ya lo tiene en `RepositoryCache`, así que de esas tres peticiones solo dos van a la red. |
| A3 | **Cruce por id con `SparseArrayCompat`** (reseña → álbum) | `GetCollectorDetailUseCase` | Claves `int` primitivas: no hay `Pair` ni `Integer` por cada comentario, como en el cruce de autores de HU02 (C2 del SP02). |
| A4 | El cruce corre en el *pool* **Default** | `withContext(defaultDispatcher)` en `GetCollectorDetailUseCase` | Es trabajo de CPU: no ocupa el hilo principal ni el *pool* de IO. |
| A5 | Si el catálogo falla, el detalle se muestra igual | `catalogOrEmpty()` en `GetCollectorDetailUseCase` | El álbum de la reseña es un dato extra: un error ahí no cuesta una pantalla de error ni un reintento completo. |
| A6 | **La caché se invalida solo después de escribir con éxito** | `AlbumRepositoryImpl.createAlbum()` (HU07) y `addTrack()` (HU08) → `invalidateAlbums()` | Si el backend rechaza el álbum o el track, la caché sigue sirviendo el catálogo sin volver a pedirlo. Si lo acepta, la siguiente visita trae los datos nuevos. |
| A7 | **Acciones del formulario creadas una vez** | `AlbumCreateScreen`: `remember(viewModel, …) { AlbumCreateActions(…) }` | Las lambdas de los campos y botones del formulario no se recrean en cada tecla, así que Compose puede saltarse la recomposición de los campos que no cambiaron. |
| A8 | **Máscara visual en vez de reformatear el texto** | `MaskedDigitsTransformation` (fecha de HU07 y duración de HU08) | El estado guarda solo dígitos («01081984»); las barras y los dos puntos se dibujan con una `VisualTransformation`. El texto no se reconstruye en el ViewModel y el cursor no salta. |
| A9 | **Validación sin expresiones regulares** | `AlbumCreateViewModel`, `AddTrackViewModel` (constantes `DATE_DIGITS`, `DURATION_DIGITS`, `MAX_SECONDS`) | Fecha y duración se validan con el largo y comparaciones de enteros: no se compila ni ejecuta una `Regex` en cada tecla. |

## B. Ajustes del cierre del sprint 3

| # | Cambio | Dónde | Antes | Después | Por qué |
|---|---|---|---|---|---|
| B1 | **Orden sin copias en minúscula** en el detalle del coleccionista | `GetCollectorDetailUseCase` | `sortedBy { it.name.lowercase() }` (favoritos y colección) | `sortedWith(compareBy(String.CASE_INSENSITIVE_ORDER) { … })` | HU06 repetía el patrón que el SP02 ya había quitado (C3): `lowercase()` crea dos `String` nuevos en cada comparación. |
| B2 | **Miniaturas de Wikimedia del tamaño que se muestran** | `ImageRequestInterceptor` (cliente OkHttp de Coil) | Se pedía la foto de 800 px, que además fallaba (400) | Ancho permitido más cercano, máximo **500 px** | La foto se muestra a 160 dp (unos 480 px en el moto g13): pedir 500 px en lugar de 800 px descarga y decodifica cerca del 40 % de los píxeles. También corrige el defecto [#59](https://github.com/jhon0520/Andes-Vynils-App/issues/59). |
| B3 | **Lint `ComposableLambdaParameterPosition`** | `FormDropdown` de `AlbumCreateScreen` | La lambda `@Composable optionLabel` estaba en medio de los parámetros | Va al final | Es la convención de Compose: permite usarla como *trailing lambda* y deja estable el orden de los parámetros. |
| B4 | **Lint estricto en cada build** (`UnusedResources`, `Overdraw`, `UselessParent`, `UselessLeaf` como error) | Bloque `lint { }` de `app/build.gradle.kts`, del SP02 | — | HU06–HU08 entraron sin recursos sin uso ni *overdraw* | Si HU06–HU08 hubieran dejado un recurso sin usar, el build habría fallado. |

## C. Reporte de Lint

`./gradlew lintDebug` sobre `feature/sp3-accesibilidad` (21/11/2026), con la configuración estricta del SP02:

| Cantidad | ID | Categoría | Decisión |
|---:|---|---|---|
| 0 | Errores | — | — |
| 0 | `ComposableLambdaParameterPosition` | Correctness | Corregido (B3; antes había 1) |
| 0 | `UnusedResources`, `Overdraw`, `UselessParent`, `UselessLeaf` | Performance | Sin casos: HU06–HU08 no agregaron recursos sin uso |
| 30 | `GradleDependency` | Correctness | Se mantienen: actualizar Compose, Hilt o AGP a pocos días de la entrega final es más riesgoso que el aviso |
| 29 | `NewerVersionAvailable` | Correctness | Igual que la anterior |
| 3 | `AndroidGradlePluginVersion` | Correctness | Igual que la anterior |
| 2 | `MonochromeLauncherIcon` | Usability: Icons | Igual que en el SP02: el ícono temático de Android 13 queda fuera del alcance |
| 1 | `OldTargetApi` | Correctness | `targetSdk` se mantiene; subirlo cambia comportamientos del sistema y requiere su propia ronda de pruebas |
| **65** | | | |

Frente al cierre del SP02 (57 advertencias, 0 errores), las 8 advertencias nuevas son todas de versiones de dependencias (`GradleDependency`, `NewerVersionAvailable`). Aparecieron porque salieron versiones nuevas de las librerías, no por código nuevo. Ninguna advertencia de las categorías *Performance*, *Accessibility* o *Usability* (salvo el ícono) quedó abierta.
