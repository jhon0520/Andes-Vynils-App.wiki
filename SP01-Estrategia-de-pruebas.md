# SP01 · Estrategia de pruebas

## 1. Objetivo y alcance

Verificar que las historias del sprint 1 cumplen sus criterios de aceptación, consumen la API real de BackVynils y no fallan en los dispositivos soportados.

| HU | Historia | Responsable |
|---|---|---|
| HU01 | [Consultar catálogo de álbumes](HU01-‐-Consultar-catálogo-de-álbumes) | Jesús Quesada |
| HU02 | [Consultar la información detallada de un álbum](HU02-‐-Consultar-la-información-detallada-de-un-álbum) | Jhon Linares |
| HU03 | [Consultar el listado de artistas](HU03-‐-Consultar-el-listado-de-artistas) | Nicolás Zambrano |

**Fuera de alcance en este sprint:** las funciones que dependen de HU de sprints siguientes. Por ejemplo, el botón «Crear álbum» (HU07), «Agregar track» (HU08), el perfil coleccionista y la navegación al detalle de artista (HU04). Se probarán cuando se implementen esas historias.

**Regresión:** como es el primer sprint, la regresión cubre la arquitectura base: arranque de la app, barra de navegación inferior y estados de carga y error.

## 2. Niveles y tipos de prueba

| Nivel | Qué se prueba | Herramienta | Ubicación |
|---|---|---|---|
| Unitarias | Modelos, mappers, casos de uso, repositorios con API falsa y ViewModels con `MainDispatcherRule` y repositorios falsos | JUnit 4, kotlinx-coroutines-test | `app/src/test` |
| UI de componente | Cada `XxxContent` con un `UiState` fijo: carga, error con «Reintentar», vacío, sin resultados, datos y eventos de clic | Compose UI Test (sobre Espresso) | `app/src/androidTest/.../ui` |
| E2E instrumentadas | Flujos completos sobre `MainActivity` con el backend real: listar, buscar, filtrar, abrir el detalle y volver | Compose UI Test + `createAndroidComposeRule<MainActivity>()` | `app/src/androidTest/.../e2e` |
| E2E de caja negra | Los mismos recorridos sobre el APK instalado, escritos en Gherkin | Kraken (Appium + Cucumber) | `e2e/kraken/features` |
| Exploratorias | Rotación, red caída, datos largos y dispositivo físico | Manual con ADB | Registro en esta página |

> La app está hecha solo con Jetpack Compose, así que las pruebas de UI usan **Compose UI Test**, que corre sobre la infraestructura de Espresso (`AndroidJUnitRunner`). Las vistas Compose no se localizan con `onView(withId())`; se localizan por `testTag` y por texto.

**Pirámide:** muchas unitarias (rápidas, sin dispositivo), varias de componente por pantalla y pocas E2E por HU, enfocadas en el camino principal y en la navegación.

```mermaid
flowchart TB
    E2E["E2E · Compose sobre MainActivity + Kraken<br/>pocas por HU, backend real"]
    UIT["UI de componente · XxxContent<br/>cada estado de la pantalla"]
    UNIT["Unitarias · JUnit<br/>ViewModel, casos de uso, repositorios, mappers"]
    E2E --- UIT --- UNIT
```

## 3. Entorno

| Elemento | Valor |
|---|---|
| Backend | [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) local, `http://10.0.2.2:3000/` desde el emulador; con `adb reverse tcp:3000 tcp:3000` en dispositivo físico |
| Datos de prueba | Datos semilla de BackVynils: álbumes como «Buscando América» (Salsa, Rubén Blades) y músicos y bandas como Queen |
| Emuladores | Android 7.0 (API 24, versión mínima actual), Android 10 (API 29) y Android 15 (API 35) |
| Dispositivo físico | Al menos uno por integrante, con el APK de `distributions/` |
| Preparación | Animaciones desactivadas: `adb shell settings put global window_animation_scale 0`, igual para `transition_animation_scale` y `animator_duration_scale` |

> **Riesgo abierto:** el curso exige soporte desde Android L (API 21) y hoy `minSdk = 24`. Hasta que se baje `minSdk` no se puede probar en API 21–23.

## 4. Herramientas y comandos

```bash
./gradlew test                        # unitarias
./gradlew connectedDebugAndroidTest   # UI y E2E (emulador encendido + backend)
./gradlew lint                        # análisis estático
```

