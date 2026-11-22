# SP03 · Buenas prácticas de memoria, ANR y accesibilidad

Estas son las prácticas que la app aplica en las 8 HU, dónde están en el código y cómo se comprobaron. El detalle de cada micro-optimización está en [SP02 · Micro-optimizaciones](SP02‐Micro‐optimizaciones) y en [SP03 · Micro-optimizaciones](SP03‐Micro‐optimizaciones); el análisis de accesibilidad, en [SP03 · Accesibilidad](SP03‐Accesibilidad).

Los conteos de la última columna salen del código de la rama `feature/sp3-accesibilidad` (21/11/2026).

## 1. Evitar ANR (Application Not Responding)

Android muestra un ANR cuando el hilo principal deja de responder unos 5 segundos. La regla de la app es que **el hilo principal solo dibuja**: la red, el parseo, el mapeo, los cruces y los filtros van en otros hilos.

| # | Práctica | Cómo se aplica | Dónde | Evidencia |
|---|---|---|---|---|
| A1 | Red, parseo JSON y mapeo fuera del hilo principal | `withContext(ioDispatcher)` en cada función de los repositorios | `AlbumRepositoryImpl`, `ArtistRepositoryImpl`, `CollectorRepositoryImpl` | 11 usos |
| A2 | Trabajo de CPU (ordenar, cruzar listas) en el *pool* Default | `withContext(defaultDispatcher)` en los casos de uso | `GetAlbumsUseCase`, `GetArtistsUseCase`, `GetCollectorsUseCase`, `GetAlbumDetailUseCase`, `GetArtistDetailUseCase`, `GetCollectorDetailUseCase` | 7 usos |
| A3 | Filtros y búsqueda fuera del hilo principal | `combine(...)` + `flowOn(defaultDispatcher)` en los ViewModels | HU01 (búsqueda y género), HU03 (tipo), HU05 y el selector de coleccionista | 10 usos de `flowOn` |
| A4 | Dispatchers **inyectados**, no `Dispatchers.IO` a mano | Calificadores `@IoDispatcher` y `@DefaultDispatcher` de Hilt; en las pruebas se inyecta `Unconfined` o un `RecordingDispatcher` que comprueba el cambio de hilo | `di/DispatchersModule.kt` | Solo ese módulo usa `Dispatchers.IO` y `Dispatchers.Default` |
| A5 | Llamadas independientes en paralelo | `coroutineScope { async { } }`: el detalle de un álbum pide el álbum y los coleccionistas a la vez; el de un coleccionista, tres endpoints a la vez | Casos de uso de HU02, HU04 y HU06; `ArtistRepositoryImpl` | 10 bloques `async` |
| A6 | Corrutinas atadas al ciclo de vida | Solo `viewModelScope`; se cancelan al salir de la pantalla | ViewModels | 22 usos; 0 `GlobalScope`, 0 `runBlocking`, 0 `Thread.sleep` |
| A7 | La cancelación no se trata como error | Cada `catch (e: Exception)` vuelve a lanzar `CancellationException` antes | ViewModels y casos de uso | 26 usos |
| A8 | Detectar trabajo en el hilo principal durante el desarrollo | `StrictMode` (`detectAll`) en los builds debug | `WineMusicApp.enableStrictMode()` | 0 líneas de StrictMode en el logcat del emulador durante la exploración sistemática |
| A9 | Confirmar que no hay ANR | Perfilamiento: `logcat -b events` (`am_anr`). Pruebas de reconocimiento: monkey y exploración sistemática | `e2e/profiling`, `e2e/recognition` | **0 ANR** ([perfilamiento](SP03‐Perfilamiento), [reconocimiento](SP03‐Pruebas‐de‐reconocimiento)) |

## 2. Uso de memoria

