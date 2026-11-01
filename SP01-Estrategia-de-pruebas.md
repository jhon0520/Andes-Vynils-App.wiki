# SP01 · Estrategia de pruebas

## 1. Objetivo y alcance

Verificar que las historias del sprint 1 cumplen sus criterios de aceptación, consumen la API real de BackVynils, manejan bien los errores del servicio y no fallan en los dispositivos soportados.

| HU | Historia | Responsable |
|---|---|---|
| HU01 | [Consultar catálogo de álbumes](HU01-‐-Consultar-catálogo-de-álbumes) | Jesús Quesada |
| HU02 | [Consultar la información detallada de un álbum](HU02-‐-Consultar-la-información-detallada-de-un-álbum) | Jhon Linares |
| HU03 | [Consultar el listado de artistas](HU03-‐-Consultar-el-listado-de-artistas) | Nicolás Zambrano |

**Fuera de alcance en este sprint:** las funciones que dependen de HU de sprints siguientes. Por ejemplo, el botón «Crear álbum» (HU07), «Agregar track» (HU08), el perfil coleccionista, la navegación al detalle de artista (HU04) y la pestaña Coleccionistas (HU05). Se probarán cuando se implementen esas historias.

**Regresión:** como es el primer sprint, la regresión cubre la arquitectura base: arranque de la app, barra de navegación inferior y estados de carga, error y vacío.

## 2. Niveles y tipos de prueba

| Nivel | Qué se prueba | Herramienta | Ubicación |
|---|---|---|---|
| Unitarias | Modelos, mappers, `safeApiCall`, casos de uso, repositorios con API falsa y ViewModels con `MainDispatcherRule` y repositorios falsos | JUnit 4, kotlinx-coroutines-test | `app/src/test` |
| UI de componente | Cada `XxxContent` con un `UiState` fijo: carga, error con «Reintentar», «no encontrado», vacío, sin resultados, datos y eventos de clic | Compose UI Test (sobre Espresso) | `app/src/androidTest/.../ui` |
| E2E con backend real | Flujos completos sobre `MainActivity` contra BackVynils (`api.base.url`) y sus datos semilla: listar, buscar, filtrar, abrir el detalle y volver | Compose UI Test + `createAndroidComposeRule<MainActivity>()` + Hilt | `app/src/androidTest/.../e2e/HUxx…E2ETest` |
| E2E de errores | La misma app completa (ViewModel, caso de uso, repositorio, Retrofit, mapper) contra un backend falso que responde 500, 404, sin conexión o lista vacía | Compose UI Test + `FakeBackendRule` (MockWebServer) | `app/src/androidTest/.../e2e/HUxx…ErrorE2ETest` |
| E2E de caja negra | Los recorridos principales sobre el APK instalado, escritos en Gherkin | Kraken (Appium + Cucumber) | `e2e/kraken/features` |
| Exploratorias | Rotación, red caída, datos largos y dispositivo físico | Manual con ADB | Registro en esta página |

> La app está hecha solo con Jetpack Compose, así que las pruebas de UI usan **Compose UI Test**, que corre sobre la infraestructura de Espresso (`AndroidJUnitRunner`, Espresso 3.7.0). Las vistas Compose no se localizan con `onView(withId())`; se localizan por `testTag` y por texto.

**¿Por qué un backend falso para los errores?** Con el backend real no se puede provocar un 500, un 404 o una caída de red de forma repetible. Las pruebas `…ErrorE2ETest` reemplazan solo la URL (`@UninstallModules(ApiConfigModule::class)` + `@BindValue @ApiBaseUrl`) y apuntan la app real a `FakeBackendRule`. Todo lo demás es el código de producción.

**Pirámide:** muchas unitarias (rápidas, sin dispositivo), varias de componente por pantalla y pocas E2E por HU, enfocadas en el camino principal, la navegación y los errores.

```mermaid
flowchart TB
    E2E["E2E · Compose sobre MainActivity + Kraken<br/>20 Compose + 4 Kraken"]
    UIT["UI de componente · XxxContent<br/>25 pruebas"]
    UNIT["Unitarias · JUnit<br/>55 pruebas"]
    E2E --- UIT --- UNIT
```

## 3. Entorno

