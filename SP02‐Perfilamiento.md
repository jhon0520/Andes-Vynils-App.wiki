# SP02 · Perfilamiento de la app

**Wine Music (Vinilos)** · Equipo 10 · Sprint 2

Este reporte muestra cuántos recursos consume la app en las HU de las iteraciones 1 y 2 (HU01–HU05) y en el onboarding, medidos en **3 dispositivos físicos distintos**. La metodología y los umbrales están en [SP02 · Estrategia de pruebas › Análisis de desempeño](SP02‐Estrategia‐de‐pruebas#12-análisis-de-desempeño).

> **Estado (14/11/2026):** DEV-1 tiene los resultados de los builds «antes» y «después», con 3 corridas por escenario. Falta:
> - volver a medir las peticiones a la API de P-HU02 y P-HU03 con el proxy (ver H-4; P-HU05 ya se midió así);
> - las columnas DEV-2 y DEV-3, que llena cada compañero en su teléfono con el mismo script.
>
> DEV-2 se midió por ahora en un **emulador**, como información adicional, en dos corridas: antes y después de integrar HU05 (`develop` @ `97a9227`). Sus resultados están en [Información adicional · DEV-2 (emulador)](#información-adicional--dev-2-emulador) y no se mezclan con las tablas de DEV-1 porque el método y el build son distintos. Las columnas DEV-2 de las tablas por HU siguen pendientes de un teléfono físico.
>
> DEV-3 (Motorola moto e20, gama baja) se midió el 21/11/2026, también como información adicional, con `develop` @ `a5a1605` (HU01–HU06 integradas, más HU07 y HU08) y los escenarios nuevos P-HU06, P-HU07 y P-HU08. Sus resultados están en [Información adicional · DEV-3 (Motorola moto e20)](#información-adicional--dev-3-motorola-moto-e20). No se copian a las columnas DEV-3 de las tablas por HU porque el build es otro.
>
> Las celdas _TODO_ marcan esos datos.

## Contenido

1. [Dispositivos](#1-dispositivos)
2. [Escenarios](#2-escenarios)
3. [Cómo se tomaron las medidas](#3-cómo-se-tomaron-las-medidas)
4. [Resultados por HU](#4-resultados-por-hu)
5. [Antes y después de las optimizaciones](#5-antes-y-después-de-las-optimizaciones)
6. [Hallazgos y defectos](#6-hallazgos-y-defectos)
7. [Conclusiones](#7-conclusiones)

## 1. Dispositivos

| ID | Dispositivo | Android (API) | RAM | CPU | Pantalla | Gama | Responsable |
|---|---|---|---|---|---|---|---|
| DEV-1 | HONOR 400 Smart (LGN-NX3) | 15 (API 35) | 5,4 GB visibles para el sistema | Qualcomm SM6375 (Snapdragon 695), 8 núcleos, hasta 2,3 GHz | 720 × 1610, 320 dpi | Media | Nicolas Zambrano Madero |
| DEV-2 | AVD Pixel 3a (`Pixel_3a_API_30_x86`, «Android SDK built for x86») en Android Emulator, GPU del host | 11 (API 30) | 1,5 GB asignados (1,9 GB visibles) | x86, 6 núcleos virtuales sobre Intel Core i7-8850H 2,6 GHz | 1080 × 2220, 440 dpi | Emulador | Jhon Linares |
| DEV-3 | Motorola moto e20 (información adicional, sprint 3) | 11 (API 30) | 2 GB (1,8 GB visibles para el sistema) | Unisoc T606 (`ums9230`), 8 núcleos, hasta 1,6 GHz | 720 × 1600, 280 dpi | Baja | Jhon Linares |

Usamos gamas y versiones de Android distintas para observar la **fragmentación**: un problema que en un teléfono de gama alta pasa desapercibido, en uno de gama baja se nota como *jank* o ANR. El script escribe los datos de esta tabla en `e2e/profiling/results/<build>/<modelo>/device.json`.

## 2. Escenarios

Los recorridos están automatizados con Kraken en `e2e/profiling/features/` y se ejecutan igual en todos los dispositivos. El backend es BackVynils local con los datos semilla (`adb reverse tcp:3000`).

| ID | HU | Recorrido |
|---|---|---|
| P-ONB | Onboarding | 5 arranques en frío (`am start -S -W`) → «Coleccionista» → buscar «monsalve» → seleccionar → Continuar hasta el catálogo |
| P-HU01 | Catálogo | Entrar como visitante hasta ver el catálogo → esperar las portadas → 8 deslizamientos hasta el final → buscar «ruben» → filtrar «Salsa» → limpiar la búsqueda → «Todos» |
| P-HU02 | Detalle de álbum | Buscar «ruben» → abrir «Buscando América» → «Leer más» → volver → **abrirlo de nuevo** (prueba la caché) |
| P-HU03 | Artistas | Abrir la pestaña Artistas → «Bandas» → «Músicos» → «Todos» → ir a Álbumes → **regresar a Artistas** (prueba la caché) |
| P-HU04 | Detalle de artista | Abrir a Rubén Blades → abrir uno de sus álbumes → volver → filtrar «Bandas» → abrir una banda |
| P-HU05 | Coleccionistas | Abrir la pestaña Coleccionistas → **buscar «monsalve»** (prueba que la búsqueda no llama al servicio) → limpiar → ir a Álbumes → **regresar a Coleccionistas** (prueba la caché) |

## 3. Cómo se tomaron las medidas

La suite está en `e2e/profiling/` del repositorio de la app; el `README.md` de esa carpeta explica cómo correrla. Kraken repite cada recorrido mientras otros pasos leen con `adb` lo que consume la app:

| Métrica | Fuente |
|---|---|
| Arranque en frío | `am start -S -W` → `TotalTime` (hasta el primer frame), 5 veces |
| Tiempo hasta ver cada pantalla | Desde el toque hasta que Appium encuentra la pantalla. Incluye la ida y vuelta de Appium, de entre 54 y 84 ms en DEV-1 |
| CPU promedio y pico | `/proc/<pid>/stat`, muestreo cada 0,5 s. El porcentaje es de todo el dispositivo (8 núcleos = 100 %), igual que en el Profiler |
| CPU en el hilo `main` frente a los demás | `/proc/<pid>/task/<pid>/stat` (el hilo `main` tiene el mismo id que el proceso) |
| Memoria | `dumpsys meminfo`: PSS total, heap Java/Kotlin, heap nativo, gráficos y Activities vivas. RSS pico y número de hilos desde `/proc/<pid>/status` |
| *Frames* | `dumpsys gfxinfo`: lentos (> 16 ms), congelados (> 700 ms), % de jank, p90 y p99 |
| Peticiones a la API | Un proxy en el computador, en medio del `adb reverse`, registra cada llamada al backend local. Antes se leían del log de OkHttp en logcat, que en DEV-1 pierde líneas (H-4). Las portadas las descarga Coil de otros servidores y no se cuentan |
| ANR y cierres | `logcat -b events` (`am_anr`) y `logcat -b crash` |

```bash
e2e/profiling/build-apks.sh              # apk/antes.apk (develop @ 8921089) y apk/despues.apk
e2e/profiling/run-profiling.sh despues   # 3 corridas de cada escenario
e2e/profiling/run-profiling.sh antes     # solo en el dispositivo de la comparación
```

Cada valor de las tablas es la **mediana de 3 corridas**. Los datos crudos están en `e2e/profiling/results/<build>/<modelo>/<escenario>-run<N>.json` y el resumen completo, con mínimos y máximos, en `e2e/profiling/results/summary.md`.

**Límites del método:**
- Se mide un build **debug**, que es depurable y no pasa por R8. Compose sin optimizar exagera el uso de CPU y el *jank*, así que los valores absolutos son peores que en un release. La comparación antes/después sigue siendo justa porque ambos builds son debug. El build `profiling` de `docs/performance/README.md` (#41) sirve para tener valores cercanos a producción.
- El script no reemplaza al Profiler de Android Studio en dos cosas: las asignaciones por tipo de objeto y el *System Trace* por hilo. Esas capturas son opcionales y van en `images/profiling/<HU>-<DEV>-<vista>.png`.

## 4. Resultados por HU

Valores de la rama `feature/sp2-desempeno` (después de las optimizaciones, con HU04 y #41 integrados), en DEV-1. P-HU05 se midió con la pantalla completa de HU05 y sus peticiones con el proxy. Las de P-HU02 y P-HU03 se contaron con logcat y están pendientes de confirmar con el proxy (H-4).

### P-ONB · Onboarding

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Arranque en frío hasta el primer frame (ms) | 2 790 | _TODO_ | _TODO_ |
| Tiempo hasta ver la lista de coleccionistas / el catálogo tras «Continuar» (ms) | 1 169 / 1 633 | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | 23,5 / 5,6 | _TODO_ | _TODO_ |
| CPU en `main` / en otros hilos (ms) | 2 650 / 2 230 | _TODO_ | _TODO_ |
| Memoria total (PSS) al final (MB) | 114,0 | _TODO_ | _TODO_ |
| Peticiones a la API | 2 (`/collectors`, `/albums`) | _TODO_ | _TODO_ |
| Frames lentos / congelados (de 117) | 20 / 0 (jank 12,2 %, p90 46 ms) | _TODO_ | _TODO_ |
| ANR | 0 | _TODO_ | _TODO_ |

### P-HU01 · Catálogo de álbumes

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver el catálogo (ms) | 1 604 | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | 27,8 / 3,6 | _TODO_ | _TODO_ |
| Memoria Java/Kotlin / nativa / gráficos al final (MB) | 16,8 / 18,8 / 18,7 | _TODO_ | _TODO_ |
| CPU en `main` / en otros hilos (ms) | 4 540 / 3 670 | _TODO_ | _TODO_ |
| Frames lentos / congelados durante el recorrido (de 402) | 56 / 0 (jank 3,8 %, p90 24 ms) | _TODO_ | _TODO_ |
| Peticiones a la API (total / al buscar y filtrar) | 1 (`/albums`) / 0 | _TODO_ | _TODO_ |
| ANR | 0 | _TODO_ | _TODO_ |

### P-HU02 · Detalle de álbum

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver el detalle, primera vez (ms) | 969 | _TODO_ | _TODO_ |
| Tiempo hasta ver el detalle, segunda vez (desde la caché, ms) | 799 | _TODO_ | _TODO_ |
| Peticiones la primera vez / la segunda vez (esperado: 0) | 2 (`/albums/100`, `/collectors`) / **0** | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | 25,1 / 4,7 | _TODO_ | _TODO_ |
| Memoria total (PSS) al final (MB) | 115,7 | _TODO_ | _TODO_ |
| Frames lentos / congelados (de 205) | 36 / 0 (jank 12,9 %) | _TODO_ | _TODO_ |
| ANR | 0 | _TODO_ | _TODO_ |

### P-HU03 · Listado de artistas

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver la lista, primera vez / al regresar (ms) | 1 239 / 995 | _TODO_ | _TODO_ |
| Peticiones la primera vez / al regresar (esperado: 0) | 2 (`/musicians` y `/bands` en paralelo) / **0** | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | 26,4 / 4,8 | _TODO_ | _TODO_ |
| Memoria total (PSS) al final (MB) | 116,1 | _TODO_ | _TODO_ |
| Frames lentos / congelados (de 236) | 32 / 0 (jank 11,0 %) | _TODO_ | _TODO_ |
| ANR | 0 | _TODO_ | _TODO_ |

### P-HU04 · Detalle de artista

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver el detalle del músico / de la banda (ms) | 989 / 834 | _TODO_ | _TODO_ |
| Tiempo hasta ver un álbum desde el detalle del artista (ms) | 791 | _TODO_ | _TODO_ |
| Peticiones al abrir músico / álbum / banda (proxy) | 2 (`/musicians/100`, `/performerprizes`) / 2 (`/albums/100`, `/collectors`) / 1 (`/bands/101`) | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | 23,6 / 4,6 | _TODO_ | _TODO_ |
| CPU en `main` / en otros hilos (ms) | 5 910 / 4 070 | _TODO_ | _TODO_ |
| Memoria total (PSS) al final (MB) | 115,9 | _TODO_ | _TODO_ |
| Frames lentos / congelados (de 334) | 46 / 0 (jank 9,4 %, p90 25 ms) | _TODO_ | _TODO_ |
| ANR | 0 | _TODO_ | _TODO_ |

En P-HU04 los toques medidos son toques reales (`adb shell input tap`, ver H-1), así que el tiempo no incluye el clic de Appium (unos 50 ms) que sí incluyen los demás escenarios.

### P-HU05 · Listado de coleccionistas

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver la lista, primera vez / al regresar (ms) | 1 223 / 969 | _TODO_ | _TODO_ |
| Peticiones la primera vez / al buscar / al regresar (proxy; esperado 1 / 0 / 0) | 1 (`/collectors`) / **0** / **0** | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | 26,8 / 4,8 | _TODO_ | _TODO_ |
| CPU en `main` / en otros hilos (ms) | 4 660 / 3 160 | _TODO_ | _TODO_ |
| Memoria total (PSS) al final (MB) | 111,8 | _TODO_ | _TODO_ |
| Frames lentos / congelados (de 193) | 41 / 0 (jank 13,1 %, p90 42 ms) | _TODO_ | _TODO_ |
| ANR | 0 | _TODO_ | _TODO_ |

Medido el 14/11/2026 con la rama `feature/hu05-listado-coleccionistas` (buscador, iniciales y fila tocable). Los valores de la sección 5 para P-HU05 son del recorrido anterior, sin búsqueda, que es el que existe en los dos builds.

**Comparación entre HU (DEV-1):** la memoria se mantiene entre 111,8 y 116,3 MB de PSS y el heap Java entre 16 y 22 MB en todos los recorridos. Al final siempre queda **1 sola Activity viva** y el RSS pico no pasa de 210 MB. Al navegar no se acumula memoria.


### Información adicional · DEV-2 (emulador)

Medido el 14/11/2026 en el emulador de DEV-2 (ver [1. Dispositivos](#1-dispositivos)), con el backend BackVynils local en el computador (`api.base.url=http://10.0.2.2:3000/`, datos semilla). Es un complemento: la rúbrica exige dispositivos físicos, y en un emulador el render pasa por una traducción de OpenGL a la GPU del computador.

**Cómo se midió.** Es un método distinto al de DEV-1:

- **Build:** `profiling` (R8 activo, sin logging HTTP, `profileable`), no debug.
- **Recorridos:** los automatiza `scripts/perf-walkthrough.sh` con `adb` y `uiautomator`, buscando los elementos por `testTag`, y siguen la tabla «Recorridos» de `docs/performance/README.md`. No son los recorridos Kraken de la sección 2.
- **Métricas:** las toma `scripts/perf-capture.sh --auto`. La serie completa se corre con `./scripts/perf-run-all.sh emulator-api30`.
- **Repeticiones:** cada valor es la mediana de 3 corridas. Antes de cada corrida la app se cierra y se abre de nuevo en la selección de perfil.

| Recorrido | Qué hace |
|---|---|
| HU01 | Visitante → catálogo → 5 deslizamientos hacia abajo y 5 hacia arriba → escribir «a» y limpiar la búsqueda → «Salsa» → «Todos» |
| HU02 | Abrir 3 álbumes distintos, volviendo entre cada uno → abrir de nuevo el primero (caché) |
| HU03 | Artistas → 3 deslizamientos → «Músicos» → «Bandas» → «Todos» → Álbumes → regresar a Artistas (caché) |
| HU04 | Artistas → abrir 3 artistas, volviendo entre cada uno → abrir de nuevo el primero (caché) |
| HU05 | Coleccionistas → 2 deslizamientos hacia abajo y 2 hacia arriba → Álbumes → regresar a Coleccionistas (caché) |

**Resultados (mediana de 3 corridas)**

| Recorrido | Frames dibujados | Frames lentos (%) | Frame p90 (ms) | Memoria total PSS (MB) | Heap Java (MB) | CPU promedio (%) | ANR |
|---|---|---|---|---|---|---|---|
| Arranque en frío | — | — | — | — | — | — | 0 |
| HU01 · Catálogo | 625 | 30,8 | 20 | 55,2 | 13,6 | 3,3 | 0 |
| HU02 · Detalle de álbum | 64 | 84,4 | 65 | 61,1 | 18,1 | 1,4 | 0 |
| HU03 · Artistas | 353 | 77,1 | 42 | 56,4 | 18,2 | 2,6 | 0 |
| HU04 · Detalle de artista | 58 | 94,9 | 85 | 61,6 | 20,9 | 1,6 | 0 |
| HU05 · Coleccionistas | 28 | 92,9 | 73 | 47,8 | 12,0 | 1,4 | 0 |

- Arranque en frío (`am start -S -W`, `TotalTime`): **2 253 ms** (corridas: 2 253, 2 270 y 2 250 ms).
- La CPU es el promedio de todos los núcleos (6 = 100 %) e incluye el costo de los `uiautomator dump` del script.
- El emulador no reporta la memoria de gráficos (sale 0 KB), por eso no está en la tabla.

**Lectura.**

- **ANR y estabilidad:** en las 15 ejecuciones (5 recorridos × 3 corridas) más los 3 arranques no hubo ningún ANR ni cierre.
- **Memoria:** estable entre 47,8 y 61,6 MB de PSS, con el heap Java entre 12 y 21 MB. Los recorridos de detalle (HU02 y HU04) son los que más usan, porque cargan portadas e imágenes de artistas.
- **CPU:** se mantiene baja en todos los recorridos (menos de 3,5 % en promedio).
- **Frames lentos:** el porcentaje **no es representativo** en el emulador.
  - En HU02, HU04 y HU05 se dibujan menos de 70 frames, así que pocos cambios de pantalla lentos suben mucho el porcentaje.
  - Una corrida suelta de HU01 dio 88 % y la serie dio 31 %.
  - Donde hay muchos frames (HU01, deslizando el catálogo), el p90 de 20 ms queda cerca del objetivo de 16 ms.
- **Comparación con DEV-1:** los valores no se comparan directamente. DEV-1 midió un build debug (más memoria y más jank) con otros recorridos y otras herramientas.

Los datos crudos (`*-summary.txt`, `*-gfxinfo.txt`, `*-meminfo.txt`) y la tabla `medians-20261114-202852.md` están en `docs/performance/results/emulator-api30/` del repositorio de la app.

#### Segunda corrida · `develop` con HU05 integrada (`97a9227`)

Medido el 14/11/2026 a las 20:55, después de integrar en `develop` el listado de coleccionistas (#46). Es el mismo emulador, el mismo build `profiling` apuntando al backend local (`http://10.0.2.2:3000/`), los mismos recorridos y el mismo script: `./scripts/perf-run-all.sh emulator-api30-97a9227`. Cada valor es la mediana de 3 corridas; entre paréntesis, el valor de la primera corrida.

| Recorrido | Frames dibujados | Frames lentos (%) | Frame p90 (ms) | Memoria total PSS (MB) | Heap Java (MB) | CPU promedio (%) | ANR |
|---|---|---|---|---|---|---|---|
| Arranque en frío | — | — | — | — | — | — | 0 |
| HU01 · Catálogo | 608 (625) | 59,1 (30,8) | 23 (20) | 58,3 (55,2) | 14,3 (13,6) | 2,1 (3,3) | 0 |
| HU02 · Detalle de álbum | 62 (64) | 88,9 (84,4) | 69 (65) | 66,2 (61,1) | 18,7 (18,1) | 0,7 (1,4) | 0 |
| HU03 · Artistas | 101 (353) | 86,9 (77,1) | 150 (42) | 58,7 (56,4) | 17,0 (18,2) | 1,1 (2,6) | 0 |
| HU04 · Detalle de artista | 57 (58) | 89,5 (94,9) | 150 (85) | 65,9 (61,6) | 21,5 (20,9) | 0,9 (1,6) | 0 |
| HU05 · Coleccionistas | 32 (28) | 71,9 (92,9) | 38 (73) | 53,6 (47,8) | 12,9 (12,0) | 0,8 (1,4) | 0 |

- Arranque en frío (`am start -S -W`, `TotalTime`): **2 339 ms** (corridas: 2 339, 2 325 y 2 384 ms), frente a 2 253 ms en la primera corrida.

**Lectura de la segunda corrida.**

- **ANR y estabilidad:** de nuevo 0 ANR y 0 cierres en las 15 ejecuciones y los 3 arranques.
- **Memoria:** el PSS sube entre 2 y 6 MB por recorrido (entre 53,6 y 66,2 MB) y el heap Java se mantiene entre 13 y 22 MB. No hay crecimiento acumulado al navegar.
- **CPU:** baja en todos los recorridos (menos de 2,2 % en promedio).
- **Arranque:** 86 ms más lento (+4 %), dentro de la variación esperable en un emulador.
- **Frames:** siguen sin ser representativos en el emulador, y las corridas varían mucho entre sí:
  - En HU01, una de las 3 corridas dibujó solo 85 frames.
  - En HU03 se dibujaron unos 100 frames frente a 353 en la primera corrida, y el p90 de 150 ms sale de cambios de pantalla de 150 a 350 ms. Hay que revisar este recorrido en un teléfono físico antes de tomarlo como regresión.
  - HU05 mejoró: menos frames lentos (71,9 % frente a 92,9 %) y p90 de 38 ms frente a 73 ms.

Los datos crudos y la tabla `medians-20261114-211313.md` están en `docs/performance/results/emulator-api30-97a9227/` del repositorio de la app.

### Información adicional · DEV-3 (Motorola moto e20)

Medido el 21/11/2026 en DEV-3 (ver [1. Dispositivos](#1-dispositivos)), un teléfono físico de **gama baja** conectado por USB. El backend es BackVynils local en el computador, con `api.base.url=http://localhost:3000/` y `adb reverse tcp:3000`.

**Cómo se midió.** Se usó el mismo método que en DEV-1 (sección 3), pero sobre otra versión de la app:

- **Build:** debug de `develop` @ `a5a1605`, con HU01 a HU08. No es la rama `feature/sp2-desempeno` de las tablas de DEV-1, así que los valores no van en esas columnas.
- **Suite:** `e2e/profiling/run-profiling.sh despues`, con 3 corridas por escenario. Cada valor es la mediana.
- **Escenarios:** se suman 3 escenarios nuevos del sprint 3 (rama `feature/sp3-perfilamiento`):

| ID | HU | Recorrido |
|---|---|---|
| P-HU06 | Detalle de coleccionista | Visitante → Coleccionistas → abrir a Manolo Bellon → recorrer su álbum, su reseña y su artista favorito → abrir el artista favorito → volver → **abrir de nuevo el mismo coleccionista** (prueba la caché) |
| P-HU07 | Crear álbum | Coleccionista → «Crear álbum» → llenar el formulario (portada, nombre generado, fecha, Salsa, Elektra, descripción) → guardar → «Ver álbum» |
| P-HU08 | Agregar track | Coleccionista → buscar «ruben» → abrir «Buscando América» → «Agregar canción» → nombre generado y duración 03:30 → guardar → ver el track en la lista |

P-HU07 y P-HU08 escriben en el backend: cada corrida crea un álbum y le agrega un track al álbum semilla 100.

**Tiempos y peticiones (mediana de 3 corridas)**

| Escenario | Tiempo hasta ver cada pantalla (ms) | Peticiones a la API (proxy) |
|---|---|---|
| P-ONB | Arranque en frío **2 887** · lista de coleccionistas 1 662 · catálogo tras «Continuar» 1 294 | 2 (`/collectors`, `/albums`) |
| P-HU01 | Catálogo 1 895 | 1 (`/albums`) · al buscar y filtrar: **0** |
| P-HU02 | Detalle, primera vez 1 141 · segunda vez 934 | Primera vez: 2 (`/albums/100`, `/collectors`) · segunda vez: **0** |
| P-HU03 | Lista, primera vez 1 404 · al regresar 890 | Primera vez: 2 (`/musicians`, `/bands`) · al regresar: **0** |
| P-HU04 | Músico 1 154 · álbum desde el artista 1 077 · banda 977 | Músico: 2 (`/musicians/100`, `/performerprizes`) · álbum: 2 (`/albums/100`, `/collectors`) · banda: 1 (`/bands/101`) |
| P-HU05 | Lista, primera vez 1 284 · al regresar 874 | Primera vez: 1 (`/collectors`) · al buscar: **0** · al regresar: **0** |
| P-HU06 | Detalle, primera vez 1 118 · artista favorito 1 002 · detalle, segunda vez 976 | Primera vez: 2 (`/collectors/100`, `/collectors/100/albums`) · artista: 3 (`/musicians/100`, `/performerprizes`, `/bands`) · segunda vez: **2** (las mismas de la primera) |
| P-HU07 | Formulario 926 · confirmación de álbum creado 2 132 · detalle del álbum creado 1 672 | Formulario: 0 · guardar: 1 (`POST /albums`) · ver álbum: 1 (`/albums/<id>`) |
| P-HU08 | Detalle del álbum 1 209 · hoja «Agregar canción» 1 753 · hasta que la hoja se cierra al guardar 1 605 | Detalle: 1 (`/albums/100`) · guardar: 2 (`POST /albums/100/tracks` y `/albums/100` para recargar) |

**Recursos (mediana de 3 corridas)**

| Escenario | CPU pico / promedio (%) | CPU en `main` / en otros hilos (ms) | PSS al final (MB) | Heap Java (MB) | RSS pico (MB) | Frames lentos / dibujados | Jank (%) | p90 / p99 (ms) | ANR / cierres |
|---|---|---|---|---|---|---|---|---|---|
| P-ONB | 24,3 / 8,0 | 2 690 / 4 050 | 93,8 | 13,6 | 208,5 | 28 / 97 | 29,9 | 101 / 500 | 0 / 0 |
| P-HU01 | 33,8 / 5,8 | 5 610 / 9 490 | 91,0 | 13,7 | 204,0 | 78 / 548 | 14,8 | 20 / 150 | 0 / 0 |
| P-HU02 | 29,7 / 6,7 | 4 210 / 5 730 | 90,5 | 16,3 | 208,2 | 44 / 185 | 21,7 | 57 / 500 | 0 / 0 |
| P-HU03 | 31,4 / 8,1 | 5 010 / 7 530 | 93,5 | 15,4 | 204,0 | 49 / 251 | 26,2 | 53 / 450 | 0 / 0 |
| P-HU04 | 32,6 / 7,7 | 6 680 / 10 870 | 100,7 | 15,4 | 217,9 | 116 / 475 | 24,8 | 34 / 350 | 0 / 0 |
| P-HU05 | 32,9 / 6,3 | 4 190 / 5 670 | 90,1 | 17,4 | 201,4 | 42 / 165 | 23,3 | 69 / 500 | 0 / 0 |
| P-HU06 | 30,4 / 6,3 | 5 340 / 7 410 | 90,6 | 13,9 | 211,0 | 58 / 256 | 22,7 | 53 / 300 | 0 / 0 |
| P-HU07 | 22,3 / 6,0 | 6 880 / 7 870 | 89,8 | 16,7 | 208,8 | 167 / 315 | **55,0** | 93 / 350 | 0 / 0 |
| P-HU08 | 26,3 / 5,9 | 6 190 / 8 320 | 90,9 | 16,6 | 212,2 | 73 / 392 | 18,9 | 38 / 300 | 0 / 0 |

- En todos los escenarios queda **1 sola Activity viva** al final, y ningún frame pasó de 700 ms (congelado).
- Este teléfono no reporta la memoria de gráficos en `dumpsys meminfo` (sale 0 MB), por eso no está en la tabla.
- Cada mediana se calcula por separado: los frames lentos y los dibujados pueden venir de corridas distintas.

**Lectura.**

- **ANR y estabilidad:** no hubo ningún ANR ni cierre en las 27 ejecuciones (9 escenarios × 3 corridas). En la corrida 3 de P-HU05 Kraken terminó con `SyntaxError: Unexpected end of JSON input`, pero el error salió después de que el escenario pasó y guardó sus datos, que coinciden con los de las otras dos corridas. Es un fallo de la herramienta, no de la app.
- **Memoria:** estable entre 89,8 y 100,7 MB de PSS, con el heap Java entre 13,6 y 17,4 MB. Las HU de escritura (HU07 y HU08) no usan más memoria que las de lectura, y al navegar no se acumula.
- **Caché:** en HU02, HU03 y HU05 volver a la pantalla hace **0 peticiones**. En el detalle de coleccionista (HU06) no pasa lo mismo: la segunda apertura repite `/collectors/100` y `/collectors/100/albums`. Es candidato a micro-optimización del sprint 3, reutilizando `RepositoryCache` como en el detalle de artista.
- **Frames:** al ser de gama baja, este teléfono muestra entre 15 % y 30 % de frames con jank, más del doble que DEV-1. El peor caso es **P-HU07, con 55 %**: el formulario de crear álbum, con sus menús de género y sello y el teclado, se revisa con el Profiler de Android Studio antes de abrir un issue.
- **Tiempos de escritura:** guardar un álbum tarda 2,1 s hasta ver la confirmación, y guardar un track 1,6 s. Incluyen el `POST` y, en HU08, la recarga del álbum.
- **Comparación con DEV-1:** el método es el mismo y el build es otro, así que la comparación es orientativa. DEV-3 tarda entre 3 % y 18 % más en abrir las pantallas por primera vez: por ejemplo, el arranque en frío tarda 2 887 ms frente a 2 790 ms y el catálogo 1 895 ms frente a 1 604 ms. Al regresar a una pantalla en caché los tiempos son similares (P-HU03: 890 ms frente a 995 ms; P-HU05: 874 ms frente a 969 ms). El PSS es entre 15 y 25 MB menor, en parte porque este teléfono no reporta la memoria de gráficos, que en DEV-1 es de unos 18 MB.

Los datos crudos (`<escenario>-run<N>.json`, `device.json`) están en `e2e/profiling/results/despues/moto-e20/` del repositorio de la app, y el resumen con mínimos y máximos en `e2e/profiling/results/summary.md`.

## 5. Antes y después de las optimizaciones

Se comparan el mismo recorrido y el mismo dispositivo (DEV-1): `develop` antes de los cambios (commit `8921089`) frente a `feature/sp2-desempeno`. Cada valor es la mediana de 3 corridas. Si DEV-2 o DEV-3 son de menor gama que DEV-1, la comparación se repite en ese teléfono.

**Lo que mejoró**

| Escenario | Métrica | Antes | Después | Cambio |
|---|---|---|---|---|
| P-ONB | Frames lentos (> 16 ms) | 29 | 20 | −31 % |
| P-ONB | Frame p99 (ms) | 300 | 250 | −17 % |
| P-ONB | Tiempo hasta ver el catálogo tras «Continuar» (ms) | 1 889 | 1 633 | −14 % |
| P-HU01 | Frames lentos durante el deslizamiento (de ~400) | 71 | 56 | −21 % |
| P-HU01 | CPU pico (%) | 30,6 | 27,8 | −9 % |
| P-HU02 | Tiempo hasta ver el detalle, primera vez (ms) | 1 037 | 969 | −7 % |
| P-HU02 | CPU pico (%) | 28,4 | 25,1 | −12 % |
| P-HU03 | CPU pico (%) | 28,8 | 26,4 | −8 % |
| P-HU05 | CPU pico (%) | 28,2 | 24,0 | −15 % |
| P-HU05 | Tiempo hasta ver la lista al regresar (ms) | 997 | 700 | −30 % |

**Lo que no cambió (dentro del ruido de ±5 %)**

| Escenario | Métrica | Antes | Después |
|---|---|---|---|
| P-ONB | Arranque en frío (ms) | 2 766 | 2 790 |
| Todos | Memoria total PSS al final (MB) | 113,1 – 116,7 | 113,8 – 116,1 |
| P-HU01 | Memoria nativa / gráficos (MB) | 19,1 / 18,8 | 18,8 / 18,7 |
| P-HU01 | CPU en el hilo `main` (ms) | 4 590 | 4 540 |
| Todos | ANR / cierres / frames congelados | 0 / 0 / 0 | 0 / 0 / 0 |

**Lo que empeoró**

| Escenario | Métrica | Antes | Después | Cambio |
|---|---|---|---|---|
| P-HU02 | Frames con jank (%) | 10,1 | 12,9 | +29 % |
| P-HU02 | Frame p90 (ms) | 29 | 40 | +38 % |
| P-HU03 | Tiempo hasta ver la lista al regresar (ms) | 627 | 995 | +59 % (rango después: 585–1 055) |

**Peticiones a la API:** pendiente (H-4). Con logcat, los dos builds dan 0 peticiones al abrir de nuevo el detalle o regresar a una pestaña. Pero el build «antes» no tiene caché y su código pide `GET /albums/{id}` en cada apertura, así que ese 0 muestra que logcat perdió líneas. Se vuelve a medir con el proxy.

**Lectura.** En DEV-1, que es de gama media, las optimizaciones se notan sobre todo en menos frames lentos (onboarding y catálogo) y en picos de CPU más bajos en todas las HU. La memoria y el arranque no cambian de forma medible: con 4 a 6 portadas de 720 px en pantalla, pasar a RGB_565 ahorra muy poco. Lo que empeoró en P-HU02 y P-HU03 es un tiempo de pantalla de la composición, no de red, y varía mucho entre corridas. Se revisa con el build `profiling` antes de tomarlo como regresión.

La tabla completa, con todas las métricas, está en `e2e/profiling/results/summary.md`.

## 6. Hallazgos y defectos

| ID | Escenario | Dispositivo | Hallazgo | Issue |
|---|---|---|---|---|
| H-1 | P-HU04 | DEV-1 | En la suite de perfilamiento, el clic de Appium sobre la fila de Rubén Blades (`artist_item_100`) llegaba a la app pero no abría el detalle. **No es un defecto de HU04:** con un toque real (`adb shell input tap`, script `e2e/profiling/diagnose-hu04.sh`) el detalle abre, y la prueba Kraken K-HU04-01 pasa en el mismo teléfono (8/8 escenarios, 14/11/2026). No se identificó por qué solo fallaba dentro del perfilamiento. Corrección: los toques medidos del perfilamiento usan `adb shell input tap` (rama `fix/D-06-hu04-detalle-artista`, commit `ce2ea35`). Con eso P-HU04 pasa en las 3 corridas | D-06 · [#43](https://github.com/jhon0520/Andes-Vynils-App/issues/43) · corregido en la prueba |
| H-2 | P-ONB, P-HU02, P-HU03, P-HU05 | DEV-1 | Entre el 10 % y el 13 % de los frames tienen jank, con un p99 de entre 200 y 300 ms, en los cambios de pantalla y en los dos builds. No hay frames congelados (> 700 ms). Se revisa con el build `profiling` antes de abrir un issue | — |
| H-3 | P-HU02 | DEV-1 | La segunda apertura del detalle tarda 799 ms frente a 969 ms la primera vez. Casi todo ese tiempo es de navegación y composición, no de red | — |
| H-4 | P-HU02, P-HU03, P-HU05 | DEV-1 | El conteo de peticiones con logcat no es confiable en este teléfono: pierde líneas de la app cuando escribe mucho (cuerpos de OkHttp). La suite ahora cuenta con un proxy en el computador (commit `cfd6537`). P-HU04 y P-HU05 ya se midieron con el proxy: en HU05, buscar y regresar a la pestaña hacen 0 peticiones. Falta volver a correr P-HU02 y P-HU03 en los dos builds | — (defecto de la herramienta, no de la app) |

Cada ANR, fuga de memoria o *jank* confirmado se registra como issue con las etiquetas `bug` y `performance` y se enlaza aquí.

## 7. Conclusiones

- **Onboarding.** El arranque en frío es de 2,8 s en debug, por debajo del umbral de 5 s de Android vitals, y no cambia con las optimizaciones. La entrada al catálogo es 14 % más rápida y tiene 31 % menos frames lentos.
- **HU01.** El catálogo se ve en 1,6 s con 1 sola petición, y la búsqueda y el filtro son locales. Al deslizar hay 21 % menos frames lentos que antes y ningún frame congelado.
- **HU02.** El detalle abre 7 % más rápido la primera vez. El jank de la pantalla subió (H-2) y se revisa con el build `profiling`.
- **HU03.** El pico de CPU baja 8 %. El tiempo al regresar varía mucho entre corridas.
- **HU04.** El detalle del músico abre en 1,0 s y el de la banda en 0,8 s, con 1 o 2 peticiones cada uno y la memoria estable (115,9 MB). El fallo inicial era de la prueba, no de la app (H-1). No hay comparación antes/después porque el build «antes» no tiene esta HU.
- **HU05.** La lista aparece en 1,2 s con 1 sola petición. Buscar por nombre o correo y regresar a la pestaña no hacen peticiones (medido con el proxy). Con el recorrido anterior, al regresar la lista aparecía 30 % más rápido que antes de las optimizaciones y el pico de CPU era 15 % menor.
- **General.** En DEV-1 no hubo ningún ANR, cierre ni frame congelado en 33 ejecuciones (5 escenarios × 3 corridas × 2 builds, más P-HU04 × 3). La memoria se mantiene estable al navegar (1 sola Activity viva). Pendientes:
  - confirmar la caché con el proxy (H-4);
  - medir DEV-2 y DEV-3;
  - revisar el jank con el build `profiling`;
