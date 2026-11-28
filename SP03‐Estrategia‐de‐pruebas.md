# SP03 · Estrategia de pruebas

**Wine Music (Vinilos)** · Equipo 10 · Sprint 3 (semanas 7 y 8)

Usa la misma plantilla de los sprints 1 y 2 (curso de *Pruebas automatizadas*): aplicación bajo pruebas, contexto, **objetivos por funcionalidad**, presupuesto, **TNT (técnicas, niveles y tipos)** y **distribución de esfuerzo**. Este sprint cierra el MVP con las 8 HU y suma cuatro frentes:

1. Las pruebas de las HU nuevas (HU06, HU07 y HU08), que por primera vez **escriben datos** en el backend.
2. La **regresión** completa de HU01–HU05 y del onboarding, para no inyectar daños colaterales.
3. El **perfilamiento** de las 8 HU en 3 dispositivos físicos.
4. Las **pruebas de reconocimiento** (aleatorias y de exploración sistemática) y la **revisión de accesibilidad**.

> **Dónde encontrar cada componente**
>
> | Componente | Objetivo (§3) | TNT (§6) | Descripción | Resultados |
> |---|---|---|---|---|
> | **Análisis de desempeño** | [OBJ-5](#3-objetivos-de-la-estrategia) | Fila «No funcional (desempeño)» y Lint | [§12 · Análisis de desempeño](#12-análisis-de-desempeño) | [SP03 · Perfilamiento](SP03‐Perfilamiento) |
> | **Revisión de accesibilidad** | [OBJ-7](#3-objetivos-de-la-estrategia) | Fila «No funcional (accesibilidad)» y Lint | [§14 · Revisión de accesibilidad](#14-revisión-de-accesibilidad) | [SP03 · Accesibilidad](SP03‐Accesibilidad) |
> | **Observabilidad** | [OBJ-9](#3-objetivos-de-la-estrategia) | Fila «No funcional (observabilidad)» | [§12 · Observabilidad](#12-análisis-de-desempeño) (al final de la sección) | [SP03 · Perfilamiento](SP03‐Perfilamiento) y [Pruebas de reconocimiento](SP03‐Pruebas‐de‐reconocimiento) |
> | **Pruebas de reconocimiento** | [OBJ-6](#3-objetivos-de-la-estrategia) | Filas «Reconocimiento aleatorio» y «Reconocimiento por exploración sistemática» | [§13 · Pruebas de reconocimiento](#13-pruebas-de-reconocimiento) | [SP03 · Pruebas de reconocimiento](SP03‐Pruebas‐de‐reconocimiento) |
> | **Casos E2E de las HU** | [OBJ-1 a OBJ-4](#3-objetivos-de-la-estrategia) | Filas de sistema y aceptación | [§11 · Casos E2E por HU](#11-casos-e2e-por-hu) | [§16 · Resultados](#16-resultados-de-ejecución-y-defectos) |

## Contenido

1. [Aplicación bajo pruebas](#1-aplicación-bajo-pruebas)
2. [Contexto de la estrategia](#2-contexto-de-la-estrategia)
3. [Objetivos de la estrategia](#3-objetivos-de-la-estrategia)
4. [Duración de la iteración y cronograma](#4-duración-de-la-iteración-y-cronograma)
5. [Presupuesto de pruebas](#5-presupuesto-de-pruebas)
6. [TNT: técnicas, niveles y tipos de prueba](#6-tnt-técnicas-niveles-y-tipos-de-prueba)
7. [Distribución de esfuerzo](#7-distribución-de-esfuerzo)
8. [Entorno y datos de prueba](#8-entorno-y-datos-de-prueba)
9. [Herramientas y comandos](#9-herramientas-y-comandos)
10. [Criterios de entrada y salida](#10-criterios-de-entrada-y-salida)
11. [Casos E2E por HU](#11-casos-e2e-por-hu)
12. [Análisis de desempeño](#12-análisis-de-desempeño)
13. [Pruebas de reconocimiento](#13-pruebas-de-reconocimiento)
14. [Revisión de accesibilidad](#14-revisión-de-accesibilidad)
15. [Inventario de pruebas](#15-inventario-de-pruebas)
16. [Resultados de ejecución y defectos](#16-resultados-de-ejecución-y-defectos)

---

## 1. Aplicación bajo pruebas

### 1.1 Nombre y versión
Vinilos – *Wine Music* (`com.dev.wine.music.app`), release del sprint 3 (MVP con HU01–HU08). `minSdk 21` (Android 5.0), `targetSdk 35`.

### 1.2 Funcionalidades en alcance

| ID | Funcionalidad | Pantalla | Endpoints | Tipo en este sprint | Responsable |
|---|---|---|---|---|---|
| HU01 | [Catálogo de álbumes](HU01-‐-Consultar-catálogo-de-álbumes) | `AlbumListScreen` | `GET /albums` | Regresión + desempeño + reconocimiento + accesibilidad | Jesús Quesada |
| HU02 | [Detalle de álbum](HU02-‐-Consultar-la-información-detallada-de-un-álbum) | `AlbumDetailScreen` | `GET /albums/{id}`, `GET /collectors` | Regresión + desempeño + reconocimiento + accesibilidad | Jhon Linares |
| HU03 | [Listado de artistas](HU03-‐-Consultar-el-listado-de-artistas) | `ArtistListScreen` | `GET /musicians`, `GET /bands` | Regresión + desempeño + reconocimiento + accesibilidad | Nicolás Zambrano |
| HU04 | [Detalle de artista](HU04-‐-Consultar-la-información-detallada-de-un-artista) | `ArtistDetailScreen` | `GET /musicians/{id}`, `GET /bands/{id}`, `GET /performerprizes` | Regresión + desempeño + reconocimiento + accesibilidad | Juan Martín Santos |
| HU05 | [Listado de coleccionistas](HU05-‐-Consultar-listado-de-coleccionistas) | `CollectorListScreen` | `GET /collectors` | Regresión + desempeño + reconocimiento + accesibilidad | Nicolás Zambrano |
| HU06 | [Detalle de coleccionista](HU06-‐-Consultar-la-información-detallada-de-coleccionista) | `CollectorDetailScreen` | `GET /collectors/{id}` (con favoritos, colección y comentarios) | **Nueva** + desempeño + reconocimiento + accesibilidad | Jhon Linares |
| HU07 | [Crear un álbum](HU07-‐-Crear-un-álbum) | `AlbumCreateScreen` | `POST /albums` | **Nueva (escritura)** + desempeño + reconocimiento + accesibilidad | Juan Martín Santos |
| HU08 | [Asociar tracks a un álbum](HU08-‐-Asociar-tracks-con-un-álbum) | `AddTrackSheet` (desde `AlbumDetailScreen`) | `POST /albums/{id}/tracks` | **Nueva (escritura)** + desempeño + reconocimiento + accesibilidad | Juan Martín Santos |
| ONB | Selección de perfil (visitante o coleccionista) | `RoleSelectionScreen`, `CollectorPickerScreen` | `GET /collectors` | Regresión + accesibilidad | Jhon Linares |
| A11Y | Accesibilidad de todas las pantallas | Todas | — | **Nueva (no funcional)** | Equipo |

**Fuera de alcance:** HU09 a HU15, que no forman parte del MVP.

### 1.3 Arquitectura y lugar de cada prueba
Ver el diseño arquitectónico del sprint 3. Las capas y los lugares de prueba no cambian respecto al sprint 2:
- **Unitarias:** en `domain`, `data` y `util`, con *fakes* y dispatcher inyectado.
- **ViewModel:** en `ui`, con `MainDispatcherRule`.
- **Componente:** Compose sin red.
- **E2E:** sobre `MainActivity`, con el backend real o con `FakeBackendRule`.
- **Kraken, perfilamiento y reconocimiento:** sobre el APK instalado.

## 2. Contexto de la estrategia

### 2.1 Versiones y pruebas previas
Hay una versión anterior: el release del sprint 2 (`release-sp02`), con HU01–HU05 y el onboarding. Su suite quedó en verde: 124 unitarias, 98 instrumentadas y 9 escenarios Kraken (ver [resultados del sprint 2](SP02‐Estrategia‐de‐pruebas#14-resultados-de-ejecución-y-defectos)). El perfilamiento del sprint 2 está en [SP02 · Perfilamiento](SP02‐Perfilamiento).

### 2.2 Lo que pide la iteración 3
TSDC pide consolidar el MVP con las 8 HU y seguir buenas prácticas de **accesibilidad** (diseño universal). Para este sprint pide:
- probar las funcionalidades nuevas;
- asegurar que no se inyectan daños colaterales en las existentes;
- perfilar el desempeño en diferentes dispositivos físicos;
- hacer **pruebas de reconocimiento aleatorias y de exploración sistemática**.

### 2.3 Objetivo de negocio
Que TSDC reciba un MVP con las 8 HU que:
- se instala y funciona desde Android 5.0;
- no se cierra ante un uso inesperado;
- no se ralentiza en teléfonos de gama baja;
- puede usarse con lector de pantalla y con texto grande.

Además, crear álbumes y tracks no debe dejar datos inconsistentes en el catálogo.

### 2.4 Regresión
HU06, HU07 y HU08 tocan código compartido:
- HU06 usa `CollectorApi` y el repositorio de coleccionistas, y conecta la navegación desde HU05.
- HU07 invalida la caché del catálogo para que el álbum nuevo aparezca.
- HU08 recarga el detalle del álbum (HU02).

Por eso, **toda la suite de los sprints 1 y 2 se vuelve a ejecutar** (unitarias, componente, E2E y Kraken) en cada PR y antes del release. La suite debe seguir en verde también en el emulador API 21.

## 3. Objetivos de la estrategia

| ID | Funcionalidad | Objetivo de prueba | Casos |
|---|---|---|---|
| **OBJ-1** | HU01–HU05 y ONB · Regresión | Verificar que las funcionalidades de los sprints 1 y 2 se comportan igual después de integrar HU06–HU08. | Suite completa de los sprints 1 y 2 |
| **OBJ-2** | HU06 · Detalle de coleccionista | Verificar el contacto, los artistas favoritos, la colección con precio y estado, y los comentarios con su álbum y calificación. También la navegación a artista (HU04) y a álbum (HU02), el estado «no encontrado» (404), las secciones vacías y los errores con «Reintentar». | E2E-HU06-01 a 08, K-HU06-01 |
| **OBJ-3** | HU07 · Crear un álbum | Verificar los campos obligatorios, la URL `https://` con vista previa, la fecha dd/mm/aaaa no futura, los valores válidos de género y sello, y el contador de la descripción. También el botón deshabilitado hasta que el formulario sea válido, el envío único, los errores 400/412/500 que conservan los datos y que el álbum creado aparece en el catálogo. | E2E-HU07-01 a 06, K-HU07-01 |
| **OBJ-4** | HU08 · Asociar tracks | Verificar que solo el coleccionista ve «Agregar track», la posición del nuevo track, la duración mm:ss, que el track guardado aparece en el tracklist, que «Cancelar» no cambia nada y que los errores conservan los datos. | E2E-HU08-01 a 05, K-HU08-01 |
| **OBJ-5** | Desempeño | Verificar en 3 dispositivos físicos que las 8 HU no tienen ANR, *crashes* ni crecimiento continuo de memoria, y medir arranque, CPU, memoria, *frames* y peticiones. | P-HU01 a P-HU08, P-ONB |
| **OBJ-6** | Reconocimiento | Encontrar *crashes*, ANR y pantallas inalcanzables con eventos aleatorios y con una exploración sistemática de la GUI, sin guiones previos. | REC-01 a REC-03 |
| **OBJ-7** | Accesibilidad | Verificar que las pantallas cumplen las reglas de Accessibility Scanner (etiquetas, tamaño táctil de 48 dp, contraste y texto escalable) y que el recorrido principal de cada HU se completa con TalkBack y con fuente grande. | A11Y-01 a A11Y-04 |
| **OBJ-8** | Compatibilidad | Verificar que el APK del release se instala y recorre las 8 HU sin fallos en Android 5.0 (API 21), en una versión media y en la más reciente. | Suite instrumentada + Kraken en API 21, 30 y 35 |
| **OBJ-9** | Observabilidad | Verificar que cada *crash*, ANR, petición a la API y acceso a disco o red en el hilo principal deja rastro diagnosticable en `logcat` en el build de depuración, y que el build de release no registra los cuerpos de las peticiones. | OBS-01 a OBS-03 ([§12](#12-análisis-de-desempeño)) |

## 4. Duración de la iteración y cronograma

Sprint 3 = **2 semanas** (semanas 7 y 8: del 16 al 29 de noviembre de 2026). Entrega final: domingo 29/11 a las 23:59.

| Semana | Actividad |
|---|---|
| S7 | Estrategia; HU06, HU07 y HU08 con sus unitarias, de componente, E2E Compose y Kraken; regresión completa; primera corrida de perfilamiento (DEV-3) |
| S8 (lunes a miércoles) | Revisión de accesibilidad (Accessibility Scanner y TalkBack) y corrección de hallazgos; pruebas de reconocimiento (aleatorias y sistemáticas) |
| S8 (jueves a sábado) | Perfilamiento de las 8 HU en 3 dispositivos físicos; regresión final en API 21 y en físico; registro de defectos como issues |
| S8 (domingo) | Resultados, perfilamiento y accesibilidad en la wiki; release en `main` con el APK |

## 5. Presupuesto de pruebas

### 5.1 Recursos humanos

| Integrante | Rol en pruebas | Dedicación |
|---|---|---|
| Jesús Enrique Quesada Díaz | Regresión de HU01; pruebas de reconocimiento aleatorias (Monkey); perfilamiento en su dispositivo | 5 h/semana |
| Jhon Edman Linares Rivera | Pruebas de HU06; infraestructura E2E (`FakeBackendRule`); perfilamiento en DEV-3; revisión de accesibilidad con TalkBack | 5 h/semana |
| Nicolas Zambrano Madero | Estrategia; exploración sistemática; perfilamiento en DEV-1; reporte en la wiki | 5 h/semana |
| Juan Martin Santos Ayala | Pruebas de HU07 y HU08; Accessibility Scanner; compatibilidad API 21; APK del release | 5 h/semana |

Total: 4 personas × 5 h × 2 semanas = **40 horas-persona**.

### 5.2 Recursos computacionales

| Recurso | Uso |
|---|---|
| 4 portátiles con Android Studio y JDK 17 | Unitarias, instrumentadas, Lint y Profiler |
| Emuladores AVD API 21, 30 y 35 | Compatibilidad, E2E y exploración sistemática |
| **3 dispositivos físicos distintos** (ver [Perfilamiento](SP02‐Perfilamiento#1-dispositivos)) | Perfilamiento; ejecución oficial de E2E, Kraken y Monkey; Accessibility Scanner y TalkBack |
| BackVynils en Docker (local) | Backend real con datos semilla |
| Node 20, Kraken y Appium | Escenarios Gherkin y perfilamiento |
| Accessibility Scanner (Google Play) y TalkBack | Revisión de accesibilidad |

### 5.3 Recursos económicos
**USD 0.** Las herramientas son gratuitas o de código abierto: Profiler, Lint y Monkey vienen con el SDK de Android, y Accessibility Scanner es gratuito. Firebase Test Lab (plan Spark, con Robo test) es opcional para ampliar la cobertura de dispositivos.

## 6. TNT: técnicas, niveles y tipos de prueba

| Nivel | Tipo | Técnica | Objetivo | Herramienta · ubicación |
|---|---|---|---|---|
| Unidad | Funcional | Unitarias con *fakes* y dispatcher inyectado | OBJ-1 a OBJ-4 | JUnit 4 + kotlinx-coroutines-test · `app/src/test` |
| Unidad | Funcional (validación) | Particiones de equivalencia y valores límite del formulario: URL, fecha futura, enum de género y sello, 500 caracteres, duración mm:ss con segundos 00–59 | OBJ-3, OBJ-4 | `AlbumCreateViewModelTest`, `AddTrackViewModelTest` |
| Unidad | No funcional (ANR y memoria) | Cambio de dispatcher y caché (sprint 2), más la invalidación de la caché del catálogo al crear un álbum | OBJ-1, OBJ-3 | `AlbumRepositoryImplTest`, `RepositoryCacheTest` |
| Integración (componente) | Funcional | Cada `XxxContent` con un `UiState` fijo | OBJ-1 a OBJ-4 | Compose UI Test (sobre Espresso) · `app/src/androidTest/.../ui` |
| Sistema | Funcional (caja negra) | E2E sobre `MainActivity` contra BackVynils real (Dado / Cuando / Entonces) | OBJ-1 a OBJ-4 | Compose UI Test + Hilt · `e2e/…E2ETest` |
| Sistema | Robustez | E2E contra backend falso: 400, 404, 412, 500, sin conexión y vacío | OBJ-2 a OBJ-4 | `FakeBackendRule` · `e2e/…ErrorE2ETest` |
| Sistema (aceptación) | Funcional | Recorrido principal de cada HU en Gherkin sobre el APK | OBJ-1 a OBJ-4 | Kraken · `e2e/kraken/features` |
| Sistema | No funcional (desempeño) | Perfilamiento de cada HU: arranque, CPU, memoria, *frames*, red y ANR | OBJ-5 | `e2e/profiling` (Kraken + `adb`) y Android Studio Profiler en 3 dispositivos físicos ([sección 12](#12-análisis-de-desempeño)) |
| Sistema | **Reconocimiento aleatorio** | Eventos pseudoaleatorios (toques, gestos, teclas y navegación del sistema) con semillas fijas | OBJ-6 | `adb shell monkey` ([sección 13](#13-pruebas-de-reconocimiento)) |
| Sistema | **Reconocimiento por exploración sistemática** | Recorrido automático de la GUI que construye el grafo de estados y transiciones, y explora cada elemento interactivo | OBJ-6 | RIPuppet (alternativa: Firebase Robo test) |
| Sistema | Exploratoria manual | Sesiones con objetivo (*charters*) de 30 min sobre los formularios de HU07 y HU08 | OBJ-3, OBJ-4, OBJ-6 | Manual + `adb logcat` |
| Sistema | **No funcional (accesibilidad)** | Análisis automático de cada pantalla, recorrido con lector de pantalla y prueba con fuente y pantalla agrandadas | OBJ-7 | Accessibility Scanner, TalkBack y ajustes del sistema ([sección 14](#14-revisión-de-accesibilidad)) |
| Sistema | **No funcional (observabilidad)** | Revisión de los registros que deja cada corrida: búfer `crash` de `logcat`, ANR, log de OkHttp por petición y violaciones de `StrictMode`; comparación del log entre el APK de depuración y el de release | OBJ-9 | `e2e/profiling` (lee `logcat -b crash`, el log de OkHttp y `dumpsys`), `e2e/recognition/scripts/run_monkey.sh` y `adb logcat -s StrictMode` ([sección 12](#12-análisis-de-desempeño)) |
| Unidad | Estática | Lint estricto (Performance, UnusedResources, Overdraw, Accessibility) | OBJ-5, OBJ-7 | `./gradlew lint` |
| Sistema | Compatibilidad | Suite instrumentada y Kraken en API 21, 30 y 35 | OBJ-8 | AVD + dispositivos físicos |

**Pirámide:** sigue siendo ancha abajo. Las HU nuevas suman sobre todo unitarias de validación (rápidas y sin dispositivo). Arriba quedan las pruebas de sistema no guiadas por guion: reconocimiento, perfilamiento y accesibilidad.

```mermaid
flowchart TB
    REC["Reconnaissance · Monkey + systematic exploration · Accessibility review"]
    PERF["Profiling · 8 user stories × 3 physical devices"]
    E2E["E2E · Compose on MainActivity + Kraken"]
    UIT["UI component · XxxContent"]
    UNIT["Unit · JUnit (incl. form validation)"]
    REC --- PERF --- E2E --- UIT --- UNIT
```

## 7. Distribución de esfuerzo

| Actividad / técnica | Semana 7 | Semana 8 | Total | % |
|---|---:|---:|---:|---:|
| Estrategia y casos (Dado / Cuando / Entonces) | 3 | 0 | 3 | 7,5 % |
| Unitarias (incluye validación de formularios) | 5 | 1 | 6 | 15 % |
| UI de componente | 3 | 1 | 4 | 10 % |
| E2E Compose (backend real y falso) | 4 | 1 | 5 | 12,5 % |
| Kraken | 2 | 0 | 2 | 5 % |
| Regresión y compatibilidad (API 21) | 2 | 2 | 4 | 10 % |
| Perfilamiento (3 dispositivos) y análisis | 1 | 5 | 6 | 15 % |
| Reconocimiento (aleatorio y sistemático) | 0 | 4 | 4 | 10 % |
| Revisión de accesibilidad y correcciones | 0 | 4 | 4 | 10 % |
| Defectos y reporte | 0 | 2 | 2 | 5 % |
| **Total** | **20** | **20** | **40** | **100 %** |

Por funcionalidad:
- regresión HU01–HU05 y onboarding: 15 %;
- HU06: 15 %;
- HU07: 20 %;
- HU08: 10 %;
- desempeño: 15 %;
- reconocimiento: 10 %;
- accesibilidad: 15 %.

La observabilidad (OBJ-9) no tiene horas propias: sus casos se revisan con los registros que ya generan las corridas de perfilamiento y de reconocimiento.

## 8. Entorno y datos de prueba

### 8.1 Entorno

| Elemento | Valor |
|---|---|
| Backend real | BackVynils en Docker con datos semilla (`postgres:16` fijado con un *override*, ver la nota del sprint 2); `api.base.url` en `local.properties`; en teléfono físico, `adb reverse tcp:3000 tcp:3000` |
| Backend falso | `FakeBackendRule` (MockWebServer en `localhost` del dispositivo) |
| Emuladores | API 21 (Android 5.0), API 30 (Android 11) y API 35 (Android 15) |
| Dispositivos físicos | DEV-1 HONOR 400 Smart (Android 15, gama media), DEV-3 Motorola moto e20 (Android 11, gama baja) y un tercer teléfono físico por definir (ver [Perfilamiento › Dispositivos](SP02‐Perfilamiento#1-dispositivos)) |
| Preparación | Animaciones desactivadas para E2E y Kraken (`window_animation_scale`, `transition_animation_scale` y `animator_duration_scale` en 0); animaciones activas para el perfilamiento de *frames* y la revisión de accesibilidad |

### 8.2 Gestión de datos de prueba
HU07 y HU08 son las primeras HU que **crean datos** en el backend. Para que las pruebas sean repetibles:

| Grupo | Datos | Regla |
|---|---|---|
| Pruebas de lectura (HU01–HU06, ONB) | Datos semilla de BackVynils (álbumes 100–103, artistas 100 y 101, coleccionistas 100 y 101) | Se ubican por id (`album_item_100`, `artist_item_100`), no por nombre ni por posición, porque los nombres cambian entre backends (D-04) y la lista puede crecer con los álbumes que crean HU07 y HU08. |
| E2E Compose que escriben (HU07, HU08) | Álbum o track con nombre único `E2E <timestamp>` | Cada prueba verifica solo lo que creó, buscándolo por su nombre único; nunca cuenta elementos. |
| Kraken que escriben (K-HU07-01, K-HU08-01) | Nombre generado `$name_1` | El escenario busca `$$name_1` en el catálogo o en el tracklist. |
| Errores (400, 412, 500) | `FakeBackendRule` | No tocan el backend real. |
| Corrida oficial del release | Backend en datos semilla | `docker-compose down -v` y `up` antes de la corrida, porque BackVynils tiene `dropSchema: false` y reiniciar el contenedor no borra los datos creados. |
| Reconocimiento (Monkey y exploración) | Backend local desechable | Se ejecuta contra un backend que luego se reinicia con `down -v`, porque los eventos aleatorios pueden crear álbumes y tracks. |

## 9. Herramientas y comandos

```bash
./gradlew test                        # unitarias
./gradlew lint                        # análisis estático; reporte en app/build/reports/lint-results-debug.html
./gradlew connectedDebugAndroidTest   # componente y E2E (emulador o dispositivo conectado)
(cd e2e/kraken && npx kraken-node run)   # Kraken, con el APK de distributions/ instalado
e2e/profiling/run-profiling.sh despues   # perfilamiento de los escenarios P-*
adb shell monkey -p com.dev.wine.music.app -s <semilla> --throttle 300 --pct-syskeys 5 -v -v 1000   # reconocimiento aleatorio
```

## 10. Criterios de entrada y salida

**Entrada:**
- La HU está en `develop` por un PR revisado por otro integrante, abierto a más tardar el jueves (compromiso de la [retrospectiva del sprint 2](SP03‐Retrospectiva‐SP02)).
- El build compila y el backend responde en `/albums`.

**Salida (para el release del sprint 3):**
- 100 % de las pruebas automatizadas en verde, incluida toda la regresión de los sprints 1 y 2.
- La suite completa en verde también en el emulador API 21.
- Cada una de las 8 HU con al menos una prueba E2E Compose y un escenario Kraken.
- 0 ANR y 0 *crashes* en el perfilamiento de las 8 HU en los 3 dispositivos físicos y en las pruebas de reconocimiento.
- 0 hallazgos de Accessibility Scanner de severidad alta sin corregir. Los demás quedan como issues con la etiqueta `accessibility`.
- Lint sin errores con la configuración estricta.
- 0 defectos críticos o altos abiertos. Los demás quedan como issues con la etiqueta `bug`.

## 11. Casos E2E por HU

En la columna «Backend», **real** es BackVynils y **falso** es `FakeBackendRule`.

### HU01–HU05 y ONB · Regresión
Los casos E2E Compose y los escenarios Kraken de los sprints 1 y 2 se ejecutan sin cambios. Están definidos en [SP01 · Casos E2E por HU](SP01-Estrategia-de-pruebas#12-casos-e2e-por-hu) y [SP02 · Casos E2E por HU](SP02‐Estrategia‐de‐pruebas#11-casos-e2e-por-hu).

Con la corrección de D-07 se agrega un caso a HU02:

| ID | Caso | Dado / Cuando / Entonces | Backend | Archivo |
|---|---|---|---|---|
| E2E-HU02-09 | Abrir el intérprete | **Dado** el detalle del álbum semilla 100, **cuando** toco su intérprete (`album_performer_100`), **entonces** se abre el detalle del artista (HU04), y al volver atrás regreso al álbum | Real | `HU02AlbumDetailE2ETest`, `HU02-album-detail.feature` |

### HU06 · Detalle de coleccionista

| ID | Escenario | Dado / Cuando / Entonces | Backend | Prueba |
|---|---|---|---|---|
| E2E-HU06-01 | Ver el detalle | **Dado** la lista de coleccionistas, **cuando** abro un coleccionista semilla, **entonces** veo su contacto, sus artistas favoritos, su colección y sus comentarios | Real | `HU06CollectorDetailE2ETest.detailShowsContactFavoritesCollectionAndReviews` |
| E2E-HU06-02 | Abrir un artista favorito | **Dado** el detalle de un coleccionista, **cuando** toco un artista favorito, **entonces** se abre su detalle (HU04), y atrás vuelve al coleccionista | Real | `HU06CollectorDetailE2ETest.tappingAFavoriteOpensTheArtistDetailAndBackReturns` |
| E2E-HU06-03 | Abrir un álbum de la colección | **Dado** el detalle de un coleccionista, **cuando** toco un álbum de su colección, **entonces** se abre el detalle del álbum (HU02) | Real | `HU06CollectorDetailE2ETest.tappingAnAlbumOfTheCollectionOpensTheAlbumDetail` |
| E2E-HU06-04 | Volver a la lista | **Dado** el detalle de un coleccionista, **cuando** toco atrás, **entonces** vuelvo a la lista de coleccionistas | Real | `HU06CollectorDetailE2ETest.backFromTheDetailReturnsToTheCollectorList` |
| E2E-HU06-05 | Sin conexión y reintento | **Dado** que `/collectors/{id}` no responde, **entonces** veo «No hay conexión…», y «Reintentar» carga el detalle | Falso | `HU06CollectorDetailErrorE2ETest.networkErrorShowsTheNoConnectionMessageAndRetryLoadsTheCollector` |
| E2E-HU06-06 | Coleccionista no encontrado | **Dado** que `/collectors/{id}` responde 404, **entonces** veo «no encontrado» sin «Reintentar» | Falso | `HU06CollectorDetailErrorE2ETest.aMissingCollectorShowsNotFoundWithoutRetry` |
| E2E-HU06-07 | Comentario y colección completos | **Dado** un comentario y un álbum en la colección, **entonces** el comentario muestra el álbum del catálogo, y la colección muestra el precio y el estado | Falso | `HU06CollectorDetailErrorE2ETest.theReviewShowsTheAlbumFoundInTheCatalogAndTheCollectionItsPriceAndStatus` |
| E2E-HU06-08 | Secciones vacías | **Dado** un coleccionista sin favoritos, colección ni comentarios, **entonces** cada sección muestra su mensaje | Falso | `HU06CollectorDetailErrorE2ETest.aCollectorWithoutFavoritesCollectionOrReviewsShowsTheEmptySections` |

Kraken **K-HU06-01** (`HU06-collector-detail.feature`) recorre el camino principal como visitante: abrir un coleccionista, ver contacto, favoritos, colección y comentarios, y abrir un artista favorito.

### HU07 · Crear un álbum

| ID | Escenario | Dado / Cuando / Entonces | Backend | Prueba |
|---|---|---|---|---|
| E2E-HU07-01 | Botón deshabilitado | **Dado** el formulario como coleccionista, **cuando** falta un campo obligatorio, **entonces** «Crear álbum» sigue deshabilitado, y se habilita al completar el formulario | Real | `HU07AlbumCreateE2ETest.theButtonStaysDisabledUntilTheFormIsComplete` |
| E2E-HU07-02 | Crear y ver en el catálogo | **Dado** el formulario completo con un nombre único, **cuando** envío, **entonces** el álbum con ese nombre aparece en el catálogo | Real | `HU07AlbumCreateE2ETest.aCreatedAlbumAppearsInTheCatalog` |
| E2E-HU07-03 | «Ver álbum» | **Dado** la confirmación de creación, **cuando** toco «Ver álbum», **entonces** se abre su detalle, y atrás vuelve al catálogo | Real | `HU07AlbumCreateE2ETest.viewAlbumOpensTheNewAlbumAndBackReturnsToTheCatalog` |
| E2E-HU07-04 | Rechazo 400 y reintento | **Dado** que `POST /albums` responde 400, **entonces** veo el mensaje, los datos se conservan, y al reintentar se crea | Falso | `HU07AlbumCreateErrorE2ETest.aBadRequestShowsTheMessageKeepsTheDataAndRetryWorks` |
| E2E-HU07-05 | Rechazo 412 | **Dado** que `POST /albums` responde 412, **entonces** veo el motivo del rechazo | Falso | `HU07AlbumCreateErrorE2ETest.aPreconditionFailureShowsTheRejection` |
| E2E-HU07-06 | Error 500 | **Dado** que `POST /albums` responde 500, **entonces** veo el mensaje genérico y los datos se conservan | Falso | `HU07AlbumCreateErrorE2ETest.aServerErrorShowsTheGenericMessageAndKeepsTheData` |

Las validaciones campo por campo (URL, fecha futura, enum, contador, envío único y confirmación con tres opciones) se cubren en `AlbumCreateViewModelTest` (12 unitarias) y `AlbumCreateContentTest` (8 de componente).

Kraken **K-HU07-01** (`HU07-album-create.feature`) recorre: entrar como coleccionista → «Crear álbum» → llenar el formulario con un nombre generado → enviar → «Ver álbum» → ver el nombre en el detalle.

### HU08 · Asociar tracks a un álbum

| ID | Escenario | Dado / Cuando / Entonces | Backend | Prueba |
|---|---|---|---|---|
| E2E-HU08-01 | Agregar un track | **Dado** el detalle de un álbum como coleccionista, **cuando** agrego un track con nombre único y duración válida, **entonces** la hoja se cierra y el track aparece en el tracklist | Real | `HU08AddTrackE2ETest.anAddedTrackAppearsInTheTracklist` |
| E2E-HU08-02 | Cancelar | **Dado** la hoja con datos, **cuando** toco «Cancelar», **entonces** se cierra y el tracklist no cambia | Real | `HU08AddTrackE2ETest.cancelClosesTheSheetWithoutChanges` |
| E2E-HU08-03 | Error 500 y reintento | **Dado** que `POST /albums/{id}/tracks` responde 500, **entonces** los datos se conservan, y al reintentar el track aparece | Falso | `HU08AddTrackErrorE2ETest.aServerErrorKeepsTheDataAndRetryShowsTheNewTrack` |
| E2E-HU08-04 | Sin conexión | **Dado** que el servicio no responde, **entonces** veo «No hay conexión…» | Falso | `HU08AddTrackErrorE2ETest.noConnectionShowsTheMessage` |
| E2E-HU08-05 | Rechazo del servicio | **Dado** que el servicio rechaza el track, **entonces** veo su mensaje | Falso | `HU08AddTrackErrorE2ETest.aRejectionShowsItsMessage` |

Que el visitante no ve «Agregar track» se cubre en E2E-HU02-08 (sprint 2) y en `AlbumDetailContentTest`. La posición del nuevo track y la validación de mm:ss se cubren en `AddTrackContentTest` y `AddTrackViewModelTest`.

Kraken **K-HU08-01** (`HU08-add-track.feature`) recorre: entrar como coleccionista → abrir un álbum semilla por su id → «Agregar track» → nombre generado y duración → guardar → ver el track en el tracklist.

## 12. Análisis de desempeño

**Qué se mide.** Se usan las mismas métricas y umbrales del sprint 2 ([SP02 · Estrategia › Análisis de desempeño](SP02‐Estrategia‐de‐pruebas#12-análisis-de-desempeño)), ahora para las 8 HU y el onboarding:
- tiempo hasta ver cada pantalla;
- CPU (pico y promedio);
- memoria (PSS y heap) al inicio y al final del recorrido;
- *frames* lentos y congelados;
- peticiones de red (la caché evita repetirlas);
- ANR (debe ser 0).

**Escenarios nuevos:**

| ID | Recorrido | Punto de atención |
|---|---|---|
| P-HU06 | Abrir un coleccionista, recorrer sus secciones, abrir un artista favorito y volver a abrir el coleccionista | La segunda apertura no repite la petición (caché); la imagen del artista no hace crecer la memoria nativa |
| P-HU07 | Como coleccionista, abrir el formulario, crear un álbum y abrirlo | La vista previa de la portada no bloquea el hilo principal; el catálogo se recarga una sola vez tras crear |
| P-HU08 | Como coleccionista, abrir un álbum, agregar un track y verlo en el tracklist | Solo se recarga el detalle del álbum afectado |

**Cómo se mide.** En cada dispositivo, la suite automatizada `e2e/profiling` (Kraken + `adb`) ejecuta 3 veces el mismo recorrido por HU y reporta la mediana. Se usa el mismo build (el APK del release) en los 3 teléfonos para poder compararlos. El Profiler de Android Studio (*System Trace*, asignaciones) complementa los casos con *jank* (hallazgo H-2 del sprint 2).

**En qué dispositivos.** 3 teléfonos físicos de gamas y versiones de Android distintas (fragmentación): DEV-1 HONOR 400 Smart (Android 15, gama media), DEV-3 Motorola moto e20 (Android 11, gama baja) y un tercer teléfono físico por definir.

**Cómo se reporta.** Tablas por HU y dispositivo, capturas y conclusiones en [SP03 · Perfilamiento](SP03‐Perfilamiento), con los datos crudos en `e2e/profiling/results/`. Cualquier ANR, fuga o *jank* se registra como issue `bug` con la etiqueta `performance`.

**Observabilidad (OBJ-9).** Las mediciones de desempeño y las corridas de reconocimiento solo sirven si cada fallo deja un rastro que permita diagnosticarlo. La app expone tres señales en el build de depuración: `StrictMode` (en `WineMusicApp`) registra con la etiqueta `StrictMode` los accesos a disco o red en el hilo principal y los recursos sin cerrar; `HttpLoggingInterceptor` (en `NetworkModule`) registra cada petición y respuesta de la API con su código, y queda en `NONE` en release; y el sistema guarda los *crashes* y ANR en `logcat -b crash` y en los registros de ANR.

| ID | Qué verifica | Cómo | Criterio |
|---|---|---|---|
| OBS-01 | Que cada *crash* o ANR deja traza | Al final de cada escenario de `e2e/profiling` y de cada semilla de Monkey (REC-01 y REC-02) se guardan `logcat -b crash` y los ANR de la app | 0 *crashes* y 0 ANR; si aparece uno, su traza basta para abrir el issue con la pila y los pasos |
| OBS-02 | Que no hay trabajo de disco o red en el hilo principal | `adb logcat -s StrictMode` durante los recorridos P-HU01 a P-HU08 y P-ONB con el APK de depuración | 0 violaciones de `StrictMode` atribuibles a la app |
| OBS-03 | Que las peticiones a la API se pueden rastrear sin exponer datos en producción | El log de OkHttp que `e2e/profiling` ya usa para contar peticiones, comparado con el mismo recorrido sobre el APK de release | Depuración: cada petición tiene su línea con método, URL y código. Release: ninguna línea de OkHttp |

## 13. Pruebas de reconocimiento

Las pruebas de reconocimiento exploran la app **sin guion previo**, para encontrar fallos que las pruebas guiadas no cubren: *crashes*, ANR, pantallas a las que no se llega y estados inconsistentes.

### 13.1 Reconocimiento aleatorio (Monkey)

| ID | Configuración | Dispositivo | Qué se busca |
|---|---|---|---|
| REC-01 | `adb shell monkey -p com.dev.wine.music.app -s <semilla> --throttle 300 --pct-syskeys 5 -v -v 1000`, con 3 semillas fijas (por ejemplo 11, 22 y 33) | 1 dispositivo físico y el emulador API 21 | *Crashes* (`// CRASH`), ANR (`// NOT RESPONDING`) y excepciones en `adb logcat` |
| REC-02 | Igual que REC-01, con 5.000 eventos y la conexión apagada a mitad de la corrida (`adb shell svc wifi disable`) | 1 dispositivo físico | Que los estados de error se muestran sin cerrar la app |

- **Semillas fijas:** cada corrida se repite con la misma semilla para reproducir cualquier fallo.
- **`--throttle 300`:** deja tiempo a la app para responder entre eventos.
- **`--pct-syskeys 5`:** limita los botones del sistema para que Monkey no salga de la app todo el tiempo.

**Reporte:** semilla, eventos ejecutados, *crashes* y ANR, y el fragmento de `logcat` de cada fallo.

### 13.2 Reconocimiento por exploración sistemática

| ID | Herramienta | Configuración | Qué se busca |
|---|---|---|---|
| REC-03 | RIPuppet (alternativa: Firebase Test Lab · Robo test) | Exploración de la GUI desde la selección de perfil, en los dos perfiles (visitante y coleccionista), con un tiempo máximo de 15 min por perfil | Grafo de estados y transiciones; pantallas alcanzadas frente a las 10 pantallas de la app; *crashes* y errores |

La exploración sistemática recorre de forma ordenada cada elemento interactivo de cada pantalla y registra el estado resultante. El grafo se compara con el mapa de navegación de la app (HU01–HU08 y onboarding) para verificar que todas las pantallas son alcanzables y que no hay transiciones inesperadas.

**Reporte:** el grafo de estados, las pantallas alcanzadas, las capturas y los fallos encontrados.

Los fallos de las dos técnicas se registran como issues con la etiqueta `bug`, la semilla o los pasos para reproducirlos y la evidencia.

## 14. Revisión de accesibilidad

**Pantallas en alcance (10):**
1. Selección de perfil
2. «¿Quién eres?»
3. Catálogo de álbumes
4. Detalle de álbum
5. Hoja «Agregar track»
6. Formulario «Crear álbum»
7. Lista de artistas
8. Detalle de artista
9. Lista de coleccionistas
10. Detalle de coleccionista

| ID | Técnica | Qué verifica | Herramienta | Criterio |
|---|---|---|---|---|
| A11Y-01 | Análisis automático por pantalla | Etiquetas de contenido (`contentDescription`) en imágenes y botones de ícono; áreas táctiles de al menos 48 × 48 dp; contraste de texto (4,5:1) y de imágenes (3:1); elementos duplicados o sin etiqueta | **Accessibility Scanner** en un dispositivo físico, en los perfiles visitante y coleccionista | 0 hallazgos sin justificar; las portadas e imágenes de artistas o coleccionistas con descripción; los íconos decorativos junto a un texto, sin ella |
| A11Y-02 | Recorrido con lector de pantalla | Que el recorrido principal de cada HU se completa solo con TalkBack: orden de lectura lógico, encabezados, estados de los filtros, errores del formulario anunciados y botones con nombre | **TalkBack** | Las 8 HU y el onboarding se completan sin ayuda visual |
| A11Y-03 | Texto y pantalla agrandados | Que no se corta ni se superpone texto con la fuente al máximo (hasta 200 % en Android 14+) y el tamaño de pantalla más grande | Ajustes del sistema | Sin texto cortado ni controles inalcanzables |
| A11Y-04 | Análisis estático | Reglas de accesibilidad de Lint y revisión de código: texto en `sp`, `semantics` en componentes propios, `Role` en elementos clicables | `./gradlew lint` y revisión de PR | 0 errores de Lint de accesibilidad |

**Reporte:** la página de accesibilidad del sprint 3 de la wiki tiene una tabla por pantalla con los hallazgos de Accessibility Scanner (captura, regla, severidad y corrección) y el resultado de TalkBack y del texto agrandado. Cada hallazgo no corregido se registra como issue con la etiqueta `accessibility`. Después de las correcciones, el análisis se repite para comparar antes y después.

## 15. Inventario de pruebas

### Unitarias (`app/src/test`) · 174 pruebas

| ID | Alcance | Qué verifica | Pruebas | Archivo |
|---|---|---|---|---|
| U-01 a U-23 | HU01–HU05, ONB y desempeño | Las de los sprints 1 y 2 | 124 | Ver [inventario del sprint 2](SP02‐Estrategia‐de‐pruebas#13-inventario-de-pruebas) |
| U-24 | HU06 | Detalle de coleccionista: favoritos, colección, comentarios con su álbum; error y 404 | 5 + 4 | `GetCollectorDetailUseCaseTest`, `CollectorDetailViewModelTest` (y casos nuevos en `CollectorRepositoryImplTest`) |
| U-25 | HU07 | Validación del formulario (obligatorios, URL, fecha no futura, enum, 500 caracteres), envío único, errores 400/412/500 que conservan los datos y confirmación | 12 + 1 | `AlbumCreateViewModelTest`, `CreateAlbumUseCaseTest` (y casos nuevos en `AlbumRepositoryImplTest`) |
| U-26 | HU08 | Duración mm:ss (segundos 00–59), posición del nuevo track, botón deshabilitado, error que conserva los datos | 9 + 1 | `AddTrackViewModelTest`, `AddTrackUseCaseTest` |
| U-27 | D-13 (accesibilidad) | El interceptor de imágenes agrega el `User-Agent` que exige Wikimedia, sin tocar otras peticiones | 4 | `ImageRequestInterceptorTest` ([#62](https://github.com/jhon0520/Andes-Vynils-App/pull/62)) |

### UI de componente (`app/src/androidTest/.../ui`) · 92 pruebas

| ID | HU | Pruebas | Archivo |
|---|---|---|---|
| C-01 a C-06 | HU01–HU05, ONB | 54 + 2 | Las del sprint 2, más dos casos de D-07 en `ui/album/AlbumDetailContentTest`: tocar un intérprete abre ese artista y, con varios intérpretes, cada uno es su propio enlace |
| C-07 | HU06 | 9 | `ui/collector/CollectorDetailContentTest` |
| C-08 | HU07 | 8 | `ui/album/AlbumCreateContentTest` |
| C-09 | HU08 | 6 | `ui/album/AddTrackContentTest` |
| C-10 | D-14 a D-17 (texto al 200 %) | 7 | Casos con `PhoneWithFontScale` (360 × 640 dp, fuente al 200 %) en `ui/onboarding/CollectorPickerContentTest`, `ui/album/AlbumListContentTest` y `ui/album/AddTrackContentTest` ([#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65)) |
| C-11 | D-18 a D-20 (TalkBack) | 6 | `ui/a11y/TalkBackFeedbackTest` ([#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67)) |

### E2E Compose (`app/src/androidTest/.../e2e`) · 63 pruebas

| ID | HU | Casos | Pruebas | Archivo |
|---|---|---|---|---|
| E-01 a E-13 | HU01–HU05, ONB | Regresión de los sprints 1 y 2, más E2E-HU02-09 | 43 + 1 | Las del sprint 2; E2E-HU02-09 en `HU02AlbumDetailE2ETest` |
| E-14 | HU06 | E2E-HU06-01 a 04 | 4 | `HU06CollectorDetailE2ETest` |
| E-15 | HU06 | E2E-HU06-05 a 08 | 4 | `HU06CollectorDetailErrorE2ETest` |
| E-16 | HU07 | E2E-HU07-01 a 03 | 3 | `HU07AlbumCreateE2ETest` |
| E-17 | HU07 | E2E-HU07-04 a 06 | 3 | `HU07AlbumCreateErrorE2ETest` |
| E-18 | HU08 | E2E-HU08-01 y 02 | 2 | `HU08AddTrackE2ETest` |
| E-19 | HU08 | E2E-HU08-03 a 05 | 3 | `HU08AddTrackErrorE2ETest` |

### Auditoría de accesibilidad (`app/src/androidTest/.../a11y`) · 2 pruebas

| ID | Alcance | Pruebas | Archivo |
|---|---|---|---|
| A-01 | Las 10 pantallas de A11Y-01, con ATF 4.1.1 | 2 | `a11y/AccessibilityAuditE2ETest` ([#62](https://github.com/jhon0520/Andes-Vynils-App/pull/62)) |

Las instrumentadas suman 158 con `ExampleInstrumentedTest` (`develop` @ `a02b09a`, 22/11/2026).

### E2E Kraken (`e2e/kraken/features`) · 12 escenarios

| ID | HU | Archivo |
|---|---|---|
| K-HU01-01, K-HU01-02, K-HU02-01, K-HU02-02, K-HU03-01, K-HU04-01, K-HU05-01, K-ONB-01, K-ONB-02 | HU01–HU05, ONB | Los del sprint 2 |
| K-HU06-01 | HU06 | `HU06-collector-detail.feature` |
| K-HU07-01 | HU07 | `HU07-album-create.feature` |
| K-HU08-01 | HU08 | `HU08-add-track.feature` |

K-HU02-01 (`HU02-album-detail.feature`) suma el paso de D-07: toca el intérprete, ve el detalle del artista y vuelve al álbum.

### Perfilamiento (`e2e/profiling/features`) · 9 escenarios
P-ONB y P-HU01 a P-HU08.

### Reconocimiento y accesibilidad (manuales o semiautomáticas)
REC-01 a REC-03 ([sección 13](#13-pruebas-de-reconocimiento)) y A11Y-01 a A11Y-04 ([sección 14](#14-revisión-de-accesibilidad)).

## 16. Resultados de ejecución y defectos

**Resultados**

| Fecha | Dispositivo | API | Suite | Total | Pasaron | Fallaron | Reporte |
|---|---|---|---|---|---|---|---|
| 21/11/2026 | JVM local | — | Unitarias | 170 | 170 | 0 | `app/build/reports/tests/testDebugUnitTest/index.html` |
| 21/11/2026 | JVM local | — | Lint (configuración estricta) | — | 0 errores | — | `app/build/reports/lint-results-debug.html` |
| 21/11/2026 | HONOR 400 Smart LGN-NX3 (físico) | 35 (Android 15) | UI de componente + E2E Compose | 140 | 140 | 0 | `app/build/reports/androidTests/connected/debug/index.html` |
| 21/11/2026 | HONOR 400 Smart LGN-NX3 (físico) | 35 (Android 15) | Kraken | 12 escenarios | 12 | 0 | `e2e/kraken/reports/<id>/index.html` |
| 21/11/2026 | Emulador Lollipop | 21 (Android 5.0) | UI de componente + E2E Compose, hasta HU08 | 140 | 140 | 0 | `am instrument -r` |
| 21/11/2026 | Emulador Lollipop | 21 (Android 5.0) | Kraken, hasta HU08 | 12 escenarios | 12 | 0 | `e2e/kraken/reports/<id>/index.html` |
| 21/11/2026 | Motorola moto e20 (físico, DEV-3) | 30 (Android 11) | Perfilamiento P-ONB y P-HU01 a P-HU08 (3 corridas cada uno) | 9 escenarios | 9 | 0 (0 ANR) | `e2e/profiling/results/despues/moto-e20/` · [SP03 · Perfilamiento](SP03‐Perfilamiento) |
| 21/11/2026 | Motorola moto e20 (físico), BackVynils local | 30 (Android 11) | Corrección de D-07: `AlbumDetailContentTest`, `HU02AlbumDetailE2ETest` y `HU04ArtistDetailE2ETest` | 25 | 25 | 0 | `app/build/reports/androidTests/connected/debug/index.html` |
| 21/11/2026 | Motorola moto e20 (físico), BackVynils local | 30 (Android 11) | Kraken, con K-HU02-01 actualizado | 12 escenarios | 12 | 0 | `e2e/kraken/reports/<id>/index.html` |
| 21/11/2026 | Emulador Pixel 3a (DEV-2, información adicional), BackVynils local | 30 (Android 11) | Perfilamiento P-ONB y P-HU01 a P-HU08 (3 corridas cada uno), `develop` @ `5b24d2d` | 9 escenarios | 9 | 0 (0 ANR) | `e2e/profiling/results/despues/Android-SDK-built-for-x86/` · [SP03 · Perfilamiento](SP03‐Perfilamiento) |
| 21/11/2026 | Emulador Pixel (DEV-4, información adicional), BackVynils local | 26 (Android 8.0) | Perfilamiento P-ONB y P-HU01 a P-HU08 (3 corridas cada uno), `develop` @ `5b24d2d` | 9 escenarios | 9 | 0 (0 ANR). Las fallas de la suite en Android 8 se corrigieron y se repitieron esas corridas (H-8) | `e2e/profiling/results/despues/Android-SDK-built-for-x86-API26/` · [SP03 · Perfilamiento](SP03‐Perfilamiento) |
| 21/11/2026 | Motorola moto e20 (físico), BackVynils local | 30 (Android 11) | Kraken: K-HU03-01 de nuevo, con el paso de *scroll* del PR #51 | 1 escenario (19 pasos) | 1 | 0 | `e2e/kraken/reports/<id>/index.html` |
| 23/11/2026 | HONOR 400 Smart (físico, DEV-1), BackVynils local | 35 (Android 15) | Perfilamiento P-ONB y P-HU01 a P-HU08 (3 corridas cada uno), `develop` @ `a02b09a` | 9 escenarios | 9 | 0 (0 ANR). En la primera ronda P-HU06 a P-HU08 fallaron por el estado del teléfono, no por la app (H-9) | `e2e/profiling/results/despues/LGN-NX3/` · [SP03 · Perfilamiento](SP03‐Perfilamiento) |
| 21/11/2026 | Emulador Pixel, BackVynils local | 36 (Android 16) | Reconocimiento aleatorio (REC-01): `monkey` con semillas 1101, 2202 y 3303, 3 000 eventos cada una | 9 000 eventos | 3 de 3 corridas completas | 0 cierres, 0 ANR | `e2e/recognition/results/random/` · [SP03 · Pruebas de reconocimiento](SP03‐Pruebas‐de‐reconocimiento) |
| 21/11/2026 | Emulador Pixel, BackVynils local | 36 (Android 16) | Exploración sistemática (REC-03) con `e2e/recognition/explore.py`, en lugar de RIPuppet | 200 acciones | 40 pantallas | 0 cierres, 0 ANR | `e2e/recognition/results/systematic/emulator/` |
| 21/11/2026 | Motorola moto g13 (físico, DEV-5), BackVynils local | 34 (Android 14) | Exploración sistemática (REC-03) con `explore.py` | 200 acciones | 38 pantallas | 0 cierres, 0 ANR | `e2e/recognition/results/systematic/moto-g13/` |
| 21/11/2026 | Motorola moto g13 (físico, DEV-5), BackVynils local | 34 (Android 14) | Accesibilidad (A11Y-01): Accessibility Scanner en las 10 pantallas | 11 sugerencias | 11 justificadas | 0 sin justificar | [SP03 · Accesibilidad](SP03‐Accesibilidad) |
| 21/11/2026 | Emulador Pixel, BackVynils local | 36 (Android 16) | Accesibilidad (A11Y-01): `AccessibilityAuditE2ETest` (ATF 4.1.1) en las 10 pantallas | 10 pantallas | 0 errores, 1 advertencia justificada | 0 | [SP03 · Accesibilidad](SP03‐Accesibilidad) |
| 21/11/2026 | JVM local y revisión de código | — | Accesibilidad (A11Y-04): Lint estricto y revisión de `sp`, `semantics`, `heading()` y `Role` | — | 0 errores de Lint | — | [SP03 · Accesibilidad › Buenas prácticas](SP03‐Accesibilidad#5-buenas-prácticas-revisadas-en-el-código) · [SP03 · Micro-optimizaciones](SP03‐Micro‐optimizaciones) |
| 21/11/2026 | Motorola moto e20 (físico, DEV-3), BackVynils local | 30 (Android 11) | Reconocimiento aleatorio (REC-01): `monkey` con semillas 1101, 2202 y 3303, 3 000 eventos cada una | 9 000 eventos | 3 de 3 corridas completas | 0 cierres, 0 ANR | `e2e/recognition/results/random/monkey-moto-e20-*` · [SP03 · Pruebas de reconocimiento](SP03‐Pruebas‐de‐reconocimiento) |
| 21/11/2026 | Emulador Pixel, BackVynils local | 21 (Android 5.0) | Reconocimiento aleatorio (REC-01): `monkey` con semillas 1101, 2202 y 3303, 3 000 eventos cada una | 9 000 eventos | 3 de 3 corridas completas | 0 cierres, 0 ANR | `e2e/recognition/results/random/monkey-emulator-api21-*` |
| 21/11/2026 | Motorola moto e20 (físico, DEV-3), BackVynils en la red local | 30 (Android 11) | Reconocimiento sin red (REC-02): `monkey` de 5 000 eventos, wifi apagado a los 3 min, semillas 1101, 2202 y 3303 | 15 000 eventos | 3 de 3 corridas completas | 0 cierres, 0 ANR; 36 peticiones fallidas, todas manejadas (estado de error o caché) | `e2e/recognition/results/random/monkey-moto-e20-wifi-off-*` · [SP03 · Pruebas de reconocimiento › REC-02](SP03‐Pruebas‐de‐reconocimiento#rec-02-monkey-con-la-conexión-apagada-a-mitad-de-la-corrida) |
| 21/11/2026 | Motorola moto e20 (físico, DEV-3), BackVynils local | 30 (Android 11) | Accesibilidad (A11Y-03): fuente al 130 % (máximo de Android 11) y pantalla «más grande», recorrido con `explore.py` | 25 pantallas | 25 usables | 2 defectos (D-15, D-16) | `e2e/recognition/results/a11y-large-text/moto-e20-font130/` · [SP03 · Accesibilidad › A11Y-03](SP03‐Accesibilidad#6-texto-y-pantalla-agrandados-a11y-03) |
| 21/11/2026 | Emulador Pixel 3a, BackVynils local | 30 (Android 11) | Accesibilidad (A11Y-03): fuente al 200 % y pantalla «más grande», `explore.py` y flujo del coleccionista a mano | 26 pantallas | 8 HU y onboarding completables | 4 defectos (D-14 a D-17) | `e2e/recognition/results/a11y-large-text/emulator-api30-font200/` |
| 22/11/2026 | Motorola moto e20 (físico), BackVynils local | 30 (Android 11) | Corrección de D-14 a D-17 ([#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65)): suite completa de UI de componente + E2E Compose, con 7 pruebas nuevas de texto grande | 152 | 152 | 0 | `app/build/reports/androidTests/connected/debug/index.html` |
| 22/11/2026 | Emulador Pixel, BackVynils local | 21 (Android 5.0) | Corrección de D-14 a D-17: `CollectorPickerContentTest`, `AlbumListContentTest`, `AddTrackContentTest` y E2E de onboarding y HU01 | 41 | 41 | 0 | `am instrument -r` |
| 22/11/2026 | Motorola moto e20 (físico, DEV-3), BackVynils local | 30 (Android 11) | Accesibilidad (A11Y-02): recorrido de ONB y HU01–HU08 solo con TalkBack 17.1, manejado con sus atajos de teclado desde un teclado virtual | 9 recorridos (367 pasos) | 9 completados | 3 defectos (D-18 a D-20) | `e2e/a11y/talkback/transcript-moto-e20.txt` · [SP03 · Accesibilidad › A11Y-02](SP03‐Accesibilidad#7-recorrido-con-talkback-a11y-02) |
| 22/11/2026 | Motorola moto e20 (físico), BackVynils local | 30 (Android 11) | Corrección de D-18 a D-20 ([#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67)): suite completa de UI de componente + E2E Compose, con 6 pruebas nuevas en `TalkBackFeedbackTest`, y verificación con TalkBack | 158 + 4 recorridos | 157 + 4 (la falla, `HU07AlbumCreateErrorE2ETest`, es la intermitencia conocida del clic en «Crear álbum»: sola pasa 14/14 dos veces) | 0 nuevos | `app/build/reports/androidTests/connected/debug/index.html` · `e2e/a11y/talkback/transcript-moto-e20-fixes.txt` |
| 22/11/2026 | JVM local | — | Unitarias, `develop` @ `a02b09a` (con #62 a #68) | 174 | 174 | 0 | `app/build/reports/tests/testDebugUnitTest/index.html` |

**Defectos**

| ID | Severidad | Casos afectados | Descripción | Estado |
|---|---|---|---|---|
| D-03 | Media | — | Algunas portadas e imágenes de artistas no cargan | Cerrado: [#30](https://github.com/jhon0520/Andes-Vynils-App/issues/30) |
| D-07 | Baja | HU02 | El intérprete del detalle del álbum no abría el detalle del artista (HU04) | Corregido en [`1d63515`](https://github.com/jhon0520/Andes-Vynils-App/commit/1d63515) (rama `feature/hu02-interprete-artista`): cada intérprete es un enlace a su detalle. Lo cubren `AlbumDetailContentTest`, E2E-HU02-09 y K-HU02-01 |
| D-08 a D-13 | — | HU01–HU08, ONB | Seis defectos del análisis de accesibilidad, issues [#54](https://github.com/jhon0520/Andes-Vynils-App/issues/54) a [#59](https://github.com/jhon0520/Andes-Vynils-App/issues/59): contraste, imágenes sin descripción, títulos que no eran encabezados, área táctil menor a 48 dp, etiquetas repetidas y la foto de Wikimedia que no cargaba. Detalle en [SP03 · Accesibilidad › Hallazgos](SP03‐Accesibilidad#3-hallazgos-y-defectos) | Corregidos en el PR [#62](https://github.com/jhon0520/Andes-Vynils-App/pull/62) |
| — | — | — | Reconocimiento (REC-01 a REC-03): no apareció ningún defecto nuevo | — |
| D-14 | Alta | A11Y-03 · ONB | Con fuente al 200 %, la lista de «¿Quién eres?» queda en 19 dp y no se ve a quién se elige | Corregido en [#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65); sin issue |
| D-15 a D-17 | Baja | A11Y-03 · HU01, HU03, HU06, HU07, HU08, ONB | Palabras partidas en etiquetas y botones, «Crear álbum» tapa tarjetas y poco espacio para la lista del catálogo con fuente grande. Ver [SP03 · Accesibilidad › Hallazgos](SP03‐Accesibilidad#3-hallazgos-y-defectos) | Corregidos en [#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65); sin issue |
| D-18 | Media | A11Y-02 · HU01, HU05, HU07, HU08 | TalkBack no anuncia los cambios de estado (resultados al filtrar o buscar, track guardado, «Revisa N campos.»). Ver [SP03 · Accesibilidad › A11Y-02](SP03‐Accesibilidad#7-recorrido-con-talkback-a11y-02) | Corregido en [#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67); sin issue |
| D-19, D-20 | Baja | A11Y-02 · HU02, HU06, HU07 | Intérprete y «Leer más» sin rol; lecturas fragmentadas o repetidas | Corregido en [#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67); sin issue |
| H-5, H-6 | — | HU06, HU07 | Hallazgos del perfilamiento: el detalle de coleccionista no usa caché (H-5) y el formulario de HU07 tiene 55 % de *jank* en el moto e20 (H-6). Ver [SP03 · Perfilamiento › Hallazgos](SP03‐Perfilamiento) | _Pendiente_: sin issue |
