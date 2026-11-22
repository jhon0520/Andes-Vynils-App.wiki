# SP03 · Perfilamiento de la app

**Wine Music (Vinilos)** · Equipo 10 · Sprint 3 (semanas 7 y 8)

Este reporte muestra cuántos recursos consume la app en las **8 HU del MVP** (HU01–HU08) y en el onboarding. Las HU06, HU07 y HU08 se perfilan por primera vez. La metodología y los umbrales están en [SP03 · Estrategia de pruebas › Análisis de desempeño](SP03‐Estrategia‐de‐pruebas#12-análisis-de-desempeño), y el perfilamiento del sprint 2, con la comparación antes/después de las optimizaciones, en [SP02 · Perfilamiento](SP02‐Perfilamiento).

> **Estado (21/11/2026):**
> - **DEV-3** (Motorola moto e20, físico): medido, `develop` @ `a5a1605`.
> - **DEV-2** (emulador): medido, `develop` @ `5b24d2d`. Es **información adicional**: la rúbrica pide 3 teléfonos físicos.
> - **DEV-1** (HONOR 400 Smart, físico): pendiente con el build del sprint 3. Sus valores del sprint 2 (HU01–HU05) están en [SP02 · Perfilamiento › Resultados por HU](SP02‐Perfilamiento#4-resultados-por-hu).
> - **DEV-4** (tercer teléfono físico): por definir.
>
> Las celdas _TODO_ marcan esos datos. Para el cierre del sprint, los 3 teléfonos físicos se miden con el **mismo APK del release**.

## Contenido

1. [Dispositivos](#1-dispositivos)
2. [Escenarios](#2-escenarios)
3. [Cómo se tomaron las medidas](#3-cómo-se-tomaron-las-medidas)
4. [Resultados por HU](#4-resultados-por-hu)
5. [Comparación entre dispositivos](#5-comparación-entre-dispositivos)
6. [Hallazgos y defectos](#6-hallazgos-y-defectos)
7. [Conclusiones](#7-conclusiones)

## 1. Dispositivos

| ID | Dispositivo | Android (API) | RAM | CPU | Pantalla | Gama | Responsable |
|---|---|---|---|---|---|---|---|
| DEV-1 | HONOR 400 Smart (LGN-NX3) | 15 (API 35) | 5,4 GB visibles para el sistema | Qualcomm SM6375 (Snapdragon 695), 8 núcleos, hasta 2,3 GHz | 720 × 1610, 320 dpi | Media | Nicolas Zambrano Madero |
| DEV-2 | AVD Pixel 3a (`Pixel_3a_API_30_x86`, «Android SDK built for x86») en Android Emulator, GPU del host (información adicional) | 11 (API 30) | 1,5 GB asignados (1,9 GB visibles) | x86, 6 núcleos virtuales sobre Intel Core i7-8850H 2,6 GHz | 1080 × 2220, 440 dpi | Emulador | Jhon Linares |
| DEV-3 | Motorola moto e20 | 11 (API 30) | 2 GB (1,8 GB visibles para el sistema) | Unisoc T606 (`ums9230`), 8 núcleos, hasta 1,6 GHz | 720 × 1600, 280 dpi | Baja | Jhon Linares |
| DEV-4 | _Por definir_ (tercer teléfono físico) | | | | | | |

Usamos gamas y versiones de Android distintas para observar la **fragmentación**: un problema que en un teléfono de gama media pasa desapercibido, en uno de gama baja se nota como *jank* o ANR. El script escribe los datos de esta tabla en `e2e/profiling/results/<build>/<modelo>/device.json`.

## 2. Escenarios

Los recorridos están automatizados con Kraken en `e2e/profiling/features/` y se ejecutan igual en todos los dispositivos. P-ONB a P-HU05 son los del sprint 2; P-HU06, P-HU07 y P-HU08 son nuevos.

| ID | HU | Recorrido | Punto de atención |
|---|---|---|---|
| P-ONB | Onboarding | 5 arranques en frío (`am start -S -W`) → «Coleccionista» → buscar «monsalve» → seleccionar → Continuar hasta el catálogo | Arranque en frío por debajo de 5 s |
| P-HU01 | Catálogo | Entrar como visitante hasta ver el catálogo → esperar las portadas → 8 deslizamientos hasta el final → buscar «ruben» → filtrar «Salsa» → limpiar la búsqueda → «Todos» | Buscar y filtrar no llaman al servicio |
| P-HU02 | Detalle de álbum | Buscar «ruben» → abrir «Buscando América» → «Leer más» → volver → **abrirlo de nuevo** | La segunda apertura sale de la caché |
| P-HU03 | Artistas | Abrir la pestaña Artistas → «Bandas» → «Músicos» → «Todos» → ir a Álbumes → **regresar a Artistas** | Regresar no repite las peticiones |
| P-HU04 | Detalle de artista | Abrir a Rubén Blades → abrir uno de sus álbumes → volver → filtrar «Bandas» → abrir una banda | La imagen del artista no hace crecer la memoria |
| P-HU05 | Coleccionistas | Abrir la pestaña Coleccionistas → **buscar «monsalve»** → limpiar → ir a Álbumes → **regresar a Coleccionistas** | Buscar y regresar no llaman al servicio |
| P-HU06 | Detalle de coleccionista | Visitante → Coleccionistas → abrir a Manolo Bellon → recorrer su álbum, su reseña y su artista favorito → abrir el artista favorito → volver → **abrir de nuevo el mismo coleccionista** | La segunda apertura no repite las peticiones (caché) |
| P-HU07 | Crear álbum | Coleccionista → «Crear álbum» → llenar el formulario (portada, nombre generado, fecha, Salsa, Elektra, descripción) → guardar → «Ver álbum» | El formulario no bloquea el hilo principal; guardar hace un solo `POST` |
| P-HU08 | Agregar track | Coleccionista → buscar «ruben» → abrir «Buscando América» → «Agregar canción» → nombre generado y duración 03:30 → guardar → ver el track en la lista | Solo se recarga el detalle del álbum afectado |

P-HU07 y P-HU08 **escriben en el backend**: cada corrida crea un álbum y le agrega un track al álbum semilla 100. Por eso se corren contra BackVynils local, nunca contra el de Render, y antes de la corrida oficial el backend vuelve a los datos semilla con `docker-compose down -v` (ver [Estrategia › Gestión de datos de prueba](SP03‐Estrategia‐de‐pruebas#82-gestión-de-datos-de-prueba)).

## 3. Cómo se tomaron las medidas

Es el mismo método del sprint 2 ([SP02 · Perfilamiento › Cómo se tomaron las medidas](SP02‐Perfilamiento#3-cómo-se-tomaron-las-medidas)). La suite está en `e2e/profiling/` del repositorio de la app: Kraken repite cada recorrido mientras otros pasos leen con `adb` lo que consume la app.

| Métrica | Fuente |
|---|---|
| Arranque en frío | `am start -S -W` → `TotalTime` (hasta el primer frame), 5 veces |
| Tiempo hasta ver cada pantalla | Desde el toque hasta que Appium encuentra la pantalla (incluye la ida y vuelta de Appium, de unos 50 a 90 ms) |
| CPU promedio y pico | `/proc/<pid>/stat`, muestreo cada 0,5 s. El porcentaje es de todo el dispositivo (todos los núcleos = 100 %) |
| CPU en el hilo `main` frente a los demás | `/proc/<pid>/task/<pid>/stat` |
| Memoria | `dumpsys meminfo`: PSS total, heap Java/Kotlin, heap nativo y Activities vivas. RSS pico desde `/proc/<pid>/status` |
| *Frames* | `dumpsys gfxinfo`: lentos (> 16 ms), congelados (> 700 ms), % de jank y p90 |
| Peticiones a la API | Un proxy en el computador, en medio del `adb reverse`, registra cada llamada al backend local. Las portadas las descarga Coil de otros servidores y no se cuentan |
| ANR y cierres | `logcat -b events` (`am_anr`) y `logcat -b crash` |

**Condiciones de las corridas del 21/11/2026:**

- **Backend:** BackVynils local en Docker, con `api.base.url=http://localhost:3000/` en `local.properties` y `adb reverse tcp:3000`.
- **Build:** debug de `develop` con HU01 a HU08. DEV-3 midió `a5a1605` y DEV-2 midió `5b24d2d`, que además corrige D-07 (el intérprete del álbum abre el detalle del artista). Ese cambio no toca ningún recorrido medido.
- **Repeticiones:** 3 corridas por escenario; cada valor de las tablas es la **mediana**.
- **Dispositivo:** con un solo dispositivo conectado. En la corrida de DEV-2 el moto e20 seguía enchufado, así que `adb devices` se filtró con `ANDROID_SERIAL=emulator-5554` para que Kraken solo viera el emulador.

```bash
e2e/profiling/build-apks.sh              # apk/despues.apk con la rama actual
e2e/profiling/run-profiling.sh despues   # 3 corridas de cada escenario
```

Los datos crudos están en `e2e/profiling/results/despues/<modelo>/<escenario>-run<N>.json` (`moto-e20/` y `Android-SDK-built-for-x86/`), y el resumen con mínimos y máximos en `e2e/profiling/results/summary.md`.

**Límites del método:**
- Se mide un build **debug**, que no pasa por R8: los valores absolutos de CPU y *jank* son peores que en un release.
- En el emulador (DEV-2) el dibujo pasa por la GPU del computador, así que su *jank* **no es representativo**.
- DEV-2 y DEV-3 no reportan la memoria de gráficos en `dumpsys meminfo` (sale 0 MB). Por eso su PSS no es comparable con el de DEV-1, que sí la incluye (unos 18 MB).
- Cada mediana se calcula por separado: los frames lentos y los dibujados pueden venir de corridas distintas.
- En la tabla de peticiones, «al entrar a la app» son las llamadas de la pantalla de inicio (catálogo o coleccionistas) antes del recorrido medido.

## 4. Resultados por HU

### P-ONB · Onboarding

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Arranque en frío hasta el primer frame (ms) | _TODO_ | 2 632 | 2 887 | _TODO_ |
| Tiempo hasta ver lista de coleccionistas / catálogo (ms) | _TODO_ | 1 252 / 1 028 | 1 662 / 1 294 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | 2 (`/albums`, `/collectors`) | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 34,1 / 10,5 | 24,3 / 8,0 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 1 720 / 3 570 | 2 690 / 4 050 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 87,1 | 93,8 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 20,5 / 25,1 | 13,6 / 24,4 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 190,6 · 1 | 208,5 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 95 / 0 de 116 (jank 81,9 %, p90 53 ms) | 28 / 0 de 97 (jank 29,9 %, p90 101 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

### P-HU01 · Catálogo de álbumes

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Tiempo hasta ver catálogo (ms) | _TODO_ | 1 457 | 1 895 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | al entrar a la app: 1 · al buscar y filtrar: **0** | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 33,2 / 6,3 | 33,8 / 5,8 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 3 280 / 7 380 | 5 610 / 9 490 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 101,4 | 91,0 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 28,6 / 30,6 | 13,7 / 19,3 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 204,2 · 1 | 204,0 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 391 / 0 de 513 (jank 74,9 %, p90 24 ms) | 78 / 0 de 548 (jank 14,8 %, p90 20 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

### P-HU02 · Detalle de álbum

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Tiempo hasta ver detalle, primera vez / detalle, segunda vez (ms) | _TODO_ | 952 / 796 | 1 141 / 934 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | al entrar a la app: 1 · primera vez: 2 (`/albums/100`, `/collectors`) · segunda vez: **0** | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 36,3 / 8,9 | 29,7 / 6,7 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 2 750 / 5 920 | 4 210 / 5 730 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 99,1 | 90,5 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 29,4 / 27,3 | 16,3 / 19,2 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 201,8 · 1 | 208,2 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 124 / 0 de 201 (jank 62,3 %, p90 53 ms) | 44 / 0 de 185 (jank 21,7 %, p90 57 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

### P-HU03 · Listado de artistas

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Tiempo hasta ver lista, primera vez / lista, al regresar (ms) | _TODO_ | 1 108 / 756 | 1 404 / 890 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | al entrar a la app: 1 · primera vez: 2 (`/bands`, `/musicians`) · al regresar: **0** | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 36,7 / 9,9 | 31,4 / 8,1 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 3 060 / 6 780 | 5 010 / 7 530 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 87,3 | 93,5 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 12,2 / 32,9 | 15,4 / 20,5 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 210,7 · 1 | 204,0 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 174 / 0 de 261 (jank 68,0 %, p90 42 ms) | 49 / 0 de 251 (jank 26,2 %, p90 53 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

### P-HU04 · Detalle de artista

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Tiempo hasta ver músico / álbum desde el artista / banda (ms) | _TODO_ | 871 / 1 002 / 751 | 1 154 / 1 077 / 977 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | al entrar a la app: 3 · músico: 2 (`/musicians/100`, `/performerprizes`) · álbum: 2 (`/albums/100`, `/collectors`) · banda: 1 (`/bands/101`) | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 39,8 / 10,1 | 32,6 / 7,7 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 4 450 / 9 900 | 6 680 / 10 870 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 101,9 | 100,7 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 15,7 / 42,9 | 15,4 / 28,4 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 212,1 · 1 | 217,9 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 337 / 0 de 489 (jank 69,6 %, p90 28 ms) | 116 / 0 de 475 (jank 24,8 %, p90 34 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

En P-HU04 los toques medidos son toques reales (`adb shell input tap`, ver H-1 del sprint 2), así que el tiempo no incluye el clic de Appium.

### P-HU05 · Listado de coleccionistas

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Tiempo hasta ver lista, primera vez / lista, al regresar (ms) | _TODO_ | 1 000 / 694 | 1 284 / 874 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | al entrar a la app: 1 · primera vez: 1 (`/collectors`) · al buscar: **0** · al regresar: **0** | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 35,3 / 8,5 | 32,9 / 6,3 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 2 580 / 5 030 | 4 190 / 5 670 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 92,2 | 90,1 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 27,1 / 22,9 | 17,4 / 19,4 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 194,7 · 1 | 201,4 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 141 / 0 de 182 (jank 78,0 %, p90 53 ms) | 42 / 0 de 165 (jank 23,3 %, p90 69 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

### P-HU06 · Detalle de coleccionista

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Tiempo hasta ver detalle, primera vez / artista favorito / detalle, segunda vez (ms) | _TODO_ | 902 / 921 / 753 | 1 118 / 1 002 / 976 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | al entrar a la app: 2 · primera vez: 2 (`/collectors/100/albums`, `/collectors/100`) · artista favorito: 3 (`/bands`, `/musicians/100`, `/performerprizes`) · segunda vez: **2** (`/collectors/100/albums`, `/collectors/100`) | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 35,9 / 8,1 | 30,4 / 6,3 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 3 280 / 6 750 | 5 340 / 7 410 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 84,6 | 90,6 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 15,0 / 26,7 | 13,9 / 19,8 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 205,6 · 1 | 211,0 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 211 / 0 de 300 (jank 71,3 %, p90 36 ms) | 58 / 0 de 256 (jank 22,7 %, p90 53 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

La segunda apertura del coleccionista **repite las 2 peticiones** de la primera: el detalle de coleccionista no usa caché (ver H-5).

### P-HU07 · Crear álbum

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Tiempo hasta ver formulario / confirmación de álbum creado / detalle del álbum creado (ms) | _TODO_ | 710 / 1 908 / 1 532 | 926 / 2 132 / 1 672 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | al entrar a la app: 2 · formulario: **0** · guardar: 1 (`POST /albums`) · ver álbum: 1 (`/albums/<id>`) | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 32,4 / 8,9 | 22,3 / 6,0 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 4 710 / 9 200 | 6 880 / 7 870 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 80,4 | 89,8 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 15,1 / 22,3 | 16,7 / 18,6 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 199,6 · 1 | 208,8 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 433 / 0 de 533 (jank 83,0 %, p90 46 ms) | 167 / 0 de 315 (jank 55,0 %, p90 93 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

Guardar hace un solo `POST /albums`, y «Ver álbum» pide solo el álbum creado. El formulario no hace peticiones: los géneros y sellos son valores fijos de la app.

### P-HU08 · Agregar track

| Métrica | DEV-1 | DEV-2 (emulador) | DEV-3 | DEV-4 |
|---|---|---|---|---|
| Tiempo hasta ver detalle del álbum / hoja «Agregar canción» / hoja cerrada tras guardar (ms) | _TODO_ | 990 / 1 572 / 1 352 | 1 209 / 1 753 / 1 605 | _TODO_ |
| Peticiones a la API (proxy) | _TODO_ | al entrar a la app: 2 · detalle: 1 (`/albums/100`) · guardar: 2 (`/albums/100`, `POST /albums/100/tracks`) | Igual que DEV-2 | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | 32,4 / 8,1 | 26,3 / 5,9 | _TODO_ |
| CPU en `main` / en otros hilos (ms) | _TODO_ | 4 620 / 10 070 | 6 190 / 8 320 | _TODO_ |
| Memoria total (PSS) al final (MB) | _TODO_ | 84,5 | 90,9 | _TODO_ |
| Heap Java/Kotlin / nativo al final (MB) | _TODO_ | 14,5 / 26,7 | 16,6 / 20,8 | _TODO_ |
| RSS pico (MB) · Activities vivas al final | _TODO_ | 204,9 · 1 | 212,2 · 1 | _TODO_ |
| Frames lentos / congelados | _TODO_ | 420 / 0 de 693 (jank 60,1 %, p90 32 ms) | 73 / 0 de 392 (jank 18,9 %, p90 38 ms) | _TODO_ |
| ANR / cierres | _TODO_ | 0 / 0 | 0 / 0 | _TODO_ |

Guardar hace el `POST /albums/100/tracks` y recarga solo el detalle de ese álbum (`/albums/100`).

## 5. Comparación entre dispositivos

**Estabilidad.** No hubo ningún ANR, cierre ni frame congelado en las 54 ejecuciones (9 escenarios × 3 corridas × 2 dispositivos). Al final de cada recorrido queda **1 sola Activity viva**.

**Memoria.** El PSS se mantiene entre 80 y 102 MB en los dos dispositivos, sin crecer al navegar. Las HU de escritura (HU07 y HU08) no usan más memoria que las de lectura. En DEV-2 el heap Java del catálogo, del detalle de álbum y de los coleccionistas es mayor (27 a 29 MB, frente a 14 a 17 MB en DEV-3): el emulador tiene más memoria libre y el recolector de basura corre menos.

**Peticiones y caché.** Las peticiones son **idénticas** en los dos dispositivos y en los 9 escenarios. Regresar a HU02, HU03 y HU05, y buscar o filtrar en HU01 y HU05, hace 0 peticiones. La excepción es HU06 (H-5).

**Tiempos.** DEV-2 abre cada pantalla entre 7 % y 25 % más rápido que DEV-3, porque usa la CPU del computador. El orden es el mismo en los dos:

| Operación | DEV-2 (ms) | DEV-3 (ms) |
|---|---|---|
| Arranque en frío | 2 632 | 2 887 |
| Abrir el catálogo | 1 457 | 1 895 |
| Guardar un álbum (hasta la confirmación) | 1 908 | 2 132 |
| Abrir la hoja «Agregar canción» | 1 572 | 1 753 |
| Guardar un track (hasta que se cierra la hoja) | 1 352 | 1 605 |
| Abrir un detalle desde la caché (HU02, segunda vez) | 796 | 934 |

**Frames.** En DEV-3, de gama baja, entre el 15 % y el 30 % de los frames tienen *jank*, salvo P-HU07, con **55 %** (H-6). En DEV-2 el *jank* va de 60 % a 83 % y no se tiene en cuenta. El p90 del catálogo deslizándose sí es parecido en los dos (24 y 20 ms).

**Comparación con el sprint 2 (DEV-1, HU01–HU05).** DEV-1 se midió con otra versión de la app, así que la comparación es orientativa. DEV-3 tarda entre 3 % y 18 % más que DEV-1 en abrir cada pantalla por primera vez (arranque: 2 887 frente a 2 790 ms; catálogo: 1 895 frente a 1 604 ms) y tiene más del doble de *jank*. Las peticiones son las mismas en los 3 dispositivos.

## 6. Hallazgos y defectos

Los hallazgos H-1 a H-4 son del sprint 2 ([SP02 · Perfilamiento › Hallazgos](SP02‐Perfilamiento#6-hallazgos-y-defectos)).

| ID | Escenario | Dispositivo | Hallazgo | Issue |
|---|---|---|---|---|
| H-5 | P-HU06 | DEV-2, DEV-3 | El detalle de coleccionista no usa caché: la segunda apertura repite `GET /collectors/100` y `GET /collectors/100/albums`. Pasa igual en los dos dispositivos. Es candidato a micro-optimización, reutilizando `RepositoryCache` como en el detalle de artista | _Pendiente_ |
| H-6 | P-HU07 | DEV-3 | El 55 % de los frames del formulario de crear álbum tienen *jank* (p90 de 93 ms), el doble que las demás HU en el mismo teléfono. No hay frames congelados. Se revisa con el Profiler de Android Studio (*System Trace*) antes de abrir el issue: los candidatos son los menús de género y sello y la aparición del teclado | _Pendiente_ |
| H-7 | P-HU05, P-HU08 | DEV-3, DEV-2 | Kraken terminó con `SyntaxError: Unexpected end of JSON input` después de que el escenario pasó (corrida 3 de P-HU05 en DEV-3 y corrida 3 de P-HU08 en DEV-2), y `run-profiling.sh` marcó la corrida como fallida. Los datos quedaron completos y coinciden con las otras corridas | — (defecto de la herramienta, no de la app) |

Cada ANR, fuga de memoria o *jank* confirmado se registra como issue con las etiquetas `bug` y `performance` y se enlaza aquí.

## 7. Conclusiones

- **Estabilidad.** Las 8 HU y el onboarding corren sin ANR, cierres ni frames congelados en un teléfono de gama baja con 2 GB de RAM y en el emulador.
- **Memoria.** Estable entre 80 y 102 MB de PSS en todos los recorridos, sin crecer al navegar. Crear álbumes y tracks no aumenta el consumo.
- **Caché.** Funciona en HU01–HU05: volver a una pantalla ya cargada no hace peticiones. HU06 no la usa todavía (H-5).
- **HU de escritura.** Guardar un álbum tarda 2,1 s y guardar un track 1,6 s en DEV-3, con una sola petición de escritura y sin recargar más de lo necesario.
- **Jank.** Es el punto débil en gama baja, sobre todo en el formulario de HU07 (H-6).
- **Pendientes:**
  - medir DEV-1 y DEV-4 (tercer teléfono físico) con el APK del release;
  - abrir los issues de H-5 y H-6;
  - revisar H-6 con el *System Trace*.
