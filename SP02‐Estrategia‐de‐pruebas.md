# SP02 · Estrategia de pruebas

**Wine Music (Vinilos)** · Equipo 10 · Sprint 2 (semanas 5 y 6)

Usa la misma plantilla del sprint 1 (curso de *Pruebas automatizadas*): aplicación bajo pruebas, contexto, **objetivos por funcionalidad**, presupuesto, **TNT (técnicas, niveles y tipos)** y **distribución de esfuerzo**. Este sprint suma dos cosas: las pruebas de las HU nuevas sin romper las existentes (**regresión**) y el **análisis de desempeño** de las 5 HU en 3 dispositivos físicos.

## Contenido

1. [Aplicación bajo pruebas](#1-aplicación-bajo-pruebas)
2. [Contexto de la estrategia](#2-contexto-de-la-estrategia)
3. [Objetivos de la estrategia](#3-objetivos-de-la-estrategia)
4. [Duración de la iteración y cronograma](#4-duración-de-la-iteración-y-cronograma)
5. [Presupuesto de pruebas](#5-presupuesto-de-pruebas)
6. [TNT: técnicas, niveles y tipos de prueba](#6-tnt-técnicas-niveles-y-tipos-de-prueba)
7. [Distribución de esfuerzo](#7-distribución-de-esfuerzo)
8. [Entorno](#8-entorno)
9. [Herramientas y comandos](#9-herramientas-y-comandos)
10. [Criterios de entrada y salida](#10-criterios-de-entrada-y-salida)
11. [Casos E2E por HU](#11-casos-e2e-por-hu)
12. [Análisis de desempeño](#12-análisis-de-desempeño)
13. [Inventario de pruebas](#13-inventario-de-pruebas)
14. [Resultados de ejecución y defectos](#14-resultados-de-ejecución-y-defectos)

---

## 1. Aplicación bajo pruebas

### 1.1 Nombre y versión
Vinilos – *Wine Music* (`com.dev.wine.music.app`), release del sprint 2. `minSdk 21` (Android 5.0), `targetSdk 35`.

### 1.2 Funcionalidades en alcance

| ID | Funcionalidad | Pantalla | Endpoints | Tipo en este sprint | Responsable |
|---|---|---|---|---|---|
| HU01 | [Catálogo de álbumes](HU01-‐-Consultar-catálogo-de-álbumes) | `AlbumListScreen` | `GET /albums` | Regresión + desempeño | Jesús Quesada |
| HU02 | [Detalle de álbum](HU02-‐-Consultar-la-información-detallada-de-un-álbum) | `AlbumDetailScreen` | `GET /albums/{id}`, `GET /collectors` | Regresión + desempeño | Jhon Linares |
| HU03 | [Listado de artistas](HU03-‐-Consultar-el-listado-de-artistas) | `ArtistListScreen` | `GET /musicians`, `GET /bands` | Regresión + desempeño | Nicolás Zambrano |
| HU04 | [Detalle de artista](HU04-‐-Consultar-la-información-detallada-de-un-artista) | `ArtistDetailScreen` | `GET /musicians/{id}`, `GET /bands/{id}`, `GET /performerprizes` | **Nueva** + desempeño | Juan Martín Santos |
| HU05 | [Listado de coleccionistas](HU05-‐-Consultar-listado-de-coleccionistas) | `CollectorListScreen` | `GET /collectors` | **Nueva** + desempeño | Nicolás Zambrano |
| ONB | Selección de perfil (visitante o coleccionista) | `RoleSelectionScreen`, `CollectorPickerScreen` | `GET /collectors` | Nueva (habilitador transversal) | Jhon Linares |
| PERF | Desempeño: dispatchers (ANR), caché (memoria), micro-optimizaciones | Todas | — | Nueva (no funcional) | Equipo |

**Fuera de alcance:** HU06 en adelante (formularios y escritura de datos). La HU06 está en el milestone SP02 pero no es una de las 5 HU obligatorias; si se termina, se le agregan pruebas siguiendo los mismos criterios.

### 1.3 Arquitectura y lugar de cada prueba
Ver [SP02 · Diseño arquitectónico](SP02‐Arquitectura). Unitarias en `domain`, `data` y `util` con *fakes* y dispatcher inyectado. De ViewModel en `ui` con `MainDispatcherRule`. De componente Compose sin red. E2E sobre `MainActivity` (backend real o `FakeBackendRule`). Kraken sobre el APK instalado.

## 2. Contexto de la estrategia

### 2.1 Versiones y pruebas previas
Hay una versión anterior: el release del sprint 1, con HU01–HU03 y la suite en verde (56 unitarias, 46 instrumentadas y 4 Kraken; ver [resultados del sprint 1](SP01-Estrategia-de-pruebas#14-resultados-de-ejecución-y-defectos)). Los defectos D-01 y D-02 del sprint 1 están corregidos.

### 2.2 Retroalimentación que guía este sprint (avance W5)
El tutor señaló que faltaban las pruebas E2E de las HU de la iteración 2, la estrategia del sprint 2, la descripción del análisis de desempeño y el reporte de resultados con el perfilamiento. También pidió evidencia de buenas prácticas de ANR y memoria. Esta estrategia cubre cada uno de esos puntos.

### 2.3 Objetivo de negocio
Que TSDC reciba 5 HU estables **que no se ralenticen ni se cierren** en teléfonos de gama baja y media (fragmentación), con el consumo de CPU y memoria medido y documentado.

### 2.4 Regresión
Los cambios de desempeño tocan repositorios, casos de uso, mappers y el detalle de álbum, que son compartidos por todas las HU. Por eso, **toda la suite del sprint 1 se vuelve a ejecutar** (unitarias, componente, E2E y Kraken) y debe seguir en verde.

## 3. Objetivos de la estrategia

| ID | Funcionalidad | Objetivo de prueba | Casos |
|---|---|---|---|
| **OBJ-1** | HU01–HU03 · Regresión | Verificar que el catálogo, el detalle y los artistas se comportan igual que en el sprint 1 después de agregar dispatchers, caché y micro-optimizaciones. | Suite completa del sprint 1 |
| **OBJ-2** | ONB · Selección de perfil | Verificar que el visitante llega al catálogo, que el coleccionista busca, selecciona su perfil y continúa, y que los errores de `GET /collectors` muestran error, vacío o «Reintentar». | E2E-ONB-01 a 07, K-ONB-01 y 02 |
| **OBJ-3** | HU04 · Detalle de artista | Verificar las variantes banda y músico (integrantes o banda, discografía y premios), el estado «no encontrado» (404) y los errores con «Reintentar». | E2E-HU04-01 a 08, K-HU04-01 |
| **OBJ-4** | HU05 · Listado de coleccionistas | Verificar la lista con iniciales, nombre y correo; la búsqueda local sin nuevas llamadas; «sin resultados», el estado vacío y los errores. | E2E-HU05-01 a 05, K-HU05-01 |
| **OBJ-5** | PERF · ANR | Verificar que red, parseo, mapeo, orden y cruces de listas corren fuera del hilo principal, y que no hay ANR ni *jank* al usar las 5 HU. | Unitarias U-14 y U-15 + perfilamiento (System Trace) |
| **OBJ-6** | PERF · Memoria | Verificar que volver a una pantalla no repite la petición ni el mapeo (caché), que la caché está acotada (LRU) y se libera con `onTrimMemory`, y que el heap se mantiene estable al navegar. | Unitarias U-16 y U-17 + perfilamiento (Memory) |
| **OBJ-7** | PERF · Micro-optimizaciones | Verificar que Lint no reporta errores de desempeño y que los cambios de código (ciclos indexados, `SparseArrayCompat`, comparador sin copias) no cambian el resultado. | `./gradlew lint` + U-18 + regresión |
| **OBJ-8** | Compatibilidad | Verificar que el APK se instala y recorre las 5 HU sin fallos en Android 5.0 (API 21), en una versión media y en la más reciente. | Suite instrumentada + Kraken |

## 4. Duración de la iteración y cronograma

Sprint 2 = **2 semanas** (semanas 5 y 6: del 2 al 15 de noviembre de 2026). Entrega final: domingo 15/11 a las 23:59.

| Semana | Actividad |
|---|---|
| S5 | Estrategia; pruebas unitarias y de componente del onboarding (en el mismo PR); micro-optimizaciones de APK y Lint |
| S6 (lunes a jueves) | Dispatchers, caché y micro-optimizaciones de código con sus unitarias; HU04 y HU05 con sus unitarias, de componente, E2E y Kraken |
| S6 (viernes y sábado) | Regresión completa; perfilamiento en 3 dispositivos físicos; registro de defectos |
| S6 (domingo) | Resultados y perfilamiento en la wiki; release en `main` |

## 5. Presupuesto de pruebas

### 5.1 Recursos humanos

| Integrante | Rol en pruebas | Dedicación |
|---|---|---|
| Jesús Enrique Quesada Díaz | Regresión de HU01, pruebas de su HU del sprint, perfilamiento en su dispositivo | 5 h/semana |
| Jhon Edman Linares Rivera | Pruebas del onboarding y de su HU del sprint, infraestructura E2E (`FakeBackendRule`) | 5 h/semana |
| Nicolas Zambrano Madero | Pruebas de desempeño (dispatchers, caché), estrategia, perfilamiento en su dispositivo y reporte en la wiki | 5 h/semana |
| Juan Martin Santos Ayala | Lint y micro-optimizaciones de APK, compatibilidad API 21, perfilamiento en su dispositivo y APK del release | 5 h/semana |

Total: 4 personas × 5 h × 2 semanas = **40 horas-persona**.

### 5.2 Recursos computacionales

| Recurso | Uso |
|---|---|
| 4 portátiles con Android Studio y JDK 17 | Unitarias, instrumentadas, Lint y Profiler |
| Emuladores AVD API 21, 30 y 35 | Compatibilidad y E2E |
| **3 dispositivos físicos distintos** (ver [Perfilamiento](SP02‐Perfilamiento#1-dispositivos)) | Perfilamiento de desempeño; ejecución oficial de E2E y Kraken |
| BackVynils en Docker (local) | Backend real con datos semilla |
| Node 20, Kraken y Appium | Escenarios Gherkin |

### 5.3 Recursos económicos
**USD 0.** Las herramientas son gratuitas o de código abierto; el Profiler y Lint vienen con Android Studio. Firebase Test Lab (plan Spark) es opcional para ampliar la cobertura de dispositivos.

## 6. TNT: técnicas, niveles y tipos de prueba

| Nivel | Tipo | Técnica | Objetivo | Herramienta · ubicación |
|---|---|---|---|---|
| Unidad | Funcional | Unitarias con *fakes* y dispatcher inyectado (`Dispatchers.Unconfined`) | OBJ-1 a OBJ-4, OBJ-7 | JUnit 4 + kotlinx-coroutines-test · `app/src/test` |
| Unidad | No funcional (ANR) | `RecordingDispatcher` comprueba que repositorios y casos de uso **cambian de dispatcher** (IO / Default) | OBJ-5 | `AlbumRepositoryImplTest`, `GetAlbumsUseCaseTest` |
| Unidad | No funcional (memoria) | La caché responde sin llamar al API, no guarda errores, es LRU acotada y se limpia | OBJ-6 | `RepositoryCacheTest`, `*RepositoryImplTest` |
| Unidad | Funcional | ViewModel con `MainDispatcherRule` | OBJ-1 a OBJ-4 | `ui/**/…ViewModelTest` |
| Integración (componente) | Funcional | Cada `XxxContent` con un `UiState` fijo | OBJ-1 a OBJ-4 | Compose UI Test (sobre Espresso) · `app/src/androidTest/.../ui` |
| Sistema | Funcional (caja negra) | E2E sobre `MainActivity` contra BackVynils real (Dado / Cuando / Entonces) | OBJ-1 a OBJ-4 | Compose UI Test + Hilt · `e2e/…E2ETest` |
| Sistema | Robustez | E2E contra backend falso: 500, 404, sin conexión, lista vacía | OBJ-2 a OBJ-4 | `FakeBackendRule` · `e2e/…ErrorE2ETest` |
| Sistema (aceptación) | Funcional | Recorrido principal de cada HU en Gherkin sobre el APK | OBJ-1 a OBJ-4 | Kraken · `e2e/kraken/features` |
| Sistema | **No funcional (desempeño)** | **Perfilamiento** de cada HU: CPU, memoria, hilos, red y *frames* | OBJ-5, OBJ-6 | Android Studio Profiler en 3 dispositivos físicos ([sección 12](#12-análisis-de-desempeño)) |
| Unidad | Estática | Lint estricto (Performance, UnusedResources, Overdraw) | OBJ-7 | `./gradlew lint` |
| Sistema | Compatibilidad | Suite instrumentada y Kraken en API 21, 30 y 35 | OBJ-8 | AVD + dispositivos físicos |
| Sistema | Reconocimiento (opcional) | Eventos aleatorios para buscar *crashes* | OBJ-8 | `adb shell monkey -p com.dev.wine.music.app -v 500` |

**Pirámide:** sigue siendo ancha abajo. Este sprint suma unitarias de desempeño (rápidas, sin dispositivo) y deja el perfilamiento como prueba de sistema manual, guiada por escenarios fijos.

```mermaid
flowchart TB
    PERF["Profiling · 5 HU × 3 physical devices"]
    E2E["E2E · Compose on MainActivity + Kraken"]
    UIT["UI component · XxxContent"]
    UNIT["Unit · JUnit (incl. dispatcher and cache tests)"]
    PERF --- E2E --- UIT --- UNIT
```

## 7. Distribución de esfuerzo

| Actividad / técnica | Semana 5 | Semana 6 | Total | % |
|---|---:|---:|---:|---:|
| Estrategia y casos (Dado / Cuando / Entonces) | 3 | 1 | 4 | 10 % |
| Unitarias (incluye dispatchers y caché) | 6 | 4 | 10 | 25 % |
| UI de componente | 4 | 2 | 6 | 15 % |
| E2E Compose (real y backend falso) | 3 | 4 | 7 | 17,5 % |
| Kraken | 1 | 2 | 3 | 7,5 % |
| Perfilamiento (3 dispositivos) y análisis | 1 | 5 | 6 | 15 % |
| Regresión, compatibilidad, defectos y reporte | 2 | 2 | 4 | 10 % |
| **Total** | **20** | **20** | **40** | **100 %** |

Por funcionalidad: regresión HU01–HU03 20 % · HU04 20 % · HU05 15 % · onboarding 10 % · desempeño 35 %.

## 8. Entorno

| Elemento | Valor |
|---|---|
| Backend real | BackVynils en Docker con datos semilla (`docker-compose down -v` antes de la corrida oficial); `api.base.url` en `local.properties` |
| Backend falso | `FakeBackendRule` (MockWebServer en `localhost` del dispositivo) |
| Emuladores | API 21 (Android 5.0), API 30 (Android 11) y API 35 (Android 15) |
| Dispositivos físicos | 3 modelos distintos, listados en [Perfilamiento › Dispositivos](SP02‐Perfilamiento#1-dispositivos) |
| Preparación | Animaciones desactivadas (`window_animation_scale`, `transition_animation_scale` y `animator_duration_scale` en 0); para perfilar, compilación `debug` ejecutada con «Profile 'app' as profileable» |

## 9. Herramientas y comandos

```bash
./gradlew test                        # unitarias (incluye dispatchers y caché)
./gradlew lint                        # análisis estático; reporte en app/build/reports/lint-results-debug.html
./gradlew connectedDebugAndroidTest   # componente y E2E (emulador o dispositivo conectado)
(cd e2e/kraken && npx kraken-node run)   # Kraken, con el APK de distributions/ instalado
```

Perfilamiento: `e2e/profiling/build-apks.sh` y `e2e/profiling/run-profiling.sh <antes|despues>`. Kraken repite los recorridos y `adb` mide arranque, CPU, memoria, *frames*, peticiones y ANR (ver [Perfilamiento › Cómo se tomaron las medidas](SP02‐Perfilamiento#3-cómo-se-tomaron-las-medidas)). El Profiler de Android Studio (*System Trace*, asignaciones) queda como complemento.

## 10. Criterios de entrada y salida

**Entrada:** la HU o el cambio de desempeño está en `develop` por PR revisado, el build compila y el backend responde en `/albums`.

**Salida (para el release del sprint 2):**
- 100 % de las pruebas automatizadas en verde, incluida toda la regresión del sprint 1.
- Cada una de las 5 HU con al menos una prueba E2E Compose y un escenario Kraken.
- 0 ANR y 0 *crashes* durante el perfilamiento de las 5 HU en los 3 dispositivos.
- Lint sin errores con la configuración estricta.
- 0 defectos críticos o altos abiertos; los demás quedan como issues con la etiqueta `bug`.

## 11. Casos E2E por HU

En la columna «Backend», **real** es BackVynils y **falso** es `FakeBackendRule`.

### HU01, HU02 y HU03 · Regresión
Los 20 casos E2E Compose y los 4 escenarios Kraken del sprint 1 se ejecutan sin cambios. Están definidos en [SP01 · Casos E2E por HU](SP01-Estrategia-de-pruebas#12-casos-e2e-por-hu). Se suma un caso del detalle con perfil coleccionista:

| ID | Escenario | Dado / Cuando / Entonces | Backend |
|---|---|---|---|
| E2E-HU02-08 | Coleccionista ve «Agregar track» | **Dado** que entré como coleccionista, **cuando** abro el detalle de un álbum, **entonces** veo el botón «Agregar track» | Real |

### ONB · Selección de perfil

| ID | Escenario | Dado / Cuando / Entonces | Backend |
|---|---|---|---|
| E2E-ONB-01 | La app abre en la selección de perfil | **Dado** que abro la app, **entonces** veo «¿Cómo quieres ingresar?» sin barra inferior | Real |
| E2E-ONB-02 | Entrar como visitante | **Dado** la selección de perfil, **cuando** elijo «Visitante», **entonces** llego al catálogo | Real |
| E2E-ONB-03 | Entrar como coleccionista | **Dado** «¿Quién eres?», **cuando** busco mi nombre, lo selecciono y continúo, **entonces** llego al catálogo como coleccionista | Real |
| E2E-ONB-04 | Volver a la selección | **Dado** «¿Quién eres?», **cuando** toco «Volver», **entonces** regreso a la selección de perfil | Real |
| E2E-ONB-05 | Error del servidor y reintento | **Dado** que `/collectors` responde 500, **entonces** veo el error, y «Reintentar» carga la lista | Falso |
| E2E-ONB-06 | Sin conexión | **Dado** que no hay conexión, **entonces** veo «No hay conexión…» | Falso |
| E2E-ONB-07 | Sin coleccionistas | **Dado** que `/collectors` responde vacío, **entonces** veo el estado vacío | Falso |

### HU04 · Detalle de artista

Los artistas y álbumes semilla se buscan por su id (`artist_item_100` es Rubén Blades, `artist_item_101` es Queen, `artist_album_100` es Buscando América), porque sus nombres cambian entre backends (ver D-04).

| ID | Escenario | Dado / Cuando / Entonces | Backend | Prueba |
|---|---|---|---|---|
| E2E-HU04-01 | Detalle de una banda | **Dado** la lista de artistas, **cuando** abro Queen, **entonces** veo imagen cuadrada, «BANDA · CREADA EL …» y su discografía | Real | `HU04ArtistDetailE2ETest.bandDetailShowsSquareImageCreationDateAndDiscography` |
| E2E-HU04-02 | Detalle de un músico | **Dado** la lista de artistas, **cuando** abro a Rubén Blades, **entonces** veo imagen redonda, «MÚSICO · NACIÓ EL …», su discografía y sus premios | Real | `HU04ArtistDetailE2ETest.musicianDetailShowsRoundImageBirthDateDiscographyAndPrizes` |
| E2E-HU04-03 | Abrir un álbum de la discografía | **Dado** el detalle de un músico, **cuando** toco Buscando América, **entonces** se abre su detalle (HU02), y atrás vuelve a la ficha | Real | `HU04ArtistDetailE2ETest.tappingAnAlbumOfTheDiscographyOpensItsDetailAndBackReturns` |
| E2E-HU04-04 | Artista no encontrado | **Dado** que `/musicians/{id}` responde 404, **entonces** veo «no encontrado» sin «Reintentar» | Falso | `HU04ArtistDetailErrorE2ETest.aMissingArtistShowsNotFoundWithoutRetry` |
| E2E-HU04-05 | Sin conexión y reintento | **Dado** que `/musicians/{id}` no responde, **entonces** veo «No hay conexión…», y «Reintentar» carga la ficha | Falso | `HU04ArtistDetailErrorE2ETest.networkErrorShowsTheNoConnectionMessageAndRetryLoadsTheArtist` |
| E2E-HU04-06 | Premios con nombre y músico sin banda | **Dado** un músico cuyos premios solo traen id, **entonces** veo el nombre que viene de `/performerprizes`, y «No pertenece a ninguna banda» | Falso | `HU04ArtistDetailErrorE2ETest.prizesShowTheNameFromThePerformerPrizesAndTheMusicianWithoutBandSaysSo` |
| E2E-HU04-07 | Secciones vacías | **Dado** una banda sin integrantes, álbumes ni premios, **entonces** cada sección muestra su mensaje | Falso | `HU04ArtistDetailErrorE2ETest.aBandWithoutMembersAlbumsOrPrizesShowsTheEmptySections` |
| E2E-HU04-08 | Volver a la lista | **Dado** el detalle de un artista, **cuando** toco atrás, **entonces** vuelvo a la lista de artistas | Real | `HU04ArtistDetailE2ETest.backFromTheDetailReturnsToTheArtistList` |

Kraken **K-HU04-01** (`HU04-artist-detail.feature`) recorre el camino principal: lista de artistas → Rubén Blades → Buscando América → atrás.

### HU05 · Listado de coleccionistas

Los coleccionistas semilla son Manolo Bellon (`manollo@caracol.com.co`, id 100) y Jaime Monsalve (`jmonsalve@rtvc.com.co`, id 101).

| ID | Escenario | Dado / Cuando / Entonces | Backend | Prueba |
|---|---|---|---|---|
| E2E-HU05-01 | Ver coleccionistas | **Dado** coleccionistas en el backend, **cuando** abro la pestaña Coleccionistas, **entonces** veo cada uno con su nombre y correo | Real | `HU05CollectorListE2ETest.listShowsTheCollectorsWithTheirEmail` |
| E2E-HU05-02 | Buscar por nombre | **Dado** la lista cargada, **cuando** escribo «monsalve», **entonces** solo veo a Jaime Monsalve | Real | `HU05CollectorListE2ETest.searchByNameKeepsOnlyTheMatchingCollector` |
| E2E-HU05-03 | Buscar por correo | **Dado** la lista cargada, **cuando** escribo «caracol», **entonces** solo veo a Manolo Bellon | Real | `HU05CollectorListE2ETest.searchByEmailFindsTheCollector` |
| E2E-HU05-04 | Sin resultados y limpiar | **Dado** una búsqueda sin coincidencias, **entonces** veo «sin resultados», y «Limpiar búsqueda» vuelve a mostrar a todos | Real | `HU05CollectorListE2ETest.searchWithoutMatchesShowsTheMessageAndClearShowsEveryoneAgain` |
| E2E-HU05-05 | Sin conexión y reintento | **Dado** que `/collectors` no responde, **entonces** veo «No hay conexión…», y «Reintentar» carga la lista | Falso | `HU05CollectorListErrorE2ETest.networkErrorShowsTheNoConnectionMessageAndRetryLoadsTheCollectors` |
| E2E-HU05-06 | Sin coleccionistas | **Dado** que `/collectors` responde vacío, **entonces** veo el estado vacío | Falso | `HU05CollectorListErrorE2ETest.noCollectorsShowsTheEmptyView` |

Que la búsqueda no llama al servicio se verifica en la unitaria `CollectorListViewModelTest` y en el perfilamiento (P-HU05, punto de control «buscar»). Las iniciales, la ✕ del buscador y que tocar una fila envía su id se verifican en `CollectorListContentTest`.

Kraken **K-HU05-01** (`HU05-collector-list.feature`) recorre: pestaña Coleccionistas → buscar por nombre → buscar por correo → búsqueda sin coincidencias → limpiar.

## 12. Análisis de desempeño

**Qué se mide.** Para cada una de las 5 HU (y el onboarding), en un recorrido fijo:

| Métrica | Herramienta | Umbral de aceptación |
|---|---|---|
| Uso de CPU (pico y promedio) y reparto entre hilos (`main` frente a `DefaultDispatcher-worker` / `OkHttp`) | Profiler › Live Telemetry y *Capture System Activities* | El parseo y el mapeo no aparecen en el hilo `main` |
| Memoria: heap Java/Kotlin, memoria nativa (bitmaps) y asignaciones por tipo (`Album`, `Artist`, `String`) | Profiler › *Track Memory Consumption* | El heap vuelve a su nivel tras navegar; sin crecimiento continuo |
| *Frames* lentos o congelados (jank) | System Trace › *Frames* | Sin *frozen frames* (> 700 ms) |
| ANR | Logcat (`ANR in com.dev.wine.music.app`) | 0 |
| Peticiones de red por recorrido | App Inspection › *Network Inspector* | Volver a una pantalla ya cargada no genera peticiones (caché) |
| Tiempo hasta ver los datos | Cronómetro sobre la grabación (System Trace) | Se registra; no tiene umbral fijo |

**Cómo se mide.** En cada dispositivo, la suite automatizada `e2e/profiling` (Kraken + `adb`) ejecuta 3 veces el mismo recorrido por HU, descrito en [Perfilamiento › Escenarios](SP02‐Perfilamiento#2-escenarios), y reporta la mediana. Cada recorrido se graba dos veces: **antes** (código de `develop` previo a los cambios, commit `8921089`) y **después** (rama `feature/sp2-desempeno`). Así se comparan los efectos de los dispatchers, la caché y las micro-optimizaciones.

**En qué dispositivos.** 3 teléfonos físicos de gamas y versiones de Android distintas (fragmentación), listados en [Perfilamiento › Dispositivos](SP02‐Perfilamiento#1-dispositivos).

**Cómo se reporta.** Tablas por HU y dispositivo, capturas del Profiler y conclusiones en [SP02 · Perfilamiento](SP02‐Perfilamiento). Cualquier ANR, fuga o *jank* que se encuentre se registra como issue `bug` con la etiqueta `performance`.

## 13. Inventario de pruebas

### Unitarias (`app/src/test`) · 124 pruebas

| ID | Alcance | Qué verifica | Pruebas | Archivo |
|---|---|---|---|---|
| U-01 a U-12 | HU01–HU03 | Las del sprint 1 (mappers, `safeApiCall`, repositorios, casos de uso y ViewModels), actualizadas al dispatcher inyectado (incluye `ExampleUnitTest`) | 58 | Ver [inventario del sprint 1](SP01-Estrategia-de-pruebas#13-inventario-de-pruebas) |
| U-13 | ONB | Sesión en memoria; selección de perfil; búsqueda, selección y continuar en «¿Quién eres?» | 4 + 2 + 13 | `InMemorySessionRepositoryTest`, `RoleSelectionViewModelTest`, `CollectorPickerViewModelTest` |
| U-14 | PERF · ANR | La red y el mapeo del catálogo corren en el dispatcher IO | 1 | `AlbumRepositoryImplTest` |
| U-15 | PERF · ANR | El orden del catálogo corre en el dispatcher Default | 1 | `GetAlbumsUseCaseTest` |
| U-16 | PERF · Memoria | Segunda carga desde la caché (catálogo, detalle, artistas, coleccionistas); los errores no se guardan; tras `clear()` se vuelve a pedir | 4 + 1 + 1 | `AlbumRepositoryImplTest`, `ArtistRepositoryImplTest`, `CollectorRepositoryImplTest` |
| U-17 | PERF · Memoria | Caché de detalles acotada (LRU de 20); `clear()` e `invalidateAlbums()` | 3 | `RepositoryCacheTest` |
| U-18 | PERF · Micro-opt. | `fastMap` y `fastForEach` conservan el orden y el tamaño | 3 | `FastCollectionsTest` |
| U-19 | HU04 | Detalle de músico y banda (fecha según el tipo, integrantes, álbumes, ids de premios), premios con nombre y organización, bandas desde la caché de artistas | 4 | `ArtistRepositoryImplTest` |
| U-20 | HU04 | Premios cruzados por id, banda del músico, discografía de más antiguo a más nuevo, banda sin banda propia, la ficha se muestra aunque fallen premios o bandas | 6 | `GetArtistDetailUseCaseTest` |
| U-21 | HU04 | Carga por id y tipo de la ruta, error de red, 404, reintento | 5 | `ArtistDetailViewModelTest` |
| U-22 | HU05 | Orden por nombre, búsqueda por nombre y por correo sin tildes, sin coincidencias, limpiar, sin nuevas llamadas al buscar, consulta restaurada, error con reintento y backend vacío | 9 | `CollectorListViewModelTest` |
| U-23 | HU05 · ONB | Iniciales y búsqueda compartidas por HU05 y «¿Quién eres?» | 2 | `CollectorSearchTest` |

### UI de componente (`app/src/androidTest/.../ui`) · 54 pruebas

| ID | HU | Pruebas | Archivo |
|---|---|---|---|
| C-01 | HU01 | 12 | `ui/album/AlbumListContentTest` |
| C-02 | HU02 | 13 | `ui/album/AlbumDetailContentTest` |
| C-03 | HU03 | 7 | `ui/artist/ArtistListContentTest` |
| C-04 | ONB | 6 + 2 | `ui/onboarding/CollectorPickerContentTest`, `RoleSelectionContentTest` |
| C-05 | HU04 | 6 | `ui/artist/ArtistDetailContentTest` |
| C-06 | HU05 | 8 | `ui/collector/CollectorListContentTest` |

### E2E Compose (`app/src/androidTest/.../e2e`) · 43 pruebas

| ID | HU | Casos | Pruebas | Archivo |
|---|---|---|---|---|
| E-01 a E-06 | HU01–HU03 | Regresión del sprint 1 (E2E-HU01-01 a HU03-05) | 21 | `HU01…`, `HU02…`, `HU03…E2ETest` |
| E-07 | HU02 | E2E-HU02-08 | 1 | `HU02AlbumDetailCollectorE2ETest` |
| E-08 | ONB | E2E-ONB-01 a 04 | 2 + 2 | `OnboardingVisitorE2ETest`, `OnboardingCollectorE2ETest` |
| E-09 | ONB | E2E-ONB-05 a 07 | 3 | `OnboardingCollectorErrorE2ETest` |
| E-10 | HU04 | E2E-HU04-01, 02, 03 y 08 | 4 | `HU04ArtistDetailE2ETest` |
| E-11 | HU04 | E2E-HU04-04 a 07 | 4 | `HU04ArtistDetailErrorE2ETest` |
| E-12 | HU05 | E2E-HU05-01 a 04 | 4 | `HU05CollectorListE2ETest` |
| E-13 | HU05 | E2E-HU05-05 y 06 | 2 | `HU05CollectorListErrorE2ETest` |

### E2E Kraken (`e2e/kraken/features`) · 9 escenarios

| ID | HU | Archivo |
|---|---|---|
| K-HU01-01, K-HU01-02, K-HU02-01, K-HU03-01 | HU01–HU03 | Los del sprint 1 |
| K-HU02-02 | HU02 (coleccionista) | `HU02-album-detail-collector.feature` |
| K-ONB-01, K-ONB-02 | ONB | `ONB-enter-as-visitor.feature`, `ONB-enter-as-collector.feature` |
| K-HU04-01 | HU04 | `HU04-artist-detail.feature` |
| K-HU05-01 | HU05 | `HU05-collector-list.feature` |

## 14. Resultados de ejecución y defectos

**Configuración de la ejecución**

| Elemento | Valor |
|---|---|
| Rama | `feature/sp2-desempeno` (commits `a32ee70` y `befd3ac`): dispatchers, caché, micro-optimizaciones y las correcciones D-04 y D-05 |
| APK para Kraken | `distributions/app-debug.apk`, compilado el 14/11/2026 desde esa rama |
| Backend real | BackVynils local en Docker con datos semilla, expuesto al teléfono con `adb reverse tcp:3000 tcp:3000` (`api.base.url=http://localhost:3000/`) |
| Backend falso | `FakeBackendRule` (MockWebServer) en `localhost` del dispositivo |
| Kraken | Node + `kraken-node` y Appium; `adb` y `aapt` en el `PATH` (`ANDROID_HOME/platform-tools` y `build-tools`) |

**Resultados**

| Fecha | Dispositivo | API | Suite | Total | Pasaron | Fallaron | Reporte |
|---|---|---|---|---|---|---|---|
| 14/11/2026 | JVM local (macOS) | — | Unitarias | 91 | 91 | 0 | `app/build/reports/tests/testDebugUnitTest/index.html` |
| 14/11/2026 | JVM local (macOS) | — | Lint (configuración estricta) | — | 0 errores | — | `app/build/reports/lint-results-debug.html` (68 advertencias: versiones nuevas de dependencias e ícono monocromo) |
| 14/11/2026 | LGN-NX3 (físico) | 35 (Android 15) | UI de componente + E2E Compose | 70 | 70 | 0 | `app/build/reports/androidTests/connected/debug/index.html` |
| 14/11/2026 | LGN-NX3 (físico) | 35 (Android 15) | Kraken | 7 escenarios (93 pasos) | 7 | 0 | `e2e/kraken/reports/<id>/index.html` (un reporte por escenario) |
| 14/11/2026 | JVM local (WSL, rama `feature/hu04-detalle-artista`) | — | Unitarias con HU04 | 106 | 106 | 0 | `app/build/reports/tests/testDebugUnitTest/index.html` |
| 14/11/2026 | Emulador Lollipop | 21 (Android 5.0.2) | UI de componente + E2E Compose, suite completa con HU04 (backend local) | 84 | 84 | 0 | `am instrument -r` sobre los APK de debug y de pruebas de la rama `feature/hu04-detalle-artista` |
| 14/11/2026 | Emulador Lollipop | 21 (Android 5.0.2) | Kraken, todos los escenarios con K-HU04-01 (backend local) | 8 escenarios (107 pasos) | 8 | 0 | `e2e/kraken/reports/<id>/index.html` (un reporte por escenario) |
| 14/11/2026 | LGN-NX3 (físico, DEV-1) | 35 (Android 15) | Perfilamiento, build «después» (3 corridas) | 6 escenarios | 5 | 1 (P-HU04, hallazgo H-1) | [SP02 · Perfilamiento](SP02‐Perfilamiento) · `e2e/profiling/results/summary.md` |
| 14/11/2026 | LGN-NX3 (físico, DEV-1) | 35 (Android 15) | Perfilamiento P-HU04 con toques reales (3 corridas) | 1 escenario | 1 | 0 | [SP02 · Perfilamiento › P-HU04](SP02‐Perfilamiento#p-hu04--detalle-de-artista) |
| 14/11/2026 | LGN-NX3 (físico) | 35 (Android 15) | Kraken, suite completa con K-HU04-01 | 8 escenarios | 8 | 0 | `e2e/kraken/reports/<id>/index.html` |
| 14/11/2026 | LGN-NX3 (físico, DEV-1) | 35 (Android 15) | Perfilamiento, build «antes» `8921089` (3 corridas) | 5 escenarios (P-HU04 no existe en ese build) | 5 | 0 | [SP02 · Perfilamiento › Antes y después](SP02‐Perfilamiento#5-antes-y-después-de-las-optimizaciones) |
| 14/11/2026 | JVM local (macOS, rama `feature/hu05-listado-coleccionistas`) | — | Unitarias con HU05 | 124 | 124 | 0 | `app/build/reports/tests/testDebugUnitTest/index.html` |
| 14/11/2026 | JVM local (macOS) | — | Lint con HU05 | — | 0 errores | — | `app/build/reports/lint-results-debug.html` (68 advertencias, las mismas) |
| 14/11/2026 | LGN-NX3 (físico) | 35 (Android 15) | UI de componente + E2E Compose, suite completa con HU04 y HU05 | 98 | 98 | 0 | `app/build/reports/androidTests/connected/debug/index.html` |
| 14/11/2026 | LGN-NX3 (físico) | 35 (Android 15) | Kraken, suite completa con K-HU05-01 | 9 escenarios | 9 | 0 | `e2e/kraken/reports/<id>/index.html` (la primera corrida de K-HU05-01 falló por la prueba: Appium agrega el texto al que ya tiene el buscador; se corrigió limpiando con la ✕ antes de cada consulta) |
| _TODO_ | DEV-2 y DEV-3 (físicos) | | Perfilamiento | | | | [SP02 · Perfilamiento](SP02‐Perfilamiento) |

El total de unitarias incluye la plantilla `ExampleUnitTest`, y el de instrumentadas, `ExampleInstrumentedTest`.

**Detalle de UI de componente y E2E Compose (LGN-NX3, API 35)**

| Clase | Tipo | Resultado |
|---|---|---|
| `AlbumListContentTest` | UI de componente · HU01 | 12 / 12 |
| `AlbumDetailContentTest` | UI de componente · HU02 | 13 / 13 |
| `ArtistListContentTest` | UI de componente · HU03 | 7 / 7 |
| `CollectorPickerContentTest`, `RoleSelectionContentTest` | UI de componente · ONB | 6 / 6 · 2 / 2 |
| `HU01AlbumCatalogE2ETest` | E2E · backend real | 5 / 5 |
| `HU01AlbumCatalogErrorE2ETest` | E2E · backend falso | 3 / 3 |
| `HU02AlbumDetailE2ETest`, `HU02AlbumDetailCollectorE2ETest` | E2E · backend real | 5 / 5 · 1 / 1 |
| `HU02AlbumDetailErrorE2ETest` | E2E · backend falso | 3 / 3 |
| `HU03ArtistListE2ETest` | E2E · backend real | 3 / 3 |
| `HU03ArtistListErrorE2ETest` | E2E · backend falso | 2 / 2 |
| `OnboardingVisitorE2ETest`, `OnboardingCollectorE2ETest` | E2E · backend real | 2 / 2 · 2 / 2 |
| `OnboardingCollectorErrorE2ETest` | E2E · backend falso | 3 / 3 |
| `CollectorListContentTest` | UI de componente · HU05 | 8 / 8 |
| `HU05CollectorListE2ETest` | E2E · backend real | 4 / 4 |
| `HU05CollectorListErrorE2ETest` | E2E · backend falso | 2 / 2 |
| `ExampleInstrumentedTest` | Plantilla | 1 / 1 |

**Detalle de HU04 (emulador Lollipop, API 21)**

| Clase | Tipo | Resultado |
|---|---|---|
| `ArtistDetailContentTest` | UI de componente · HU04 | 6 / 6 |
| `HU04ArtistDetailE2ETest` | E2E · backend local | 4 / 4 |
| `HU04ArtistDetailErrorE2ETest` | E2E · backend falso | 4 / 4 |
| Resto de la suite (HU01–HU03, ONB, `ExampleInstrumentedTest`) | UI de componente + E2E · regresión | 70 / 70 |
| **Total** | | **84 / 84** |

La suite completa se ejecutó en Android 5.0.2 para comprobar también que la app funciona en la versión mínima que exige el curso. Backend: BackVynils local en Docker con datos semilla, visto desde el emulador como `api.base.url=http://10.0.2.2:3000/`. Los resultados son los mismos que con el backend compartido: los datos semilla (artistas 100 y 101, álbumes 100–103, premios 100 y 101) son iguales.

> **Nota del entorno:** el `docker-compose.yml` de BackVynils usa `image: postgres` sin versión; con PostgreSQL 18 la base de datos no arranca (cambió la ruta de los datos) y el servicio web falla con `ENOTFOUND db`. Se levantó fijando `postgres:16` con un archivo de *override* (`services: db: image: postgres:16`).

**Detalle de Kraken con HU04 (emulador Lollipop, API 21, backend local)**

| ID | Escenario | Pasos | Duración | Resultado |
|---|---|---:|---:|---|
| K-HU01-01 | Buscar por intérprete, filtrar por género y limpiar | 22 | 47 s | Pasó |
| K-HU01-02 | Abrir un álbum del catálogo y volver | 9 | 23 s | Pasó |
| K-HU02-01 | Abrir el detalle de un álbum y ver su información | 11 | 23 s | Pasó |
| K-HU02-02 | Abrir el detalle como coleccionista y ver «Agregar track» | 12 | 24 s | Pasó |
| K-HU03-01 | Ver los artistas y filtrarlos por tipo | 18 | 29 s | Pasó |
| **K-HU04-01** | **Abrir un músico desde la lista, luego un álbum de su discografía y volver** | **14** | **26 s** | **Pasó** |
| K-ONB-01 | Entrar como visitante y llegar al catálogo | 7 | 23 s | Pasó |
| K-ONB-02 | Buscar mi perfil de coleccionista, seleccionarlo y continuar | 14 | 27 s | Pasó |

**Detalle de Kraken (LGN-NX3, API 35, APK de `distributions/`)**

| ID | Escenario | Pasos | Duración | Resultado |
|---|---|---:|---:|---|
| K-HU01-01 | Buscar por intérprete, filtrar por género y limpiar | 22 | 43 s | Pasó |
| K-HU01-02 | Abrir un álbum del catálogo y volver | 9 | 25 s | Pasó |
| K-HU02-01 | Abrir el detalle de un álbum y ver su información | 11 | 30 s | Pasó |
| K-HU02-02 | Abrir el detalle como coleccionista y ver «Agregar track» | 12 | 27 s | Pasó |
| K-HU03-01 | Ver los artistas y filtrarlos por tipo | 18 | 36 s | Pasó |
| K-ONB-01 | Entrar como visitante y llegar al catálogo | 7 | 25 s | Pasó |
| K-ONB-02 | Buscar mi perfil de coleccionista, seleccionarlo y continuar | 14 | 29 s | Pasó |

**Historial de ejecuciones del 14/11/2026 (LGN-NX3)**

| # | Resultado | Qué pasó |
|---|---|---|
| 1 | 10 / 24 (detenida) | Sin `adb reverse` el teléfono no llegaba al backend local: fallaron todas las E2E con backend real y pasaron todas las de backend falso |
| 2 | 60 / 70 | Con `adb reverse`, 10 E2E de HU01 y HU02 no encontraron el álbum «Buscando América Prueba» (defecto D-04) |
| 3 | 11 / 11 | Solo las clases afectadas, después de corregir D-04 |
| 4 | **70 / 70** | Suite completa en verde |
| 5 | Kraken 0 / 1 (detenida) | La app mostró «No hay conexión»: Appium reinició el servidor de adb y se perdió `adb reverse` (defecto D-05) |
| 6 | **Kraken 7 / 7** | Con la corrección de D-05, los 7 escenarios en verde |

La regresión del sprint 1 (HU01–HU03) sigue en verde después de los cambios de desempeño (dispatchers, caché y micro-optimizaciones). Las E2E con backend falso recorren ese mismo código y pasaron en todas las ejecuciones.

**Defectos encontrados**

| ID | Severidad | Casos afectados | Descripción | Corrección | Estado |
|---|---|---|---|---|---|
| D-03 | Media | — | Algunas portadas e imágenes de artistas no cargan | — | Abierto: [#30](https://github.com/jhon0520/Andes-Vynils-App/issues/30) |
| D-04 | Alta | E2E-HU01-01 a 05, E2E-HU02-01 a 04 y 08; K-HU01-01, K-HU01-02, K-HU02-01 y K-HU02-02 | Las pruebas buscaban el álbum de referencia por el nombre «Buscando América Prueba», que solo existe en algunos backends compartidos; en BackVynils con datos semilla (`sql/data.sql`) el álbum 100 se llama «Buscando América». | Commit `a32ee70`: Compose y Kraken ubican el álbum por su id (`album_item_100`); nuevo paso de Kraken para hacer scroll a un id. | Corregido · [#38](https://github.com/jhon0520/Andes-Vynils-App/issues/38) |
| D-05 | Media | K-HU01-01 (y cualquier escenario de Kraken con backend local) | Con BackVynils en el computador y el teléfono por USB, Appium reiniciaba el servidor de adb al arrancar y se perdía `adb reverse`; la app mostraba «No hay conexión». | Commit `befd3ac`: el hook `Before` de Kraken vuelve a ejecutar `adb reverse` cuando `api.base.url` apunta a `localhost`. | Corregido · [#39](https://github.com/jhon0520/Andes-Vynils-App/issues/39) |
| D-06 | Media | P-HU04 (perfilamiento) en HONOR LGN-NX3, Android 15 | En el perfilamiento, el clic de Appium sobre un artista llegaba a la app pero no abría el detalle. Con un toque real el detalle abre y K-HU04-01 pasa en el mismo teléfono: el defecto era de la prueba, no de HU04. | Commit `ce2ea35` (rama `fix/D-06-hu04-detalle-artista`): los toques medidos usan `adb shell input tap`; P-HU04 pasa 3/3. | Corregido · [#43](https://github.com/jhon0520/Andes-Vynils-App/issues/43) |
| _TODO_ | | | | | |