Kraken, desde `e2e/kraken` y con el APK instalado:

```bash
npx kraken-node run
```

Reportes: `app/build/reports/tests/testDebugUnitTest/index.html` y `app/build/reports/androidTests/connected/index.html`.

## 5. Criterios de entrada y salida

**Entrada:** la HU está mergeada en `develop`, el build compila y el backend responde en `/albums`.

**Salida (para hacer el release del sprint):**
- 100 % de las pruebas automatizadas en verde (unitarias, UI y E2E).
- Cada HU del sprint con al menos una prueba E2E automatizada.
- 0 defectos críticos o altos abiertos; los demás quedan como issues con etiqueta `bug`.
- El APK de `distributions/` se instala y abre en los emuladores del entorno.

## 6. Cronograma

| Semana | Actividad |
|---|---|
| S3 | Definir la estrategia; pruebas unitarias y de componente al desarrollar cada HU (en el mismo PR) |
| S4 (lunes a jueves) | E2E Compose y Kraken de HU01, HU02 y HU03 |
| S4 (viernes y sábado) | Ejecución completa en los 3 emuladores y en un dispositivo físico; registro de defectos |
| S4 (domingo) | Reporte de resultados en esta página y release en `main` |

Cada responsable automatiza las pruebas de su HU. La ejecución completa y el reporte se reparten en la reunión del lunes.

## 7. Casos E2E por HU

### HU01 · Catálogo de álbumes

| ID | Escenario | Dado / Cuando / Entonces |
|---|---|---|
| E2E-HU01-01 | Ver catálogo | **Dado** que el backend tiene álbumes, **cuando** abro la app, **entonces** veo el catálogo con nombre, intérprete, año y género de cada álbum |
| E2E-HU01-02 | Buscar por intérprete | **Dado** el catálogo cargado, **cuando** escribo «rubén», **entonces** solo veo los álbumes de Rubén Blades |
| E2E-HU01-03 | Búsqueda y género sin resultados | **Dado** una búsqueda activa, **cuando** elijo un género sin coincidencias, **entonces** veo «sin resultados» y al limpiar vuelve el catálogo completo |
| E2E-HU01-04 | Abrir detalle y volver | **Dado** el catálogo, **cuando** toco un álbum, **entonces** se abre su detalle y con «Volver» regreso al catálogo |
| E2E-HU01-05 | Error de red | **Dado** que el backend no responde, **cuando** abro el catálogo, **entonces** veo un mensaje de error con «Reintentar» |

### HU02 · Detalle de un álbum

| ID | Escenario | Dado / Cuando / Entonces |
|---|---|---|
| E2E-HU02-01 | Ver detalle | **Dado** el catálogo, **cuando** abro «Buscando América», **entonces** veo portada, sello, fecha de lanzamiento, género, intérpretes y descripción |
| E2E-HU02-02 | Tracklist | **Dado** un álbum con tracks, **cuando** abro su detalle, **entonces** veo cada track con su duración |
| E2E-HU02-03 | Reseñas | **Dado** un álbum con comentarios, **cuando** abro su detalle, **entonces** veo cada reseña con su calificación |
| E2E-HU02-04 | Volver al catálogo | **Dado** el detalle abierto, **cuando** toco «Volver», **entonces** regreso al catálogo |
| E2E-HU02-05 | Error de red | **Dado** que el backend falla, **cuando** abro un detalle, **entonces** veo el error con «Reintentar» |

### HU03 · Listado de artistas

| ID | Escenario | Dado / Cuando / Entonces |
|---|---|---|
| E2E-HU03-01 | Ver artistas | **Dado** músicos y bandas en el backend, **cuando** abro la pestaña Artistas, **entonces** veo ambos tipos en una sola lista |
| E2E-HU03-02 | Filtrar por tipo | **Dado** la lista cargada, **cuando** elijo «Bandas», **entonces** solo veo bandas; con «Músicos», solo músicos |
| E2E-HU03-03 | Banda del músico | **Dado** la lista, **entonces** cada músico muestra su banda o «Sin banda» |
| E2E-HU03-04 | Error de red | **Dado** que uno de los dos servicios falla, **cuando** abro Artistas, **entonces** veo el error con «Reintentar» |

## 8. Inventario de pruebas

