# SP03 · Perfilamiento de la app

**Wine Music (Vinilos)** · Equipo 10 · Sprint 3 (semanas 7 y 8)

Este reporte muestra cuántos recursos consume la app en las **8 HU del MVP** (HU01–HU08) y en el onboarding. Las HU06, HU07 y HU08 se perfilan por primera vez. La metodología y los umbrales están en [SP03 · Estrategia de pruebas › Análisis de desempeño](SP03‐Estrategia‐de‐pruebas#12-análisis-de-desempeño), y el perfilamiento del sprint 2, con la comparación antes/después de las optimizaciones, en [SP02 · Perfilamiento](SP02‐Perfilamiento).

> **Estado (23/11/2026):**
> - **DEV-3** (Motorola moto e20, físico): medido, `develop` @ `a5a1605`.
> - **DEV-2** (emulador, Android 11): medido, `develop` @ `5b24d2d`.
> - **DEV-4** (emulador, Android 8.0): medido, `develop` @ `5b24d2d`. Cubre la versión de Android más antigua de las medidas.
> - **DEV-5** (Motorola moto g13, físico): medido en P-HU06, P-HU07 y P-HU08, `feature/sp3-perfilamiento` @ `5468e92` (mismo código que DEV-3). Ver [DEV-5 y DEV-6](#dev-5-motorola-moto-g13-y-dev-6-emulador-api-36--p-hu06-a-p-hu08).
> - **DEV-6** (emulador, Android 16): medido en P-HU06 a P-HU08, información adicional.
> - **DEV-1** (HONOR 400 Smart, físico): medido el 23/11/2026 en P-ONB y P-HU01 a P-HU08, `develop` @ `a02b09a` (código del release del sprint 3, con los PR de accesibilidad #62 a #67). Sus valores del sprint 2 (HU01–HU05) siguen en [SP02 · Perfilamiento › Resultados por HU](SP02‐Perfilamiento#4-resultados-por-hu).
>
> Los emuladores son **información adicional**: la rúbrica pide 3 teléfonos físicos. Las 8 HU están medidas en 2 de ellos (DEV-1 y DEV-3), y las HU06–HU08 también en el tercero (DEV-5).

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
| DEV-2 | AVD Pixel 3a (`Pixel_3a_API_30_x86`, «Android SDK built for x86») en Android Emulator, GPU del computador (información adicional) | 11 (API 30) | 1,5 GB asignados (1,9 GB visibles) | x86, 6 núcleos virtuales sobre Intel Core i7-8850H 2,6 GHz | 1080 × 2220, 440 dpi | Emulador | Jhon Linares |
| DEV-3 | Motorola moto e20 | 11 (API 30) | 2 GB (1,8 GB visibles para el sistema) | Unisoc T606 (`ums9230`), 8 núcleos, hasta 1,6 GHz | 720 × 1600, 280 dpi | Baja | Jhon Linares |
| DEV-4 | AVD Pixel (`Pixel_API_26`, «Android SDK built for x86», imagen con Google Play) en Android Emulator, GPU del computador (información adicional) | 8.0 (API 26) | 4 GB asignados (3,0 GB visibles) | x86, 4 núcleos virtuales sobre Intel Core i7-8850H 2,6 GHz | 1080 × 1920, 420 dpi | Emulador | Jhon Linares |
| DEV-5 | Motorola moto g13 (P-HU06 a P-HU08) | 14 (API 34) | 4 GB (3,7 GB visibles para el sistema) | MediaTek Helio G85 (MT6769), 8 núcleos, hasta 2,0 GHz | 720 × 1600, 280 dpi | Media-baja | Jesús Quesada |
| DEV-6 | AVD `Medium_Phone_API_36.1` («sdk_gphone64_arm64») en Android Emulator, Apple Silicon (información adicional, P-HU06 a P-HU08) | 16 (API 36) | 1,9 GB visibles | ARM64, 1 núcleo virtual | 1080 × 2400, 420 dpi | Emulador | Jesús Quesada |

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
- **Build:** debug de `develop` con HU01 a HU08. DEV-3 midió `a5a1605`, y DEV-2 y DEV-4 midieron `5b24d2d`, que además corrige D-07 (el intérprete del álbum abre el detalle del artista). Ese cambio no toca ningún recorrido medido.
- **Repeticiones:** 3 corridas por escenario; cada valor de las tablas es la **mediana**.
- **Dispositivo:** con un solo dispositivo conectado. En la corrida de DEV-2 el moto e20 seguía enchufado, así que `adb devices` se filtró con `ANDROID_SERIAL=emulator-5554` para que Kraken solo viera el emulador.
- **Carpeta de resultados:** los dos emuladores se reportan con el mismo modelo («Android SDK built for x86»). DEV-4 se corrió con `PROFILE_DEVICE_NAME=Android-SDK-built-for-x86-API26` para que sus resultados no reemplacen los de DEV-2.
- **Repeticiones en DEV-4:** P-HU08 (3 corridas) y P-HU04 (1 corrida) se repitieron después de corregir el paso de desplazamiento de Kraken (H-8).

```bash
e2e/profiling/build-apks.sh              # apk/despues.apk con la rama actual
e2e/profiling/run-profiling.sh despues   # 3 corridas de cada escenario
```

Los datos crudos están en `e2e/profiling/results/despues/<modelo>/<escenario>-run<N>.json` (`moto-e20/`, `Android-SDK-built-for-x86/` y `Android-SDK-built-for-x86-API26/`), y el resumen con mínimos y máximos en `e2e/profiling/results/summary.md`.

**Límites del método:**
- Se mide un build **debug**, que no pasa por R8: los valores absolutos de CPU y *jank* son peores que en un release.
- En los emuladores (DEV-2 y DEV-4) el dibujo pasa por la GPU del computador, así que su *jank* **no es representativo**.
- DEV-2, DEV-3 y DEV-4 no reportan la memoria de gráficos en `dumpsys meminfo` (sale 0 MB). Por eso su PSS no es comparable con el de DEV-1, que sí la incluye (unos 18 MB).
- Android 8 (DEV-4) cuenta el PSS de otra forma: sale casi la mitad que en Android 11 con el mismo APK. Sirve para ver si la memoria crece al navegar, no para comparar el valor absoluto con los demás.
- Cada mediana se calcula por separado: los frames lentos y los dibujados pueden venir de corridas distintas.
- En la tabla de peticiones, «al entrar a la app» son las llamadas de la pantalla de inicio (catálogo o coleccionistas) antes del recorrido medido.

## 4. Resultados por HU

### P-ONB · Onboarding

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Arranque en frío hasta el primer frame (ms) | 2 702 | 2 632 | 2 887 | 2 243 |
| Tiempo hasta ver lista de coleccionistas / catálogo (ms) | 1 118 / 1 413 | 1 252 / 1 028 | 1 662 / 1 294 | 1 319 / 1 102 |
| Peticiones a la API (proxy) | Igual que DEV-2 | 2 (`/albums`, `/collectors`) | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 25,5 / 5,5 | 34,1 / 10,5 | 24,3 / 8,0 | 41,0 / 12,6 |
| CPU en `main` / en otros hilos (ms) | 2 290 / 2 070 | 1 720 / 3 570 | 2 690 / 4 050 | 1 740 / 2 290 |
| Memoria total (PSS) al final (MB) | 110,8 | 87,1 | 93,8 | 46,8 |
| Heap Java/Kotlin / nativo al final (MB) | 16,7 / 19,1 | 20,5 / 25,1 | 13,6 / 24,4 | 9,3 / 7,0 |
| RSS pico (MB) · Activities vivas al final | 207,3 · 1 | 190,6 · 1 | 208,5 · 1 | 122,0 · 1 |
| Frames lentos / congelados | 49 / 0 de 118 (jank 14,4 %, p90 44 ms) | 95 / 0 de 116 (jank 81,9 %, p90 53 ms) | 28 / 0 de 97 (jank 29,9 %, p90 101 ms) | 72 / 0 de 134 (jank 48,3 %, p90 40 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

### P-HU01 · Catálogo de álbumes

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Tiempo hasta ver catálogo (ms) | 1 833 | 1 457 | 1 895 | 1 446 |
| Peticiones a la API (proxy) | Igual que DEV-2 | al entrar a la app: 1 · al buscar y filtrar: **0** | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 27,3 / 3,7 | 33,2 / 6,3 | 33,8 / 5,8 | 56,1 / 8,0 |
| CPU en `main` / en otros hilos (ms) | 4 480 / 3 850 | 3 280 / 7 380 | 5 610 / 9 490 | 3 270 / 5 160 |
| Memoria total (PSS) al final (MB) | 110,5 | 101,4 | 91,0 | 51,2 |
| Heap Java/Kotlin / nativo al final (MB) | 16,3 / 15,2 | 28,6 / 30,6 | 13,7 / 19,3 | 11,6 / 8,6 |
| RSS pico (MB) · Activities vivas al final | 210,6 · 1 | 204,2 · 1 | 204,0 · 1 | 132,7 · 1 |
| Frames lentos / congelados | 68 / 0 de 432 (jank 3,7 %, p90 24 ms) | 391 / 0 de 513 (jank 74,9 %, p90 24 ms) | 78 / 0 de 548 (jank 14,8 %, p90 20 ms) | 160 / 0 de 485 (jank 39,6 %, p90 25 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

### P-HU02 · Detalle de álbum

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Tiempo hasta ver detalle, primera vez / detalle, segunda vez (ms) | 1 510 / 847 | 952 / 796 | 1 141 / 934 | 779 / 837 |
| Peticiones a la API (proxy) | Igual que DEV-2 | al entrar a la app: 1 · primera vez: 2 (`/albums/100`, `/collectors`) · segunda vez: **0** | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 28,8 / 4,7 | 36,3 / 8,9 | 29,7 / 6,7 | 55,5 / 12,4 |
| CPU en `main` / en otros hilos (ms) | 4 610 / 3 310 | 2 750 / 5 920 | 4 210 / 5 730 | 2 930 / 4 340 |
| Memoria total (PSS) al final (MB) | 112,8 | 99,1 | 90,5 | 51,6 |
| Heap Java/Kotlin / nativo al final (MB) | 19,4 / 16,2 | 29,4 / 27,3 | 16,3 / 19,2 | 10,2 / 9,2 |
| RSS pico (MB) · Activities vivas al final | 211,2 · 1 | 201,8 · 1 | 208,2 · 1 | 132,8 · 1 |
| Frames lentos / congelados | 28 / 0 de 219 (jank 9,5 %, p90 22 ms) | 124 / 0 de 201 (jank 62,3 %, p90 53 ms) | 44 / 0 de 185 (jank 21,7 %, p90 57 ms) | 117 / 0 de 202 (jank 50,4 %, p90 46 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

### P-HU03 · Listado de artistas

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Tiempo hasta ver lista, primera vez / lista, al regresar (ms) | 1 259 / 681 | 1 108 / 756 | 1 404 / 890 | 917 / 681 |
| Peticiones a la API (proxy) | Igual que DEV-2 | al entrar a la app: 1 · primera vez: 2 (`/bands`, `/musicians`) · al regresar: **0** | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 24,4 / 4,9 | 36,7 / 9,9 | 31,4 / 8,1 | 56,4 / 13,2 |
| CPU en `main` / en otros hilos (ms) | 5 070 / 3 230 | 3 060 / 6 780 | 5 010 / 7 530 | 3 360 / 4 760 |
| Memoria total (PSS) al final (MB) | 108,7 | 87,3 | 93,5 | 49,0 |
| Heap Java/Kotlin / nativo al final (MB) | 16,5 / 15,7 | 12,2 / 32,9 | 15,4 / 20,5 | 10,0 / 8,6 |
| RSS pico (MB) · Activities vivas al final | 209,9 · 1 | 210,7 · 1 | 204,0 · 1 | 129,9 · 1 |
| Frames lentos / congelados | 32 / 0 de 248 (jank 10,8 %, p90 24 ms) | 174 / 0 de 261 (jank 68,0 %, p90 42 ms) | 49 / 0 de 251 (jank 26,2 %, p90 53 ms) | 112 / 7 de 276 (jank 56,9 %, p90 36 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

### P-HU04 · Detalle de artista

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Tiempo hasta ver músico / álbum desde el artista / banda (ms) | 935 / 640 / 829 | 871 / 1 002 / 751 | 1 154 / 1 077 / 977 | 929 / 682 / 786 |
| Peticiones a la API (proxy) | Igual que DEV-2 | al entrar a la app: 3 · músico: 2 (`/musicians/100`, `/performerprizes`) · álbum: 2 (`/albums/100`, `/collectors`) · banda: 1 (`/bands/101`) | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 29,3 / 4,8 | 39,8 / 10,1 | 32,6 / 7,7 | 51,8 / 10,7 |
| CPU en `main` / en otros hilos (ms) | 5 790 / 4 010 | 4 450 / 9 900 | 6 680 / 10 870 | 5 020 / 6 110 |
| Memoria total (PSS) al final (MB) | 118,6 | 101,9 | 100,7 | 54,0 |
| Heap Java/Kotlin / nativo al final (MB) | 22,0 / 19,3 | 15,7 / 42,9 | 15,4 / 28,4 | 12,2 / 9,1 |
| RSS pico (MB) · Activities vivas al final | 213,7 · 1 | 212,1 · 1 | 217,9 · 1 | 129,9 · 1 |
| Frames lentos / congelados | 37 / 0 de 328 (jank 9,8 %, p90 18 ms) | 337 / 0 de 489 (jank 69,6 %, p90 28 ms) | 116 / 0 de 475 (jank 24,8 %, p90 34 ms) | 239 / 0 de 760 (jank 32,6 %, p90 27 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

En P-HU04 los toques medidos son toques reales (`adb shell input tap`, ver H-1 del sprint 2), así que el tiempo no incluye el clic de Appium.

### P-HU05 · Listado de coleccionistas

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Tiempo hasta ver lista, primera vez / lista, al regresar (ms) | 1 196 / 711 | 1 000 / 694 | 1 284 / 874 | 1 200 / 674 |
| Peticiones a la API (proxy) | Igual que DEV-2 | al entrar a la app: 1 · primera vez: 1 (`/collectors`) · al buscar: **0** · al regresar: **0** | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 28,1 / 4,8 | 35,3 / 8,5 | 32,9 / 6,3 | 51,4 / 11,8 |
| CPU en `main` / en otros hilos (ms) | 4 640 / 3 150 | 2 580 / 5 030 | 4 190 / 5 670 | 2 960 / 3 600 |
| Memoria total (PSS) al final (MB) | 112,2 | 92,2 | 90,1 | 49,2 |
| Heap Java/Kotlin / nativo al final (MB) | 20,4 / 15,9 | 27,1 / 22,9 | 17,4 / 19,4 | 10,7 / 8,5 |
| RSS pico (MB) · Activities vivas al final | 210,5 · 1 | 194,7 · 1 | 201,4 · 1 | 127,8 · 1 |
| Frames lentos / congelados | 39 / 0 de 195 (jank 11,8 %, p90 44 ms) | 141 / 0 de 182 (jank 78,0 %, p90 53 ms) | 42 / 0 de 165 (jank 23,3 %, p90 69 ms) | 92 / 11 de 171 (jank 82,5 %, p90 65 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

### P-HU06 · Detalle de coleccionista

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Tiempo hasta ver detalle, primera vez / artista favorito / detalle, segunda vez (ms) | 1 065 / 811 / 877 | 902 / 921 / 753 | 1 118 / 1 002 / 976 | 992 / 626 / 809 |
| Peticiones a la API (proxy) | Igual que DEV-2 | al entrar a la app: 2 · primera vez: 2 (`/collectors/100/albums`, `/collectors/100`) · artista favorito: 3 (`/bands`, `/musicians/100`, `/performerprizes`) · segunda vez: **2** (`/collectors/100/albums`, `/collectors/100`) | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 24,4 / 4,6 | 35,9 / 8,1 | 30,4 / 6,3 | 50,5 / 10,7 |
| CPU en `main` / en otros hilos (ms) | 6 470 / 4 160 | 3 280 / 6 750 | 5 340 / 7 410 | 3 490 / 4 920 |
| Memoria total (PSS) al final (MB) | 113,9 | 84,6 | 90,6 | 52,5 |
| Heap Java/Kotlin / nativo al final (MB) | 18,1 / 16,9 | 15,0 / 26,7 | 13,9 / 19,8 | 11,6 / 10,4 |
| RSS pico (MB) · Activities vivas al final | 213,8 · 1 | 205,6 · 1 | 211,0 · 1 | 136,2 · 1 |
| Frames lentos / congelados | 47 / 0 de 314 (jank 10,6 %, p90 26 ms) | 211 / 0 de 300 (jank 71,3 %, p90 36 ms) | 58 / 0 de 256 (jank 22,7 %, p90 53 ms) | 132 / 3 de 288 (jank 50,9 %, p90 44 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

La segunda apertura del coleccionista **repite las 2 peticiones** de la primera: el detalle de coleccionista no usa caché (ver H-5).

### P-HU07 · Crear álbum

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Tiempo hasta ver formulario / confirmación de álbum creado / detalle del álbum creado (ms) | 966 / 2 095 / 1 614 | 710 / 1 908 / 1 532 | 926 / 2 132 / 1 672 | 709 / 1 997 / 1 821 |
| Peticiones a la API (proxy) | Igual que DEV-2 | al entrar a la app: 2 · formulario: **0** · guardar: 1 (`POST /albums`) · ver álbum: 1 (`/albums/<id>`) | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 22,7 / 5,2 | 32,4 / 8,9 | 22,3 / 6,0 | 43,8 / 10,4 |
| CPU en `main` / en otros hilos (ms) | 9 810 / 5 620 | 4 710 / 9 200 | 6 880 / 7 870 | 4 760 / 5 530 |
| Memoria total (PSS) al final (MB) | 115,1 | 80,4 | 89,8 | 54,1 |
| Heap Java/Kotlin / nativo al final (MB) | 17,6 / 17,8 | 15,1 / 22,3 | 16,7 / 18,6 | 11,4 / 9,9 |
| RSS pico (MB) · Activities vivas al final | 215,1 · 1 | 199,6 · 1 | 208,8 · 1 | 131,3 · 1 |
| Frames lentos / congelados | 203 / 0 de 533 (jank 14,8 %, p90 46 ms) | 433 / 0 de 533 (jank 83,0 %, p90 46 ms) | 167 / 0 de 315 (jank 55,0 %, p90 93 ms) | 324 / 1 de 532 (jank 61,8 %, p90 48 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

Guardar hace un solo `POST /albums`, y «Ver álbum» pide solo el álbum creado. El formulario no hace peticiones: los géneros y sellos son valores fijos de la app.

### P-HU08 · Agregar track

| Métrica | DEV-1 | DEV-2 (emulador API 30) | DEV-3 | DEV-4 (emulador API 26) |
|---|---|---|---|---|
| Tiempo hasta ver detalle del álbum / hoja «Agregar canción» / hoja cerrada tras guardar (ms) | 1 070 / 1 993 / 1 314 | 990 / 1 572 / 1 352 | 1 209 / 1 753 / 1 605 | 805 / 1 165 / 996 |
| Peticiones a la API (proxy) | Igual que DEV-2 | al entrar a la app: 2 · detalle: 1 (`/albums/100`) · guardar: 2 (`/albums/100`, `POST /albums/100/tracks`) | Igual que DEV-2 | Igual que DEV-2 |
| CPU pico / promedio (%) | 22,6 / 4,5 | 32,4 / 8,1 | 26,3 / 5,9 | 44,1 / 9,4 |
| CPU en `main` / en otros hilos (ms) | 7 240 / 4 500 | 4 620 / 10 070 | 6 190 / 8 320 | 4 970 / 5 840 |
| Memoria total (PSS) al final (MB) | 118,9 | 84,5 | 90,9 | 52,9 |
| Heap Java/Kotlin / nativo al final (MB) | 21,0 / 17,7 | 14,5 / 26,7 | 16,6 / 20,8 | 9,6 / 9,7 |
| RSS pico (MB) · Activities vivas al final | 216,2 · 1 | 204,9 · 1 | 212,2 · 1 | 134,2 · 1 |
| Frames lentos / congelados | 141 / 0 de 413 (jank 8,3 %, p90 26 ms) | 420 / 0 de 693 (jank 60,1 %, p90 32 ms) | 73 / 0 de 392 (jank 18,9 %, p90 38 ms) | 180 / 0 de 781 (jank 25,5 %, p90 27 ms) |
| ANR / cierres | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

Guardar hace el `POST /albums/100/tracks` y recarga solo el detalle de ese álbum (`/albums/100`).

### DEV-5 (Motorola moto g13) y DEV-6 (emulador API 36) · P-HU06 a P-HU08

Medido el 21/11/2026. DEV-5 es **el segundo teléfono físico** con las HU del sprint 3, que hasta entonces solo se habían medido en DEV-3; DEV-6 es información adicional.

- **Build:** debug de `feature/sp3-perfilamiento` @ `5468e92`, con HU01–HU08. Es el mismo código que midió DEV-3.
- **Backend:** BackVynils local, con `api.base.url=http://localhost:3000/` y `adb reverse tcp:3000`.
- **Suite:** `PROFILE_FEATURES="P-HU06 P-HU07 P-HU08" e2e/profiling/run-profiling.sh despues`, 3 corridas por escenario. Cada valor es la mediana.
- Durante las corridas en DEV-5 **Accessibility Scanner estaba apagado**, para que el servicio de accesibilidad no sumara CPU ni interfiriera con los toques de Kraken.
- Con los dos dispositivos conectados, `adb devices` se filtró para que Kraken viera uno a la vez.

**Tiempos y peticiones (mediana de 3 corridas; entre paréntesis, DEV-3 · DEV-6)**

| Escenario | Tiempo hasta ver cada pantalla en DEV-5 (ms) | Peticiones a la API (igual en los 3 dispositivos) |
|---|---|---|
| P-HU06 | Detalle, primera vez **1 118** (1 118 · 688) · artista favorito 808 (1 002 · 195) · detalle, segunda vez 785 (976 · 575) | Primera vez: 2 · artista: 3 · segunda vez: **2** |
| P-HU07 | Formulario 1 347 (926 · 202) · confirmación de álbum creado 2 079 (2 132 · 1 629) · detalle del álbum creado 1 642 (1 672 · 1 375) | Formulario: 0 · guardar: 1 · ver álbum: 1 |
| P-HU08 | Detalle del álbum 1 217 (1 209 · 241) · hoja «Agregar canción» 2 016 (1 753 · 1 617) · hasta que la hoja se cierra al guardar 1 225 (1 605 · 755) | Detalle: 1 · guardar: 2 |

**Recursos en DEV-5 (mediana de 3 corridas)**

| Escenario | CPU pico / promedio (%) | CPU en `main` / en otros hilos (ms) | PSS al final (MB) | Gráficos (MB) | Heap Java (MB) | RSS pico (MB) | Frames lentos / dibujados | Jank (%) | p90 / p99 (ms) | Congelados (> 700 ms) | ANR / cierres |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P-HU06 | 52,2 / 7,4 | 7 860 / 7 450 | 158,0 | 61,9 | 15,9 | 237,0 | 85 / 484 | 7,9 | 32 / 250 | 1 | 0 / 0 |
| P-HU07 | 41,0 / 7,1 | 10 540 / 7 940 | 171,4 | 67,1 | 21,6 | 247,2 | 143 / 600 | 13,5 | 73 / 300 | 0 | 0 / 0 |
| P-HU08 | 50,4 / 6,7 | 9 010 / 8 510 | 170,5 | 67,3 | 21,2 | 243,2 | 136 / 697 | 6,7 | 30 / 300 | 2 | 0 / 0 |

**Recursos en DEV-6 (mediana de 3 corridas)**

| Escenario | CPU pico / promedio (%) | PSS al final (MB) | Heap Java (MB) | RSS pico (MB) | Frames lentos / dibujados | Jank (%) | p90 / p99 (ms) | ANR / cierres |
|---|---|---|---|---|---|---|---|---|
| P-HU06 | 61,9 / 14,3 | 111,3 | 20,3 | 215,2 | 175 / 314 | 11,8 | 32 / 105 | 0 / 0 |
| P-HU07 | 66,2 / 16,8 | 108,5 | 18,7 | 211,8 | 210 / 376 | 16,0 | 46 / 150 | 0 / 0 |
| P-HU08 | 61,5 / 14,9 | 107,5 | 19,8 | 215,0 | 222 / 406 | 10,3 | 32 / 101 | 0 / 0 |

**Lectura.**

- **ANR y estabilidad:** 0 ANR y 0 cierres en las 18 ejecuciones (3 escenarios × 3 corridas × 2 dispositivos). Queda 1 sola Activity viva al final de cada recorrido. En DEV-6, la corrida 3 de P-HU06 terminó con el mismo `SyntaxError: Unexpected end of JSON input` del reporte HTML de Kraken que se vio en DEV-2 y DEV-3 (H-7): el escenario pasó sus 26 pasos y guardó sus datos, que coinciden con las otras dos corridas.
- **Memoria:** el PSS de DEV-5 (158 a 171 MB) es mayor que el de DEV-3 (unos 90 MB) porque este teléfono **sí reporta la memoria de gráficos** (62 a 67 MB). Sin ella, queda entre 96 y 104 MB, en el mismo rango que DEV-3. El heap Java (16 a 22 MB) es igual en los tres dispositivos, y no crece entre corridas.
- **Frames:** DEV-5 tiene entre **6,7 % y 13,5 % de jank**, frente a 18,9 % a 55 % en DEV-3. Esto confirma que el 55 % de P-HU07 en DEV-3 viene de la gama baja de ese teléfono (1,8 GB de RAM y CPU de 1,6 GHz), no del formulario. En DEV-5, P-HU07 sigue siendo el recorrido con más jank: el teclado y los menús desplegables de género y sello redibujan el formulario.
- **Frames congelados:** P-HU06 tuvo 1 y P-HU08 tuvo 2 frames de más de 700 ms. Son pocos (1 o 2 de entre 484 y 697 frames) y no aparecen en DEV-3 ni en DEV-6; para saber en qué paso ocurren hace falta un *System Trace* con el Profiler de Android Studio en este teléfono.
- **Caché de HU06:** igual que en DEV-3 y DEV-2, abrir el mismo coleccionista por segunda vez repite `/collectors/100` y `/collectors/100/albums`. Es el hallazgo H-5. Aun así, la segunda apertura es 30 % más rápida (785 ms frente a 1 118 ms) con las mismas peticiones.
- **Tiempos:** abrir el detalle de coleccionista tarda lo mismo en DEV-5 y DEV-3 (1 118 ms). En HU07, el formulario abre más lento en DEV-5 (1 347 ms frente a 926 ms), pero guardar es un poco más rápido (2 079 ms frente a 2 132 ms). DEV-6 corre sobre la CPU del computador y sus tiempos son orientativos.

Los datos crudos están en `e2e/profiling/results/despues/moto-g13/` y `e2e/profiling/results/despues/sdk_gphone64_arm64/` del repositorio de la app, y el resumen con mínimos y máximos en `e2e/profiling/results/summary.md`.

## 5. Comparación entre dispositivos

**Estabilidad.** No hubo ningún ANR ni cierre en las 108 ejecuciones (9 escenarios × 3 corridas × 4 dispositivos: DEV-1 a DEV-4), y al final de cada recorrido queda **1 sola Activity viva**. DEV-1, DEV-2 y DEV-3 no tuvieron frames congelados. En DEV-4 aparecieron 22 frames congelados, todos en la ronda 1 de P-HU03, P-HU05, P-HU06 y P-HU07. Esa ronda corrió en los primeros minutos tras arrancar el emulador, con Google Play Services trabajando en segundo plano. En las rondas 2 y 3 no hubo ninguno, y la mediana es 0 en todos los escenarios.

**Memoria.** El PSS se mantiene entre 108 y 119 MB en DEV-1 (que, como DEV-5, sí suma la memoria de gráficos: unos 19 MB), entre 80 y 102 MB en DEV-2 y DEV-3, y entre 47 y 54 MB en DEV-4 (Android 8 lo cuenta distinto, ver límites del método), sin crecer al navegar en ninguno. Las HU de escritura (HU07 y HU08) no usan más memoria que las de lectura. En DEV-2 el heap Java del catálogo, del detalle de álbum y de los coleccionistas es mayor (27 a 29 MB, frente a 14 a 17 MB en DEV-3): el emulador tiene más memoria libre y el recolector de basura corre menos.

**Peticiones y caché.** Las peticiones son **idénticas** en los cuatro dispositivos y en los 9 escenarios, también en Android 8 y en Android 15. Regresar a HU02, HU03 y HU05, y buscar o filtrar en HU01 y HU05, hace 0 peticiones. La excepción es HU06 (H-5).

**Tiempos.** DEV-2 abre cada pantalla entre 7 % y 25 % más rápido que DEV-3, porque usa la CPU del computador. DEV-4 es aún más rápido en el arranque y en HU08, y queda al nivel de DEV-2 en el catálogo, HU02 y HU07. DEV-1 (gama media) arranca y guarda más rápido que DEV-3, pero abre la hoja «Agregar canción» más lento (1 993 ms):

| Operación | DEV-1 (ms) | DEV-2 (ms) | DEV-3 (ms) | DEV-4 (ms) |
|---|---|---|---|---|
| Arranque en frío | 2 702 | 2 632 | 2 887 | 2 243 |
| Abrir el catálogo | 1 833 | 1 457 | 1 895 | 1 446 |
| Guardar un álbum (hasta la confirmación) | 2 095 | 1 908 | 2 132 | 1 997 |
| Abrir la hoja «Agregar canción» | 1 993 | 1 572 | 1 753 | 1 165 |
| Guardar un track (hasta que se cierra la hoja) | 1 314 | 1 352 | 1 605 | 996 |
| Abrir un detalle desde la caché (HU02, segunda vez) | 847 | 796 | 934 | 837 |

La app no se comporta peor en Android 8: ningún tiempo de DEV-4 es más lento que el del teléfono de gama baja (DEV-3).

**Frames.** En DEV-1, de gama media, el *jank* va de **3,7 % (catálogo) a 14,8 % (formulario de HU07)**, sin frames congelados. En DEV-3, de gama baja, entre el 15 % y el 30 % de los frames tienen *jank*, salvo P-HU07, con **55 %** (H-6). En los emuladores el *jank* va de 60 % a 83 % (DEV-2) y de 26 % a 83 % (DEV-4), y no se tiene en cuenta. El p90 del catálogo deslizándose sí es parecido en los dos (24 y 20 ms).

**Comparación con el sprint 2 (DEV-1, HU01–HU05).** En DEV-1, el build del sprint 3 arranca en 2 702 ms (2 790 ms en el sprint 2) y abre el catálogo en 1 833 ms (1 604 ms en el sprint 2), con las mismas peticiones y sin ANR. Frente al DEV-1 del sprint 2, que se midió con otra versión de la app (comparación orientativa): DEV-3 tarda entre 3 % y 18 % más que DEV-1 en abrir cada pantalla por primera vez (arranque: 2 887 frente a 2 790 ms; catálogo: 1 895 frente a 1 604 ms) y tiene más del doble de *jank*. Las peticiones son las mismas en los 3 dispositivos.

## 6. Hallazgos y defectos

Los hallazgos H-1 a H-4 son del sprint 2 ([SP02 · Perfilamiento › Hallazgos](SP02‐Perfilamiento#6-hallazgos-y-defectos)).

| ID | Escenario | Dispositivo | Hallazgo | Issue |
|---|---|---|---|---|
| H-5 | P-HU06 | DEV-1 a DEV-6 | El detalle de coleccionista no usa caché: la segunda apertura repite `GET /collectors/100` y `GET /collectors/100/albums`. Pasa igual en los seis dispositivos. Es candidato a micro-optimización, reutilizando `RepositoryCache` como en el detalle de artista | _Pendiente_ |
| H-6 | P-HU07 | DEV-3 | El 55 % de los frames del formulario de crear álbum tienen *jank* (p90 de 93 ms), el doble que las demás HU en el mismo teléfono. En DEV-5 (gama media-baja) baja a 13,5 % y en DEV-1 (gama media) a 14,8 %, así que depende sobre todo de la gama del teléfono; aun así, en DEV-1 y DEV-5 sigue siendo el recorrido con más *jank*. No hay frames congelados. Se revisa con el Profiler de Android Studio (*System Trace*) antes de abrir el issue: los candidatos son los menús de género y sello y la aparición del teclado | _Pendiente_ |
| H-7 | P-HU05, P-HU06, P-HU08 | DEV-2, DEV-3, DEV-6 | Kraken terminó con `SyntaxError: Unexpected end of JSON input` después de que el escenario pasó (corrida 3 de P-HU05 en DEV-3, corrida 3 de P-HU08 en DEV-2 y corrida 3 de P-HU06 en DEV-6), y `run-profiling.sh` marcó la corrida como fallida. Los datos quedaron completos y coinciden con las otras corridas | — (defecto de la herramienta, no de la app) |
| H-8 | Todos, P-HU04, P-HU08 | DEV-4 | Dos fallas de la suite en Android 8, ninguna de la app. **(a)** Limpiar logcat (`logcat -b all -c`) mientras Appium lo lee falla con «failed to clear the 'main' log» y corta la sesión de Appium. Ahora, por debajo de API 28 no se limpia logcat y las lecturas se filtran desde la hora de inicio del escenario (`logcat -T`). **(b)** `UiScrollable.scrollIntoView` se detiene tras el primer desplazamiento en las listas de Compose, así que no llegaba al track nuevo de P-HU08 ni, una vez, a Rubén Blades en P-HU04. Se comprobó a mano que el track sí aparece. Ahora los pasos «I scroll to…» de Kraken deslizan con `adb shell input swipe` cuando `UiScrollable` no encuentra el elemento. Además, Android 8 no tiene `nproc`, y la suite contaba 1 núcleo en vez de 4: los porcentajes de CPU se corrigieron dividiendo entre 4 | — (defectos de la herramienta, corregidos en `e2e/profiling` y `e2e/kraken`) |
| H-9 | P-HU06, P-HU07, P-HU08 | DEV-1 | En la primera ronda del 23/11, los toques sobre la fila de Manolo Bellon, «Crear álbum» y «Agregar track» llegaban a la app pero no abrían nada, en las 3 corridas y también a mano. `e2e/profiling/diagnose-tap.sh` confirmó que los límites del elemento eran correctos y que no había nada encima. Para descartar la app se compilaron con `e2e/profiling/build-bisect-apks.sh` los APK de `a5a1605` (antes de los PR de accesibilidad), `f7a042a` (#62), `fed7034` (#65) y `bc91609` (#67): en los 4 los tres toques funcionaron. Después de cerrar el servidor de UiAutomator2 que deja Appium y la app de Nequi, que estaba en primer plano, la segunda ronda pasó 9 de 9. La causa más probable es el estado del teléfono tras la primera ronda (servicio de automatización conectado), no el código | — (entorno de prueba, no de la app) |

Cada ANR, fuga de memoria o *jank* confirmado se registra como issue con las etiquetas `bug` y `performance` y se enlaza aquí.

## 7. Conclusiones

- **Estabilidad.** Las 8 HU y el onboarding corren sin ANR ni cierres en un teléfono de gama media con Android 15, en uno de gama baja con 2 GB de RAM y en emuladores con Android 11 y Android 8.0.
- **Memoria.** Estable entre 80 y 102 MB de PSS en Android 11 (entre 47 y 54 MB en Android 8), sin crecer al navegar. Crear álbumes y tracks no aumenta el consumo.
- **Versiones de Android.** En Android 8.0 la app hace las mismas peticiones y sus tiempos están en el rango de los demás dispositivos.
- **Caché.** Funciona en HU01–HU05: volver a una pantalla ya cargada no hace peticiones. HU06 no la usa todavía (H-5).
- **HU de escritura.** Guardar un álbum tarda 2,1 s y guardar un track 1,6 s en DEV-3, con una sola petición de escritura y sin recargar más de lo necesario.
- **Jank.** Es el punto débil en gama baja, sobre todo en el formulario de HU07 (H-6).
- **Pendientes:**
  - abrir los issues de H-5 y H-6;
  - revisar H-6 con el *System Trace*.
