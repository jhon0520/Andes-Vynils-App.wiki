# SP02 · Micro-optimizaciones y buenas prácticas de desempeño

Prácticas de desempeño aplicadas a la app para las 5 HU de las iteraciones 1 y 2, siguiendo los capítulos 11 y 12 del libro *Mobile App Development* y los codelabs de corrutinas, caché y micro-optimizaciones del curso. La página tiene cuatro partes:

| Parte | Qué cubre | Rama / PR |
|---|---|---|
| [A. Evitar ANRs](#a-evitar-anrs-dispatchers) | Red, parseo, mapeo, orden y cruces de listas fuera del hilo principal | `feature/sp2-desempeno` |
| [B. Memoria y caché](#b-memoria-y-caché) | Caché en memoria en los repositorios, caché de imágenes y liberación con `onTrimMemory` | `feature/sp2-desempeno` |
| [C. Micro-optimizaciones de código](#c-micro-optimizaciones-de-código) | Ciclos indexados, estructuras sin *boxing*, trabajo fuera de los ciclos | `feature/sp2-desempeno` |
| [D. Tamaño del APK y Lint](#d-tamaño-del-apk-y-lint) | R8, reducción de recursos y Lint estricto | `feature/micro-optimizaciones` (PR #31) |

El efecto medido de cada parte está en [SP02 · Perfilamiento › Antes y después](SP02‐Perfilamiento#5-antes-y-después-de-las-optimizaciones).

---

## A. Evitar ANRs (dispatchers)

Android dibuja un *frame* cada 16 ms y muestra el diálogo *Application Not Responding* si el hilo principal no responde en 5 s. Retrofit ya hace la llamada de red en sus hilos, pero el **parseo del JSON, el mapeo DTO → dominio, el orden y los cruces de listas** se ejecutaban en el hilo que llamaba, y en la app ese es `viewModelScope`, es decir, el hilo `main`.

| # | Cambio | Dónde | Por qué |
|---|---|---|---|
| A1 | Calificadores `@IoDispatcher` y `@DefaultDispatcher`, provistos por Hilt (`Dispatchers.IO` y `Dispatchers.Default`) | `domain/coroutines/DispatcherQualifiers.kt`, `di/DispatchersModule.kt` | El dispatcher se **inyecta**: en la app es IO o Default, y en las pruebas es `Dispatchers.Unconfined` (o un `RecordingDispatcher` que comprueba que hubo cambio de hilo). |
| A2 | Repositorios con `withContext(ioDispatcher)` | `AlbumRepositoryImpl`, `ArtistRepositoryImpl`, `CollectorRepositoryImpl` | Red, parseo y mapeo corren en el *pool* de IO. |
| A3 | Casos de uso con `withContext(defaultDispatcher)` | `GetAlbumsUseCase`, `GetArtistsUseCase`, `GetCollectorsUseCase`, `GetAlbumDetailUseCase` | Ordenar y cruzar listas es trabajo de CPU: va al *pool* Default, que tiene tantos hilos como núcleos. |

**Antes**

```kotlin
override suspend fun getAlbums(): List<Album> = safeApiCall {
    api.getAlbums().map { it.toDomain() }          // corría en el hilo que llamaba (main)
}
```

**Después**

```kotlin
class AlbumRepositoryImpl @Inject constructor(
    private val api: AlbumApi,
    private val cache: RepositoryCache,
    @IoDispatcher private val ioDispatcher: CoroutineDispatcher,
) : AlbumRepository {
    override suspend fun getAlbums(): List<Album> {
        cache.albums?.let { return it }
        val albums = withContext(ioDispatcher) {
            safeApiCall { api.getAlbums().fastMap { it.toDomain() } }
        }
        cache.albums = albums
        return albums
    }
}
```

```kotlin
// GetArtistsUseCase: cruzar músicos con su banda y ordenar, fuera del hilo main
return withContext(defaultDispatcher) { /* … */ artists.fastMap { … }.sortedWith(BY_NAME) }
```

**Pruebas:** `AlbumRepositoryImplTest` › *the network call and the mapping run on the io dispatcher* y `GetAlbumsUseCaseTest` › *sorting runs on the default dispatcher*.

## B. Memoria y caché

| # | Cambio | Dónde | Por qué |
|---|---|---|---|
| B1 | **`RepositoryCache`** (`@Singleton`): listas de álbumes, artistas y coleccionistas, y el detalle de álbum en un **`LruCache` de máximo 20 entradas** | `data/cache/RepositoryCache.kt` | Volver a una pantalla ya cargada no repite la petición, el parseo ni la creación de objetos. El LRU acota la memoria: si se abren muchos álbumes, se descarta el que se usó hace más tiempo. Solo se guardan respuestas exitosas, así que «Reintentar» siempre vuelve a la red. |
| B2 | Los repositorios consultan la caché antes que la red | `*RepositoryImpl` | El detalle de álbum pide `/collectors` en cada apertura para nombrar a los autores de las reseñas: con la caché, esa petición se hace una sola vez. |
| B3 | Caché de imágenes de Coil configurada: memoria al **20 %** de la memoria de la app y disco de **50 MB** (`image_cache`) | `WineMusicApp.newImageLoader()` | Las portadas no se descargan ni se decodifican dos veces al hacer scroll o volver al catálogo. `respectCacheHeaders(false)` porque los servidores externos de las portadas suelen prohibir la caché. |
| B4 | Portadas decodificadas en **RGB_565** (`allowRgb565(true)`) | `WineMusicApp` | Las portadas son JPEG opacos: 2 bytes por píxel en lugar de 4, es decir, la mitad de memoria por bitmap. |
| B5 | **`onTrimMemory`**: con `TRIM_MEMORY_BACKGROUND` o superior se vacía `RepositoryCache` | `WineMusicApp.onTrimMemory()` | Si la app está en segundo plano y el sistema necesita memoria, la app libera lo que puede volver a pedir. Coil ya libera su propia caché de memoria. |

```kotlin
@Singleton
class RepositoryCache @Inject constructor() {
    @Volatile var albums: List<Album>? = null
    val albumDetails = LruCache<Int, Album>(MAX_ALBUM_DETAILS)   // androidx.collection, acotado
    @Volatile var artists: List<Artist>? = null
    @Volatile var collectors: List<Collector>? = null
    fun invalidateAlbums() { albums = null; albumDetails.evictAll() }
    fun clear() { invalidateAlbums(); artists = null; collectors = null }
}
```

> **Para las HU de escritura (sprint 3):** después de crear un álbum (HU07), agregar tracks (HU08) o comentar (HU09), el caso de uso debe llamar a `RepositoryCache.invalidateAlbums()` para que el catálogo y el detalle se vuelvan a pedir.

**Pruebas:** `RepositoryCacheTest` (LRU acotado, `clear()`, `invalidateAlbums()`) y `*RepositoryImplTest` (segunda carga sin red, errores no cacheados, tras `clear()` se vuelve a pedir).

## C. Micro-optimizaciones de código

| # | Micro-optimización | Dónde | Antes | Después | Por qué |
|---|---|---|---|---|---|
| C1 | **Ciclos indexados** en lugar de iteradores | `util/FastCollections.kt` (`fastMap`, `fastForEach`); usados en mappers, repositorios, casos de uso y `AlbumDetailScreen` | `list.map { … }`, `list.forEach { … }` | `for (index in indices)` con `ArrayList(size)` | No se crea un `Iterator` por recorrido y la lista resultado se dimensiona una sola vez, sin crecer ni copiarse. Es lo mismo que hace Compose con `fastMap` / `fastForEach`. |
| C2 | **`SparseArrayCompat`** en lugar de `flatMap { it to name }.toMap()` | `GetArtistsUseCase` (banda por músico), `GetAlbumDetailUseCase` (autor por reseña) | Un `Pair` y un `Integer` (*boxing*) por elemento, más un `HashMap` | Claves `int` primitivas, sin `Pair` ni *boxing* | Menos objetos de vida corta, así que hay menos recolecciones de basura (GC). |
| C3 | Orden con **`String.CASE_INSENSITIVE_ORDER`** | `GetAlbumsUseCase`, `GetArtistsUseCase`, `GetCollectorsUseCase` | `sortedBy { it.name.lowercase() }` | `sortedWith(compareBy(String.CASE_INSENSITIVE_ORDER) { it.name })` | `lowercase()` dentro del selector crea dos `String` nuevos en **cada comparación** (n·log n veces). El comparador compara sin crear copias. |
| C4 | Una sola lista con capacidad exacta | `ArtistRepositoryImpl` | `musicians.map {…} + bands.map {…}` (3 listas) | `ArrayList(m + b)` llenada con `fastForEach` | Se evitan dos listas intermedias y la copia que hace `+`. |
| C5 | **Trabajo fuera del ciclo**: la búsqueda se normaliza una vez | `AlbumListViewModel` | `filter { it.matches(query.normalized(), genre) }` (normalizaba la consulta **una vez por álbum**) | `val needle = query.normalized()` antes del `filter` | Quita una normalización Unicode y una expresión regular por álbum en cada tecla. |
| C6 | **Regex compilada una vez** | `collectorInitials` (`CollectorPickerViewModel`) | `split(Regex("\\s+"))` en cada fila | Constante `WHITESPACE` | Compilar una expresión regular es costoso; antes se hacía por cada coleccionista mostrado. |
| C7 | **Valores derivados calculados una vez** (`lazy`) | `Album.numberedTracks`, `Album.performerNames` | Propiedades `get()` recalculadas en cada recomposición | `by lazy(PUBLICATION)` y ciclo indexado | Compose lee estas propiedades en cada recomposición del catálogo y del detalle. Ahora se calculan una vez por álbum. |

Ejemplo (C2), cruce de autores de reseñas:

```kotlin
// Antes: un Pair y un Integer por comentario, y un HashMap
val authorByCommentId = collectors
    .flatMap { collector -> collector.commentIds.map { it to collector.name } }
    .toMap()

// Después: claves int primitivas y ciclos indexados
val authorByCommentId = SparseArrayCompat<String>()
loadedCollectors.fastForEach { collector ->
    collector.commentIds.fastForEach { commentId -> authorByCommentId.put(commentId, collector.name) }
}
```

**Pruebas:** `FastCollectionsTest`, más toda la regresión de casos de uso y ViewModels. Los resultados no cambian; solo cambia cómo se calculan.

---

## D. Tamaño del APK y Lint

Herramientas: **Android Lint** (AGP 8.8.0), **R8** y **apkanalyzer**. Rama: `feature/micro-optimizaciones` (PR #31).

### Resumen de resultados

| Métrica (APK release) | Antes | Después | Cambio |
| :--- | ---: | ---: | ---: |
| Tamaño del APK | 8.43 MB | 2.18 MB | **−74 %** |
| Tamaño de descarga | 7.98 MB | 2.02 MB | **−75 %** |
| Archivos dex | 2 | 1 | −1 |
| Bytecode dex (sin comprimir) | 21.0 MB | 2.77 MB | **−87 %** |
| Referencias a métodos | 108,537 | 19,612 | **−82 %** |
| `resources.arsc` | 441 KB | 163 KB | −63 % |
| Archivos en el APK | 203 | 150 | −53 |
| Errores de Lint (configuración estricta) | 8 | 0 | −8 |
| Warnings de Lint | 63 | 57 | −6 |
| `minSdk` | 24 (Android 7.0) | 21 (Android 5.0 L) | Más dispositivos soportados |

Medido el 08/11/2026 con `apkanalyzer` sobre `app-release-unsigned.apk`, compilado desde `develop` (antes) y desde `feature/micro-optimizaciones` (después).

### Micro-optimizaciones aplicadas

| # | Optimización | Dónde | Por qué |
| :---: | :--- | :--- | :--- |
| 1 | **R8 activado** (`isMinifyEnabled = true`) en release | `app/build.gradle.kts` | Elimina clases y métodos que no se usan, de la app y de sus librerías (Compose, Material 3, Hilt, Retrofit), y optimiza el bytecode. Las referencias a métodos bajan de 108K a 19K, por debajo del límite de 64K de un dex, así que la app carga un solo dex y usa menos memoria al arrancar. |
| 2 | **Reducción de recursos** (`isShrinkResources = true`) en release | `app/build.gradle.kts` | Quita del APK los recursos que no referencia el código, incluidos los de las librerías. |
| 3 | **Recursos sin uso eliminados**: 7 colores de la plantilla (`purple_*`, `teal_*`, `black`, `white`) y el drawable `ic_launcher_background.xml` | `res/values/colors.xml`, `res/drawable/` | Lint `UnusedResources` (Performance). El ícono adaptativo usa el color `@color/ic_launcher_background`, no el drawable. |
| 4 | **Strings duplicados unificados**: `album_track_count` → `tracks`; `genre_all` y `artist_type_all` → `filter_all` | `res/values/strings.xml`, `AlbumDetailScreen`, `AlbumListScreen`, `ArtistListScreen` | Lint `DuplicateStrings` (Performance: Application Size). |
| 5 | **Label redundante** del `MainActivity` eliminado | `AndroidManifest.xml` | Lint `RedundantLabel`: la actividad hereda el label de la aplicación. |
| 6 | **`minSdk` bajado de 24 a 21** | `app/build.gradle.kts` | El curso prueba la app desde Android L. Lint no reporta usos de API nuevas (`NewApi`) con `minSdk 21`. |
| 7 | **Lint estricto en el build** | Bloque `lint { }` en `app/build.gradle.kts` | Se activan todos los chequeos (`checkAllWarnings`) y se tratan como **error** `UnusedResources`, `Overdraw`, `UselessParent`, `UselessLeaf` y `UseCompoundDrawables`. Así, un recurso sin usar o un problema de overdraw rompe el build y no vuelve a entrar. |

### Reporte de Lint

#### Antes (configuración por defecto)

| Cantidad | ID | Categoría |
| ---: | :--- | :--- |
| 27 | `GradleDependency` | Correctness |
| 8 | `UnusedResources` | Performance |
| 3 | `AndroidGradlePluginVersion` | Correctness |
| 2 | `MonochromeLauncherIcon` | Usability: Icons |
| 1 | `RedundantLabel` | Correctness |
| **41** | | |

Con la configuración estricta aparecen además 28 `NewerVersionAvailable` y 2 `DuplicateStrings`, y los 8 `UnusedResources` pasan a ser **errores**: en total, 8 errores y 63 warnings.

#### Después

| Cantidad | ID | Categoría | Decisión |
| ---: | :--- | :--- | :--- |
| 0 | `UnusedResources`, `DuplicateStrings`, `RedundantLabel` | Performance / Correctness | Corregidos |
| 52 | `GradleDependency`, `NewerVersionAvailable` | Correctness | No se actualizan a mitad de sprint: subir Kotlin, Compose o Hilt cambia el build de todo el equipo. Se planea para el inicio del sprint 3, con las pruebas como red de seguridad. |
| 3 | `AndroidGradlePluginVersion` | Correctness | Igual que el anterior. |
| 2 | `MonochromeLauncherIcon` | Usability | No afecta el rendimiento. Pendiente de diseño. |

_Adjuntar capturas del reporte HTML de Lint antes y después._

### Cómo reproducirlo

```bash
./gradlew lintDebug         # reporte en app/build/reports/lint-results-debug.html
./gradlew assembleRelease   # APK con R8 en app/build/outputs/apk/release/
~/Android/Sdk/cmdline-tools/latest/bin/apkanalyzer apk file-size app/build/outputs/apk/release/app-release-unsigned.apk
~/Android/Sdk/cmdline-tools/latest/bin/apkanalyzer dex references app/build/outputs/apk/release/app-release-unsigned.apk
```

### Pendiente de verificar

- [ ] Ejecutar el APK release (con R8) en un emulador y revisar que HU01, HU02 y HU03 cargan datos del API. R8 puede quitar clases que se usan por reflexión; Retrofit, kotlinx.serialization y Hilt traen sus propias reglas, pero hay que confirmarlo en ejecución.
- [ ] Ejecutar la app en un emulador con **API 21** y pasar las pruebas E2E.