| ID | HU | Escenario | Nivel | Automatizada | Archivo | Resultado |
|---|---|---|---|---|---|---|
| U-01 | HU01 | Mapper de álbum: campos, tracks y tipo de intérprete | Unitaria | Sí | `data/mapper/AlbumMapperTest` | |
| U-02 | HU01 | Género del backend a `AlbumGenre` y nombres de intérpretes | Unitaria | Sí | `domain/model/AlbumTest` | |
| U-03 | HU01 | Álbumes ordenados por nombre | Unitaria | Sí | `domain/usecase/GetAlbumsUseCaseTest` | |
| U-04 | HU01 | ViewModel: éxito, error, reintento, búsqueda, filtro, combinación, limpiar, sin llamadas extra | Unitaria | Sí (10) | `ui/album/list/AlbumListViewModelTest` | |
| C-01 | HU01 | Tarjeta, funda sin portada, búsqueda, pestañas, sin resultados, vacío, carga, error | UI de componente | Sí (8) | `ui/album/AlbumListContentTest` | |
| E2E-HU01-01…04 | HU01 | Ver, buscar, sin resultados, abrir detalle y volver | E2E | Sí | `e2e/HU01AlbumCatalogE2ETest` | |
| K-HU01-01 | HU01 | Buscar, filtrar y limpiar | E2E Kraken | Sí | `e2e/kraken/features/HU01-catalogo-albumes.feature` | |
| K-HU01-02 | HU01 | Abrir detalle y volver | E2E Kraken | Sí | `e2e/kraken/features/HU01-abrir-detalle-desde-catalogo.feature` | |
| E2E-HU01-05 | HU01 | Error de red | Exploratoria (ADB) | No | — | |
| U-05 | HU02 | ViewModel carga el álbum del id de navegación | Unitaria | Sí | `ui/album/detail/AlbumDetailViewModelTest` | |
| C-02 | HU02 | Estados del detalle | UI de componente | Por hacer | `ui/album/AlbumDetailContentTest` | |
| E2E-HU02-01…05 | HU02 | Detalle, tracks, reseñas, volver, error | E2E | Por hacer | `e2e/HU02AlbumDetailE2ETest` | |
| K-HU02-01 | HU02 | Abrir detalle y ver tracks | E2E Kraken | Por hacer | `e2e/kraken/features/HU02-detalle-album.feature` | |
| U-06 | HU03 | Repositorio une músicos y bandas con su tipo | Unitaria | Sí | `data/repository/ArtistRepositoryImplTest` | |
| U-07 | HU03 | Artistas ordenados por nombre | Unitaria | Sí | `domain/usecase/GetArtistsUseCaseTest` | |
| U-08 | HU03 | ViewModel: éxito y error | Unitaria | Sí | `ui/artist/ArtistListViewModelTest` | |
| C-03 | HU03 | Estados y filtro de la lista de artistas | UI de componente | Por hacer | `ui/artist/ArtistListContentTest` | |
| E2E-HU03-01…04 | HU03 | Ver, filtrar, banda del músico, error | E2E | Por hacer | `e2e/HU03ArtistListE2ETest` | |
| K-HU03-01 | HU03 | Filtrar por tipo | E2E Kraken | Por hacer | `e2e/kraken/features/HU03-listado-artistas.feature` | |

Las rutas de Kotlin son relativas a `com/dev/wine/music/app` dentro de `app/src/test` (unitarias) o `app/src/androidTest` (UI y E2E).

## 9. Resultados de ejecución

| Fecha | Dispositivo | API | Suite | Total | Pasaron | Fallaron | Reporte |
|---|---|---|---|---|---|---|---|
| | | | Unitarias | | | | |
| | | | UI + E2E Compose | | | | |
| | | | Kraken | | | | |

## 10. Gestión de defectos

Cada fallo se registra como **issue** en el repositorio con:
- Etiqueta `bug` y el milestone del sprint.
- HU afectada y el ID del caso de este inventario.
- Pasos para reproducir, resultado esperado y resultado obtenido.
- Dispositivo y versión de Android.
- Severidad (crítica, alta, media, baja) y captura o log.

El issue se enlaza en la columna «Resultado» del inventario y se cierra con el PR que lo corrige.

| Issue | HU | Caso | Severidad | Estado |
|---|---|---|---|---|
| | | | | |