| # | Práctica | Cómo se aplica | Dónde | Evidencia |
|---|---|---|---|---|
| M1 | No repetir peticiones ni recrear objetos al volver a una pantalla | `RepositoryCache` (`@Singleton`): listas completas y detalles de álbum y artista en `LruCache` de máximo 20 entradas | `data/cache/RepositoryCache.kt` | El LRU acota la memoria aunque se abran muchos detalles |
| M2 | Invalidar la caché después de escribir | `invalidateAlbums()` después de crear un álbum (HU07) o agregar un track (HU08), solo si el backend aceptó | `AlbumRepositoryImpl` | Pruebas de `AlbumRepositoryImplTest` |
| M3 | Liberar memoria cuando el sistema la pide | `onTrimMemory`: con `TRIM_MEMORY_BACKGROUND` o `RUNNING_CRITICAL` se vacía `RepositoryCache` (Coil libera la suya) | `WineMusicApp.onTrimMemory()` | |
| M4 | Imágenes con caché acotada | Coil: memoria al 20 % de la de la app, disco de 50 MB | `WineMusicApp.newImageLoader()` | |
| M5 | Bitmaps más livianos | `allowRgb565(true)`: las portadas son JPEG opacos, 2 bytes por píxel en lugar de 4 | `WineMusicApp` | La mitad de memoria por portada |
| M6 | Pedir imágenes del tamaño que se muestran | Las miniaturas de Wikimedia se piden de 500 px como máximo (antes 800 px) | `ImageRequestInterceptor` | [#59](https://github.com/jhon0520/Andes-Vynils-App/issues/59) |
| M7 | Menos objetos de vida corta | Ciclos indexados (`fastMap`, `fastForEach`) y `SparseArrayCompat` para cruces por id, sin *boxing* | `util/FastCollections.kt`, casos de uso | 55 usos de `fast*`, 12 de `SparseArrayCompat` |
| M8 | Comparar sin crear copias | `String.CASE_INSENSITIVE_ORDER` en lugar de `lowercase()` dentro del comparador | Casos de uso de listas y de HU06 | Ver [SP03 · Micro-optimizaciones](SP03‐Micro‐optimizaciones) |
| M9 | Valores derivados calculados una vez | `by lazy` en `Album.numberedTracks` y `Album.performerNames` | `domain/model/Album.kt` | No se recalculan en cada recomposición |
| M10 | Listas perezosas con claves estables | `LazyColumn` y `LazyVerticalGrid` con `key = …`: Compose reutiliza los ítems y solo compone los visibles | HU01, HU03, HU05 y el selector de coleccionista | 4 listas |
| M11 | La UI deja de observar cuando no se ve | `collectAsStateWithLifecycle()` en las pantallas y `stateIn(WhileSubscribed)` en los ViewModels | `ui/**` | 27 y 4 usos; 0 `LiveData` |
| M12 | APK más pequeño, menos código cargado | R8 y `shrinkResources` en release | `app/build.gradle.kts` | APK de 8.43 MB a 2.18 MB ([SP02](SP02‐Micro‐optimizaciones#d-tamaño-del-apk-y-lint)) |

## 3. Accesibilidad

| # | Práctica | Cómo se aplica | Dónde |
|---|---|---|---|
| X1 | Toda imagen con contenido tiene descripción | Portadas: «Portada de …»; fotos de artistas: «Foto de …». Los íconos decorativos quedan con `contentDescription = null` | `AlbumRecord`, `ArtistListScreen`, `ArtistDetailScreen`, `CollectorDetailScreen` |
| X2 | Nada se anuncia dos veces | Las filas tocables fusionan sus hijos en un solo anuncio. Las iniciales se ocultan con `invisibleToUser()` y los separadores «·» con `clearAndSetSemantics {}`. El título y el botón de HU07 y HU08 dicen cosas distintas | Pantallas de listas y detalles |
| X3 | Navegación por encabezados | `semantics { heading() }` en los 10 títulos de pantalla y en `SectionTitle` | `ui/components/DetailSections.kt` y pantallas |
| X4 | Área táctil de al menos 48 × 48 dp | La fila completa es el objetivo de toque; `IconButton` de Material; `sizeIn(minWidth = 48.dp, minHeight = 48.dp)` donde el texto es corto | «Leer más», pestañas de género |
| X5 | Contraste de al menos 4.5:1 en texto pequeño | Tokens del tema corregidos: terracota `#B53C0B` (5.02:1) y gris `#5E574E` (4.92:1 sobre arena) | `ui/theme/Color.kt` |
| X6 | El texto escala con la preferencia del sistema | Toda la tipografía en `sp`, desde `ui/theme/Type.kt`; ningún `fontSize` en `dp` | `ui/theme/Type.kt` |
| X7 | Rol y estado de cada control | `Role.Button`, `Role.Tab` en las pestañas, `Role.RadioButton` en el selector; las estrellas se leen «Calificación: 4 de 5» | Pantallas |
| X8 | Orden de lectura natural | La composición sigue el orden visual (arriba a abajo, de izquierda a derecha), sin `traversalIndex` ni `zIndex` | Todas |
| X9 | Prevenir regresiones | `AccessibilityAuditE2ETest` corre las reglas de ATF en las 10 pantallas y falla con cualquier ERROR | `app/src/androidTest/.../a11y/` |

## 4. Cómo se verifica

| Qué | Herramienta | Resultado (21/11/2026) |
|---|---|---|
| Hilo principal y ANR | StrictMode, perfilamiento, monkey, exploración sistemática | 0 ANR, 0 cierres |
| Memoria | Perfilamiento (`dumpsys meminfo`: PSS, Java, nativa, gráficos) | Ver [SP03 · Perfilamiento](SP03‐Perfilamiento) |
| Calidad del código | Lint estricto (`./gradlew lint`) | 0 errores; las advertencias que quedan son de versiones de dependencias |
| Accesibilidad | Accessibility Scanner (moto g13), ATF en pruebas, TalkBack | 0 errores ATF; 11 sugerencias del Scanner, todas justificadas |