| Elemento | Valor |
|---|---|
| Backend por defecto | BackVynils en Render, `https://backvynils-q6yc.onrender.com/` (`api.base.url` en `gradle.properties`). Si estuvo inactivo, la primera petición puede tardar hasta un minuto. |
| Backend local (opcional) | [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) en Docker; en `local.properties`, `api.base.url=http://10.0.2.2:3000/` para el emulador, o la IP del equipo para un dispositivo físico |
| Backend falso | `FakeBackendRule` levanta MockWebServer en `localhost` dentro del dispositivo; no requiere configuración |
| Datos de prueba | Datos semilla de BackVynils: «Buscando América» (Salsa, Rubén Blades, Elektra, 01/08/1984, primer track «Decisiones» 5:05, reseña de Manolo Bellon) y músicos y bandas como Queen. Para errores, `FakeBackendData`. |
| Emuladores | Android 7.0 (API 24, versión mínima actual), Android 10 (API 29) y Android 15 (API 35) |
| Dispositivo físico | Al menos uno por integrante, con el APK de `distributions/` |
| Preparación | Animaciones desactivadas: `adb shell settings put global window_animation_scale 0`, igual para `transition_animation_scale` y `animator_duration_scale` |

> **Riesgo abierto:** el curso exige soporte desde Android L (API 21) y hoy `minSdk = 24`. Hasta que se baje `minSdk` no se puede probar en API 21–23.

## 4. Herramientas y comandos

```bash
./gradlew test                        # unitarias
./gradlew connectedDebugAndroidTest   # UI de componente y E2E (emulador encendido)
./gradlew lint                        # análisis estático
```

Una sola clase de E2E:

```bash
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.dev.wine.music.app.e2e.HU02AlbumDetailE2ETest
```

Kraken, desde `e2e/kraken` y con el APK instalado:

```bash
npx kraken-node run
```

Reportes: `app/build/reports/tests/testDebugUnitTest/index.html`, `app/build/reports/androidTests/connected/index.html` y `e2e/kraken/reports/`.

La guía paso a paso está en [`docs/E2E-guia-rapida.md`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/docs/E2E-guia-rapida.md) y [`docs/E2E-testing-guide.md`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/docs/E2E-testing-guide.md).

## 5. Criterios de entrada y salida

**Entrada:** la HU está mergeada en `develop`, el build compila y el backend responde en `/albums`.

**Salida (para hacer el release del sprint):**
- 100 % de las pruebas automatizadas en verde (unitarias, UI y E2E).
- Cada HU del sprint con al menos una prueba E2E Compose y un escenario Kraken.
- 0 defectos críticos o altos abiertos; los demás quedan como issues con etiqueta `bug`.
- El APK de `distributions/` se instala y abre en los emuladores del entorno.

## 6. Cronograma

| Semana | Actividad |
|---|---|
| S3 | Definir la estrategia; pruebas unitarias y de componente al desarrollar cada HU (en el mismo PR) |
| S4 (lunes a jueves) | E2E Compose (backend real y errores) y Kraken de HU01, HU02 y HU03 |
| S4 (viernes y sábado) | Ejecución completa en los 3 emuladores y en un dispositivo físico; registro de defectos |
| S4 (domingo) | Reporte de resultados en esta página y release en `main` |

Cada responsable automatiza las pruebas de su HU. La ejecución completa y el reporte se reparten en la reunión del lunes.

## 7. Casos E2E por HU

En la columna «Backend», **real** es BackVynils y **falso** es `FakeBackendRule`.

### HU01 · Catálogo de álbumes

| ID | Escenario | Dado / Cuando / Entonces | Backend |
|---|---|---|---|
| E2E-HU01-01 | Ver catálogo | **Dado** que el backend tiene álbumes, **cuando** abro la app, **entonces** veo el catálogo con nombre e intérprete de cada álbum | Real |
| E2E-HU01-02 | Buscar por intérprete | **Dado** el catálogo cargado, **cuando** escribo «rubén», **entonces** solo veo los álbumes de Rubén Blades | Real |
| E2E-HU01-03 | Búsqueda y género combinados | **Dado** una búsqueda activa, **cuando** elijo un género, **entonces** solo veo los álbumes que cumplen ambos | Real |
| E2E-HU01-04 | Sin resultados | **Dado** una búsqueda sin coincidencias, **entonces** veo «sin resultados» y al limpiar vuelve el catálogo completo | Real |
| E2E-HU01-05 | Abrir detalle y volver | **Dado** el catálogo, **cuando** toco un álbum, **entonces** se abre su detalle y con «Volver» regreso al catálogo | Real |
| E2E-HU01-06 | Error del servidor y reintento | **Dado** que `/albums` responde 500, **cuando** abro el catálogo, **entonces** veo el error, y al tocar «Reintentar» con el servicio recuperado veo el catálogo | Falso |
| E2E-HU01-07 | Sin conexión | **Dado** que no hay conexión, **cuando** abro el catálogo, **entonces** veo «No hay conexión…» | Falso |
| E2E-HU01-08 | Catálogo vacío | **Dado** que `/albums` responde una lista vacía, **entonces** veo el estado vacío | Falso |

