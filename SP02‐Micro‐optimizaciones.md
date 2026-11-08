# SP02 · Micro-optimizaciones

Micro-optimizaciones aplicadas a la app para las historias de las iteraciones 1 y 2. Herramientas: **Android Lint** (AGP 8.8.0), **R8** y **apkanalyzer**. Rama: `feature/micro-optimizaciones`.

## Resumen de resultados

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

## Micro-optimizaciones aplicadas

| # | Optimización | Dónde | Por qué |
| :---: | :--- | :--- | :--- |
| 1 | **R8 activado** (`isMinifyEnabled = true`) en release | `app/build.gradle.kts` | Elimina clases y métodos que no se usan, de la app y de sus librerías (Compose, Material 3, Hilt, Retrofit), y optimiza el bytecode. Las referencias a métodos bajan de 108K a 19K, por debajo del límite de 64K de un dex, así que la app carga un solo dex y usa menos memoria al arrancar. |
| 2 | **Reducción de recursos** (`isShrinkResources = true`) en release | `app/build.gradle.kts` | Quita del APK los recursos que no referencia el código, incluidos los de las librerías. |
| 3 | **Recursos sin uso eliminados**: 7 colores de la plantilla (`purple_*`, `teal_*`, `black`, `white`) y el drawable `ic_launcher_background.xml` | `res/values/colors.xml`, `res/drawable/` | Lint `UnusedResources` (Performance). El ícono adaptativo usa el color `@color/ic_launcher_background`, no el drawable. |
| 4 | **Strings duplicados unificados**: `album_track_count` → `tracks`; `genre_all` y `artist_type_all` → `filter_all` | `res/values/strings.xml`, `AlbumDetailScreen`, `AlbumListScreen`, `ArtistListScreen` | Lint `DuplicateStrings` (Performance: Application Size). |
| 5 | **Label redundante** del `MainActivity` eliminado | `AndroidManifest.xml` | Lint `RedundantLabel`: la actividad hereda el label de la aplicación. |
| 6 | **`minSdk` bajado de 24 a 21** | `app/build.gradle.kts` | El curso prueba la app desde Android L. Lint no reporta usos de API nuevas (`NewApi`) con `minSdk 21`. |
| 7 | **Lint estricto en el build** | Bloque `lint { }` en `app/build.gradle.kts` | Se activan todos los chequeos (`checkAllWarnings`) y se tratan como **error** `UnusedResources`, `Overdraw`, `UselessParent`, `UselessLeaf` y `UseCompoundDrawables`. Así, un recurso sin usar o un problema de overdraw rompe el build y no vuelve a entrar. |

## Reporte de Lint

### Antes (configuración por defecto)

| Cantidad | ID | Categoría |
| ---: | :--- | :--- |
| 27 | `GradleDependency` | Correctness |
| 8 | `UnusedResources` | Performance |
| 3 | `AndroidGradlePluginVersion` | Correctness |
| 2 | `MonochromeLauncherIcon` | Usability: Icons |
| 1 | `RedundantLabel` | Correctness |
| **41** | | |

Con la configuración estricta aparecen además 28 `NewerVersionAvailable` y 2 `DuplicateStrings`, y los 8 `UnusedResources` pasan a ser **errores**: en total, 8 errores y 63 warnings.

### Después

| Cantidad | ID | Categoría | Decisión |
| ---: | :--- | :--- | :--- |
| 0 | `UnusedResources`, `DuplicateStrings`, `RedundantLabel` | Performance / Correctness | Corregidos |
| 52 | `GradleDependency`, `NewerVersionAvailable` | Correctness | No se actualizan a mitad de sprint: subir Kotlin, Compose o Hilt cambia el build de todo el equipo. Se planea para el inicio del sprint 3, con las pruebas como red de seguridad. |
| 3 | `AndroidGradlePluginVersion` | Correctness | Igual que el anterior. |
| 2 | `MonochromeLauncherIcon` | Usability | No afecta el rendimiento. Pendiente de diseño. |

_Adjuntar capturas del reporte HTML de Lint antes y después._

## Cómo reproducirlo

```bash
./gradlew lintDebug         # reporte en app/build/reports/lint-results-debug.html
./gradlew assembleRelease   # APK con R8 en app/build/outputs/apk/release/
~/Android/Sdk/cmdline-tools/latest/bin/apkanalyzer apk file-size app/build/outputs/apk/release/app-release-unsigned.apk
~/Android/Sdk/cmdline-tools/latest/bin/apkanalyzer dex references app/build/outputs/apk/release/app-release-unsigned.apk
```

## Pendiente de verificar

- [ ] Ejecutar el APK release (con R8) en un emulador y revisar que HU01, HU02 y HU03 cargan datos del API. R8 puede quitar clases que se usan por reflexión; Retrofit, kotlinx.serialization y Hilt traen sus propias reglas, pero hay que confirmarlo en ejecución.
- [ ] Ejecutar la app en un emulador con **API 21** y pasar las pruebas E2E.
