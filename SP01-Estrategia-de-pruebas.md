# SP01 · Estrategia de pruebas

**Wine Music (Vinilos)** · Equipo 10 · Sprint 1 (semanas 3 y 4)

La estrategia sigue la plantilla del curso de *Pruebas automatizadas*: aplicación bajo pruebas, contexto, **objetivos por funcionalidad**, presupuesto, **TNT (técnicas, niveles y tipos)** y **distribución de esfuerzo**. Después vienen el entorno, los casos E2E, el inventario y los resultados de la ejecución.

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
11. [Gestión de datos de prueba](#11-gestión-de-datos-de-prueba)
12. [Casos E2E por HU](#12-casos-e2e-por-hu)
13. [Inventario de pruebas](#13-inventario-de-pruebas)
14. [Resultados de ejecución y defectos](#14-resultados-de-ejecución-y-defectos)

---

## 1. Aplicación bajo pruebas

### 1.1 Nombre
Vinilos – *Wine Music* (paquete `com.dev.wine.music.app`).

### 1.2 Versión
`1.0` (versionCode 1), release del sprint 1. `minSdk 21` (Android 5.0 Lollipop), `targetSdk 35`.

### 1.3 Descripción
App nativa Android en Kotlin + Jetpack Compose para que **visitantes** y **coleccionistas** consulten un catálogo de álbumes de vinilo, sus artistas y los coleccionistas. Consume la API REST **BackVynils** (NestJS + PostgreSQL). Arquitectura MVVM + Repository + Service Adapter (Retrofit) con inyección de dependencias Hilt.

### 1.4 Funcionalidades core (alcance del sprint 1)

| HU | Funcionalidad | Pantalla | Endpoints | Responsable |
|---|---|---|---|---|
| HU01 | [Consultar catálogo de álbumes](HU01-‐-Consultar-catálogo-de-álbumes): búsqueda por nombre o intérprete y filtro por género | `AlbumListScreen` | `GET /albums` | Jesús Quesada |
| HU02 | [Consultar la información detallada de un álbum](HU02-‐-Consultar-la-información-detallada-de-un-álbum): datos, tracks por lado, intérpretes y reseñas con autor | `AlbumDetailScreen` | `GET /albums/{id}`, `GET /collectors` | Jhon Linares |
| HU03 | [Consultar el listado de artistas](HU03-‐-Consultar-el-listado-de-artistas): músicos y bandas, filtro por tipo | `ArtistListScreen` | `GET /musicians`, `GET /bands` | Nicolás Zambrano |

**Fuera de alcance en este sprint:** las funciones que dependen de HU de sprints siguientes. Por ejemplo, el botón «Crear álbum» (HU07), «Agregar track» (HU08), el perfil coleccionista, la navegación al detalle de artista (HU04) y la pestaña Coleccionistas (HU05). Se probarán cuando se implementen esas historias.

### 1.5 Diagrama de arquitectura
Ver el [diagrama de componentes UML](SP01-Arquitectura#diagrama-de-componentes-uml). Las pruebas se ubican por capa: unitarias en `domain` y `data` con *fakes*, de ViewModel en `ui` con `MainDispatcherRule`, de componente Compose sin red y E2E sobre `MainActivity`.

### 1.6 Diagrama de contexto

```mermaid
flowchart LR
    V(["Visitor"]) -- browses --> APP["Vinilos App<br/>(Android 5.0+)"]
    C(["Collector"]) -- browses --> APP
    APP -- "REST / JSON" --> API["BackVynils API<br/>NestJS"]
    API --> DB[("PostgreSQL")]
    APP -- HTTPS --> IMG["Image hosts<br/>(covers, photos)"]
    QA(["QA team<br/>JUnit · Compose UI Test · Kraken"]) -. tests .-> APP
    QA -. "error scenarios" .-> FAKE["FakeBackendRule<br/>(MockWebServer)"]
    FAKE -. replaces API .-> APP
```

### 1.7 Modelo de datos
Entidades que verifican las pruebas: `Album` (name, cover, releaseDate, description, genre, recordLabel, tracks, performers, comments), `Track`, `Comment`, `Artist` (`MUSICIAN` | `BAND`) y `Collector`. Valores enumerados: `genre ∈ {Classical, Salsa, Rock, Folk}`. Diagrama: [modelo de dominio](SP01-Arquitectura#modelo-de-dominio).

### 1.8 Modelo de GUI
Barra inferior (Álbumes · Artistas · Coleccionistas) y detalle de álbum. Cada pantalla tiene los estados **cargando, datos, vacío, sin resultados y error (sin red, no encontrado, servidor) con «Reintentar»**. Wireframes: [wireframe comprometido](https://send-sauna-69077229.figma.site/). Las pruebas localizan los elementos por `testTag` (p. ej. `album_list`, `album_search_input`, `album_genre_tab_salsa`, `album_detail`, `artist_list`, `nav_artists`, `back_button`).

## 2. Contexto de la estrategia

### 2.1 Pruebas y versiones previas
Es la primera versión de la app: no hay pruebas previas ni defectos heredados. En el inception solo se validaron los wireframes y las HU con el equipo.

### 2.2 Objetivo de negocio
Entregar a The Software Design Company (TSDC) una primera versión estable de las HU de consulta que funcione **desde Android 5.0 (API 21)**, con datos reales de BackVynils y manejo correcto de los errores del servicio, para que el cliente apruebe el avance hacia las HU siguientes.

### 2.3 Regresión
Como es el primer sprint, la regresión cubre la arquitectura base: arranque de la app, barra de navegación inferior y estados de carga, error y vacío.

## 3. Objetivos de la estrategia

Un objetivo por funcionalidad o pantalla. La tabla TNT (sección 6) indica cómo se prueba cada uno.

| ID | Funcionalidad / pantalla | Objetivo de prueba | Casos E2E |
|---|---|---|---|
| **OBJ-1** | HU01 · Catálogo de álbumes | Verificar que el catálogo muestra los álbumes del backend con nombre e intérprete; que la búsqueda (sin tildes ni mayúsculas) y el filtro por género devuelven solo los álbumes que cumplen ambos criterios; que «sin resultados» se puede limpiar, y que tocar un álbum abre su detalle. | E2E-HU01-01 a 05, K-HU01-01, K-HU01-02 |
| **OBJ-2** | HU02 · Detalle de álbum | Verificar que el detalle muestra sello, fecha (dd/mm/aaaa), tracks por lado con su duración, intérpretes y reseñas con su autor; que un álbum inexistente muestra «no encontrado» sin «Reintentar», y que «Volver» regresa al catálogo. | E2E-HU02-01 a 04, K-HU02-01 |
| **OBJ-3** | HU03 · Listado de artistas | Verificar que se listan músicos y bandas juntos (dos servicios en paralelo), que el filtro por tipo muestra solo el tipo elegido, que «Todos» los recupera y que cada músico muestra su banda o «Sin banda». | E2E-HU03-01 a 03, K-HU03-01 |
| **OBJ-4** | Transversal · Errores y estados | Verificar en las tres pantallas los estados de carga, vacío, sin conexión, error del servidor (500) y no encontrado (404), y que «Reintentar» vuelve a cargar los datos. | E2E-HU01-06 a 08, E2E-HU02-05 a 07, E2E-HU03-04 y 05 |
| **OBJ-5** | Transversal · Compatibilidad | Verificar que el APK se instala, abre y recorre las tres HU sin fallos en Android 5.0 (API 21), una versión media (API 30) y la más reciente (API 35). | Suite instrumentada + Kraken en cada versión |
| **OBJ-6** | Transversal · Lógica y datos | Verificar que mappers, `safeApiCall`, repositorios, casos de uso y ViewModels transforman, ordenan y filtran los datos correctamente, sin red ni Android. | Unitarias U-01 a U-12 |

## 4. Duración de la iteración y cronograma

Sprint 1 = **2 semanas** (semanas 3 y 4 del curso). Las pruebas se escriben junto con cada HU: una HU solo se cierra con sus pruebas en verde.

| Semana | Actividad |
|---|---|
| S3 | Definir la estrategia; pruebas unitarias y de componente al desarrollar cada HU (en el mismo PR) |
| S4 (lunes a jueves) | E2E Compose (backend real y errores) y Kraken de HU01, HU02 y HU03 |
| S4 (viernes y sábado) | Ejecución completa en los emuladores y en un dispositivo físico; registro de defectos |
| S4 (domingo) | Reporte de resultados en esta página y release en `main` |

Cada responsable automatiza las pruebas de su HU. La ejecución completa y el reporte se reparten en la reunión del lunes.

## 5. Presupuesto de pruebas

### 5.1 Recursos humanos

| Integrante | Rol en pruebas | Dedicación estimada |
|---|---|---|
| Jesús Enrique Quesada Díaz | Pruebas de HU01: unitarias, componente, E2E y Kraken | 5 h/semana |
| Jhon Edman Linares Rivera | Pruebas de HU02 y la infraestructura de E2E de errores (`FakeBackendRule`) | 5 h/semana |
| Nicolas Zambrano Madero | Pruebas de HU03, estrategia y reporte de resultados en la wiki | 5 h/semana |
| Juan Martin Santos Ayala | Compatibilidad (API 21, `minSdk 21`), análisis estático (lint) y APK del release | 5 h/semana |

Total: 4 personas × 5 h × 2 semanas = **40 horas-persona**.

### 5.2 Recursos computacionales

| Recurso | Uso |
|---|---|
| 4 portátiles con Android Studio y JDK 17 | Desarrollo y ejecución de `./gradlew test` y `connectedDebugAndroidTest` |
| Emuladores AVD: API 21 (Android 5.0), API 30 (Android 11) y API 35 (Android 15) | Compatibilidad (OBJ-5) y E2E |
| Teléfono físico Motorola moto e20 (API 30) | Ejecución oficial de las E2E y de Kraken |
| BackVynils en Docker (local) y en Render | Backend real para las E2E |
| Node 20, Kraken y Appium | Escenarios Gherkin |

### 5.3 Recursos económicos
**USD 0.** Todas las herramientas son gratuitas o de código abierto (Android Studio, JUnit, Compose UI Test/Espresso, MockWebServer, Kraken, Appium, Docker) y el backend corre en el plan gratuito de Render. No se contratan servicios ni personal externo.

## 6. TNT: técnicas, niveles y tipos de prueba

| Nivel | Tipo | Técnica | Objetivo | Herramienta · ubicación |
|---|---|---|---|---|
| Unidad | Funcional (caja blanca) | Pruebas unitarias con API y repositorios falsos | OBJ-6, OBJ-1, OBJ-2, OBJ-3 | JUnit 4 + kotlinx-coroutines-test · `app/src/test` (mappers, `safeApiCall`, repositorios, casos de uso) |
| Unidad | Funcional | ViewModel con `MainDispatcherRule` y repositorios falsos | OBJ-1, OBJ-2, OBJ-3, OBJ-4 | JUnit 4 · `AlbumListViewModelTest`, `AlbumDetailViewModelTest`, `ArtistListViewModelTest` |
| Integración (UI de componente) | Funcional | Cada `XxxContent` con un `UiState` fijo: carga, error, «no encontrado», vacío, sin resultados, datos y clics | OBJ-1, OBJ-2, OBJ-3, OBJ-4 | Compose UI Test (sobre Espresso) · `app/src/androidTest/.../ui` |
| Sistema | Funcional (caja negra) | E2E sobre `MainActivity` contra BackVynils real, con escenarios Dado / Cuando / Entonces | OBJ-1, OBJ-2, OBJ-3 | Compose UI Test + Hilt · `e2e/HUxx…E2ETest` |
| Sistema | No funcional (robustez) | E2E de la app completa contra un backend falso que responde 500, 404, sin conexión o lista vacía | OBJ-4 | Compose UI Test + `FakeBackendRule` · `e2e/HUxx…ErrorE2ETest` |
| Sistema (aceptación) | Funcional (caja negra) | Recorrido principal de cada HU en Gherkin sobre el APK instalado | OBJ-1, OBJ-2, OBJ-3 | Kraken (Appium + Cucumber) · `e2e/kraken/features` |
| Sistema | No funcional (compatibilidad) | Instalación del APK y ejecución de la suite instrumentada en API 21, 30 y 35 | OBJ-5 | Emuladores AVD, moto e20, `adb install -r` |
| Sistema | Exploratoria | Sesiones manuales de 30 min: rotación, red caída, datos largos | OBJ-4, OBJ-5 | Dispositivo físico + ADB |
| Unidad | Estática | Análisis estático y lint estricto | OBJ-6 | `./gradlew lint` |

> La app está hecha solo con Jetpack Compose, así que las pruebas de UI usan **Compose UI Test**, que corre sobre la infraestructura de Espresso (`AndroidJUnitRunner`, Espresso 3.7.0). Las vistas Compose no se localizan con `onView(withId())`; se localizan por `testTag` y por texto.

**¿Por qué un backend falso para los errores?** Con el backend real no se puede provocar un 500, un 404 o una caída de red de forma repetible. Las pruebas `…ErrorE2ETest` reemplazan solo la URL (`@UninstallModules(ApiConfigModule::class)` + `@BindValue @ApiBaseUrl`) y apuntan la app real a `FakeBackendRule`. Todo lo demás es el código de producción.

**Pirámide:** muchas unitarias (rápidas, sin dispositivo), varias de componente por pantalla y pocas E2E por HU, enfocadas en el camino principal, la navegación y los errores.

```mermaid
flowchart TB
    E2E["E2E · Compose on MainActivity + Kraken<br/>20 Compose + 4 Kraken"]
    UIT["UI component · XxxContent<br/>25 tests"]
    UNIT["Unit · JUnit<br/>55 tests"]
    E2E --- UIT --- UNIT
```

## 7. Distribución de esfuerzo

Horas-persona planeadas por semana y técnica (40 h en total):

| Actividad / técnica | Semana 3 | Semana 4 | Total | % |
|---|---:|---:|---:|---:|
| Estrategia, objetivos y casos (Dado / Cuando / Entonces) | 4 | 1 | 5 | 12,5 % |
| Unitarias (mappers, repositorios, casos de uso, ViewModels) | 8 | 2 | 10 | 25 % |
| UI de componente (`XxxContent`) | 4 | 2 | 6 | 15 % |
| E2E Compose con backend real y con backend falso | 2 | 7 | 9 | 22,5 % |
| Kraken (un escenario por recorrido principal) | 1 | 3 | 4 | 10 % |
| Compatibilidad (API 21/30/35) y exploratorias | 0 | 3 | 3 | 7,5 % |
| Ejecución, defectos como issues y reporte en la wiki | 1 | 2 | 3 | 7,5 % |
| **Total** | **20** | **20** | **40** | **100 %** |

Por funcionalidad: HU01 30 % · HU02 30 % · HU03 25 % · transversales (errores, compatibilidad) 15 %.

## 8. Entorno

| Elemento | Valor |
|---|---|
| Backend por defecto | BackVynils en Render, `https://backvynils-q6yc.onrender.com/` (`api.base.url` en `gradle.properties`). Si estuvo inactivo, la primera petición puede tardar hasta un minuto. |
| Backend local (opcional) | [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) en Docker; en `local.properties`, `api.base.url=http://10.0.2.2:3000/` para el emulador, o la IP del equipo para un dispositivo físico |
| Backend falso | `FakeBackendRule` levanta MockWebServer en `localhost` dentro del dispositivo; no requiere configuración |
| Datos de prueba | Datos semilla de BackVynils: «Buscando América» (Salsa, Rubén Blades, Elektra, 01/08/1984, primer track «Decisiones» 5:05, reseña de Manolo Bellon) y músicos y bandas como Queen. Para errores, `FakeBackendData`. |
| Emuladores | Android 5.0 (API 21, versión mínima), Android 11 (API 30) y Android 15 (API 35) |
| Dispositivo físico | Al menos uno por integrante, con el APK de `distributions/` |
| Preparación | Animaciones desactivadas: `adb shell settings put global window_animation_scale 0`, igual para `transition_animation_scale` y `animator_duration_scale` |

> **Riesgo cerrado:** `minSdk` bajó de 24 a 21 (commit `262a0db`), por lo que la app ya se puede instalar y probar desde Android L (API 21), como exige el curso.

## 9. Herramientas y comandos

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

## 10. Criterios de entrada y salida

**Entrada:** la HU está mergeada en `develop`, el build compila y el backend responde en `/albums`.

**Salida (para hacer el release del sprint):**
- 100 % de las pruebas automatizadas en verde (unitarias, UI y E2E).
- Cada HU del sprint con al menos una prueba E2E Compose y un escenario Kraken.
- 0 defectos críticos o altos abiertos; los demás quedan como issues con etiqueta `bug`.
- El APK de `distributions/` se instala y abre en los emuladores del entorno, incluido Android 5.0 (API 21).

## 11. Gestión de datos de prueba

- **Solo lectura:** las tres HU del sprint 1 solo leen datos; las E2E con backend real usan los datos semilla de BackVynils.
- **Aserciones robustas:** se verifica que un elemento exista (no conteos, orden ni «el primero»), y los filtros se comprueban con «todos los ítems mostrados cumplen», para que las pruebas sigan en verde aunque el backend tenga más datos que la semilla.
- **Sin resultados determinista:** la búsqueda vacía usa un texto que ningún álbum puede cumplir (`zzz-e2e-no-results`).
- **Escenarios de error:** usan `FakeBackendRule` con respuestas fijas (`FakeBackendData`), sin depender del backend real.
- **Antes de la corrida oficial:** dejar BackVynils en datos semilla con `docker-compose down -v` (el backend tiene `dropSchema: false`, y reiniciarlo no borra datos).
- Detalle en [`docs/E2E-testing-guide.md`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/docs/E2E-testing-guide.md), sección «Datos de prueba y estado del backend».

## 12. Casos E2E por HU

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

## 13. Inventario de pruebas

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
| K-HU01-01 | HU01 | Buscar por intérprete, filtrar por género y limpiar | `HU01-album-catalog.feature` | |
| K-HU01-02 | HU01 | Abrir un álbum del catálogo y volver | `HU01-open-detail-from-catalog.feature` | |
| K-HU02-01 | HU02 | Abrir el detalle de un álbum y ver su información | `HU02-album-detail.feature` | |
| K-HU03-01 | HU03 | Ver los artistas y filtrarlos por tipo | `HU03-artist-list.feature` | |

Las rutas de Kotlin son relativas a `com/dev/wine/music/app` dentro de `app/src/test` (unitarias) o `app/src/androidTest` (UI y E2E). La infraestructura compartida está en `e2e/FakeBackendRule`, `e2e/FakeBackendData`, `e2e/E2EMatchers`, `fakes/` y `util/MainDispatcherRule`.

## 14. Resultados de ejecución y defectos

**Configuración de la ejecución**

| Elemento | Valor |
|---|---|
| Rama | release, con las correcciones de los defectos D-01 y D-02 |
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

**Pendiente para el cierre de la iteración:** con `minSdk 21`, volver a ejecutar la suite instrumentada y Kraken en un emulador Android 5.0 (API 21) con el APK nuevo y agregar la fila a la tabla de resultados. Los defectos D-01 y D-02 se registran como issues con etiqueta `bug`.