### HU02 · Detalle de un álbum

| ID | Escenario | Dado / Cuando / Entonces | Backend |
|---|---|---|---|
| E2E-HU02-01 | Ver detalle | **Dado** el catálogo, **cuando** abro «Buscando América», **entonces** veo el sello Elektra y la fecha 01/08/1984 | Real |
| E2E-HU02-02 | Tracklist | **Dado** un álbum con tracks, **cuando** abro su detalle, **entonces** veo cada track con su lado (A1…) y su duración («Decisiones» 5:05) | Real |
| E2E-HU02-03 | Reseñas con autor | **Dado** un álbum con comentarios, **cuando** abro su detalle, **entonces** veo cada reseña con el coleccionista que la escribió | Real |
| E2E-HU02-04 | Volver al catálogo | **Dado** el detalle abierto, **cuando** toco «Volver», **entonces** regreso al catálogo | Real |
| E2E-HU02-05 | Error del servidor y reintento | **Dado** que `/albums/{id}` responde 500, **cuando** abro un detalle, **entonces** veo el error, y «Reintentar» carga el detalle | Falso |
| E2E-HU02-06 | Álbum no encontrado | **Dado** que `/albums/{id}` responde 404, **cuando** abro un detalle, **entonces** veo «no encontrado» sin «Reintentar» | Falso |
| E2E-HU02-07 | Falla `/collectors` | **Dado** que `/collectors` falla, **cuando** abro un detalle, **entonces** el álbum se muestra igual y las reseñas quedan como «Anónimo» | Falso |

### HU03 · Listado de artistas

| ID | Escenario | Dado / Cuando / Entonces | Backend |
|---|---|---|---|
| E2E-HU03-01 | Ver artistas | **Dado** músicos y bandas en el backend, **cuando** abro la pestaña Artistas, **entonces** veo ambos tipos en una sola lista | Real |
| E2E-HU03-02 | Filtrar por bandas | **Dado** la lista cargada, **cuando** elijo «Bandas», **entonces** solo veo bandas | Real |
| E2E-HU03-03 | Filtrar por músicos y volver a Todos | **Dado** la lista cargada, **cuando** elijo «Músicos», **entonces** solo veo músicos, y con «Todos» vuelven todos | Real |
| E2E-HU03-04 | Sin conexión y reintento | **Dado** que no hay conexión, **cuando** abro Artistas, **entonces** veo «No hay conexión…», y «Reintentar» carga la lista | Falso |
| E2E-HU03-05 | Sin artistas | **Dado** que ambos servicios responden listas vacías, **entonces** veo el estado vacío | Falso |

> «Cada músico muestra su banda o "Sin banda"» se cubre con la prueba de componente `musiciansShowTheirBandOrNoBand` y con las unitarias de `GetArtistsUseCase`, porque depende de cómo estén armados los datos semilla.

## 8. Inventario de pruebas

### Unitarias (`app/src/test`) · 55 pruebas

| ID | HU | Qué verifica | Pruebas | Archivo | Resultado |
|---|---|---|---|---|---|
| U-01 | HU01, HU02 | Mapper de álbum: campos, tracks, tipo de intérprete, reseñas con calificación entre 0 y 5 | 3 | `data/mapper/AlbumMapperTest` | |
| U-02 | HU01, HU02 | Género del backend, nombres de intérpretes, fecha dd/mm/aaaa y tracks por lado A/B | 6 | `domain/model/AlbumTest` | |
| U-03 | Todas | `safeApiCall`: 404 → NotFound, 400 → Validation, 500 → Server, sin conexión → Network, éxito | 5 | `data/remote/SafeApiCallTest` | |
| U-04 | HU01, HU02 | Repositorio de álbumes: mapeo y errores por tipo | 4 | `data/repository/AlbumRepositoryImplTest` | |
| U-05 | HU01 | Álbumes ordenados por nombre sin importar mayúsculas | 1 | `domain/usecase/GetAlbumsUseCaseTest` | |
| U-06 | HU01 | ViewModel: éxito, error, reintento, búsqueda sin tildes, filtro, combinación, sin resultados, limpiar, sin llamadas extra | 10 | `ui/album/list/AlbumListViewModelTest` | |
| U-07 | HU02 | Caso de uso: autor de cada reseña, reseña sin autor, falla de coleccionistas, falla del álbum | 4 | `domain/usecase/GetAlbumDetailUseCaseTest` | |
| U-08 | HU02 | ViewModel: carga por id de navegación, autores, error de red, NOT_FOUND, reintento | 5 | `ui/album/detail/AlbumDetailViewModelTest` | |
| U-09 | HU02 | Mapper y repositorio de coleccionistas | 1 + 2 | `data/mapper/CollectorMapperTest`, `data/repository/CollectorRepositoryImplTest` | |
| U-10 | HU03 | Repositorio une músicos y bandas con su tipo e integrantes | 2 | `data/repository/ArtistRepositoryImplTest` | |
| U-11 | HU03 | Caso de uso: orden por nombre y banda de cada músico | 3 | `domain/usecase/GetArtistsUseCaseTest` | |
| U-12 | HU03 | ViewModel: éxito, banda o ninguna, error de red, reintento, filtros, sin resultados, sin llamadas extra | 9 | `ui/artist/ArtistListViewModelTest` | |

### UI de componente (`app/src/androidTest/.../ui`) · 25 pruebas

| ID | HU | Qué verifica | Pruebas | Archivo | Resultado |
|---|---|---|---|---|---|
| C-01 | HU01 | Tarjeta, funda sin portada, búsqueda, pestañas de género, sin resultados, vacío, carga, error | 8 | `ui/album/AlbumListContentTest` | |
| C-02 | HU02 | Sello, fecha, género y número de tracks; tracklist por lado; sin tracks; reseñas con autor, anónimas y vacías; «Leer más»; «no encontrado»; error; carga | 10 | `ui/album/AlbumDetailContentTest` | |
| C-03 | HU03 | Banda o «Sin banda», forma del avatar, pestañas de tipo, sin resultados, vacío, error, carga | 7 | `ui/artist/ArtistListContentTest` | |

### E2E Compose (`app/src/androidTest/.../e2e`) · 20 pruebas

| ID | HU | Casos | Pruebas | Archivo | Resultado |
|---|---|---|---|---|---|
| E-01 | HU01 | E2E-HU01-01 a 05 (backend real) | 5 | `e2e/HU01AlbumCatalogE2ETest` | |
| E-02 | HU01 | E2E-HU01-06 a 08 (backend falso) | 3 | `e2e/HU01AlbumCatalogErrorE2ETest` | |
| E-03 | HU02 | E2E-HU02-01 a 04 (backend real) | 4 | `e2e/HU02AlbumDetailE2ETest` | |
| E-04 | HU02 | E2E-HU02-05 a 07 (backend falso) | 3 | `e2e/HU02AlbumDetailErrorE2ETest` | |
| E-05 | HU03 | E2E-HU03-01 a 03 (backend real) | 3 | `e2e/HU03ArtistListE2ETest` | |
| E-06 | HU03 | E2E-HU03-04 y 05 (backend falso) | 2 | `e2e/HU03ArtistListErrorE2ETest` | |

### E2E Kraken (`e2e/kraken/features`) · 4 escenarios

| ID | HU | Escenario | Archivo | Resultado |
|---|---|---|---|---|
| K-HU01-01 | HU01 | Buscar por intérprete, filtrar por género y limpiar | `HU01-catalogo-albumes.feature` | |
| K-HU01-02 | HU01 | Abrir un álbum del catálogo y volver | `HU01-abrir-detalle-desde-catalogo.feature` | |
| K-HU02-01 | HU02 | Abrir el detalle de un álbum y ver su información | `HU02-detalle-album.feature` | |
| K-HU03-01 | HU03 | Ver los artistas y filtrarlos por tipo | `HU03-listado-artistas.feature` | |

Las rutas de Kotlin son relativas a `com/dev/wine/music/app` dentro de `app/src/test` (unitarias) o `app/src/androidTest` (UI y E2E). La infraestructura compartida está en `e2e/FakeBackendRule`, `e2e/FakeBackendData`, `e2e/E2EMatchers`, `fakes/` y `util/MainDispatcherRule`.

## 9. Resultados de ejecución

**Configuración de la ejecución**

| Elemento | Valor |
|---|---|
| Rama | `feature/hu02-detalle-album` (mismo código que `develop`), con las correcciones de los defectos D-01 y D-02 |
| APK | `distributions/app-debug.apk`, compilado el 01/11/2026 |
| Backend | BackVynils local en Docker, `http://192.168.1.6:3000/` (`api.base.url` en `local.properties`), con los 4 álbumes semilla |
| Backend falso | `FakeBackendRule` (MockWebServer) en `localhost` del dispositivo, para las E2E de error |
| Preparación | Animaciones del dispositivo desactivadas |

**Resultados**

| Fecha | Dispositivo | API | Suite | Total | Pasaron | Fallaron | Reporte |
|---|---|---|---|---|---|---|---|
| 01/11/2026 | JVM local (macOS) | — | Unitarias | 56 | 56 | 0 | `app/build/reports/tests/testDebugUnitTest/index.html` |
| 01/11/2026 | Motorola moto e20 (físico) | 30 (Android 11) | UI de componente + E2E Compose | 46 | 46 | 0 | `app/build/reports/androidTests/connected/debug/index.html` |
| 01/11/2026 | Motorola moto e20 (físico) | 30 (Android 11) | Kraken | 4 | 4 | 0 | `e2e/kraken/reports/<id>/index.html` (un reporte por escenario) |

Los totales incluyen las pruebas de plantilla `ExampleUnitTest` y `ExampleInstrumentedTest` (55 + 1 y 45 + 1).

**Detalle de UI de componente y E2E Compose (moto e20)**

| Clase | Tipo | Pruebas | Resultado |
|---|---|---|---|
| `AlbumListContentTest` | UI de componente · HU01 | 8 | 8 / 8 |
| `AlbumDetailContentTest` | UI de componente · HU02 | 10 | 10 / 10 |
| `ArtistListContentTest` | UI de componente · HU03 | 7 | 7 / 7 |
| `HU01AlbumCatalogE2ETest` | E2E · backend real | 5 | 5 / 5 |
| `HU01AlbumCatalogErrorE2ETest` | E2E · backend falso | 3 | 3 / 3 |
| `HU02AlbumDetailE2ETest` | E2E · backend real | 4 | 4 / 4 |
| `HU02AlbumDetailErrorE2ETest` | E2E · backend falso | 3 | 3 / 3 |
| `HU03ArtistListE2ETest` | E2E · backend real | 3 | 3 / 3 |
| `HU03ArtistListErrorE2ETest` | E2E · backend falso | 2 | 2 / 2 |
| `ExampleInstrumentedTest` | Plantilla | 1 | 1 / 1 |

**Detalle de Kraken (moto e20, APK de `distributions/`)**

| ID | Escenario | Pasos | Duración | Resultado |
|---|---|---|---|---|
| K-HU01-01 | Buscar por intérprete, filtrar por género y limpiar | 21 | 37 s | Pasó |
| K-HU01-02 | Abrir un álbum del catálogo y volver | 8 | 31 s | Pasó |
| K-HU02-01 | Abrir el detalle de un álbum y ver su información | 10 | 29 s | Pasó |
| K-HU03-01 | Ver los artistas y filtrarlos por tipo | 17 | 31 s | Pasó |

Antes de la primera ejecución, Google Play Protect bloqueó la instalación de las apps auxiliares de Appium (`io.appium.settings` y el servidor UiAutomator2) por venir de fuera de la Play Store. Hay que aceptarlas con «Instalar de todas formas» o desactivar Play Protect mientras corren las pruebas.

**Historial de ejecuciones del 01/11/2026 (moto e20)**

| # | Resultado | Qué pasó |
|---|---|---|
| 1 | 33 / 46 | 6 E2E con backend real no se conectaron a `192.168.1.6:3000` y 7 E2E de error fallaron por el defecto D-01 |
| 2 | 44 / 46 | Corregido D-01. Fallaron las 2 pruebas de «sin conexión» por el defecto D-02 |
| 3 | 46 / 46 | Corregido D-02. Suite completa en verde |

**Defectos encontrados**

| ID | Severidad | Casos afectados | Descripción | Corrección |
|---|---|---|---|---|
| D-01 | Alta | E2E-HU01-06 a 08, E2E-HU02-05 a 07, E2E-HU03-04 y 05 | El `network_security_config.xml` generado solo permitía HTTP al dominio de `api.base.url`. Android bloqueaba el backend falso en `localhost` (`CLEARTEXT communication to localhost not permitted`). | `app/build.gradle.kts`: el build debug también permite `localhost`; release no cambia. |
| D-02 | Media | E2E-HU01-07, E2E-HU03-04 | En MockWebServer 4.12, `SocketPolicy.DISCONNECT_AT_START` se ignora cuando responde un `Dispatcher` propio: el servidor enviaba un 200 vacío y la app mostraba «Algo salió mal» en vez de «No hay conexión». | `FakeBackendRule.respondNetworkError` usa `DISCONNECT_AFTER_REQUEST`. |


