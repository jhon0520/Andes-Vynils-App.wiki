# SP02 · Perfilamiento de la app

**Wine Music (Vinilos)** · Equipo 10 · Sprint 2

Este reporte muestra cuántos recursos consume la app en las HU de las iteraciones 1 y 2 (HU01–HU05) y en el onboarding, medidos en **3 dispositivos físicos distintos**. La metodología y los umbrales están en [SP02 · Estrategia de pruebas › Análisis de desempeño](SP02‐Estrategia‐de‐pruebas#12-análisis-de-desempeño).

> **Estado (14/11/2026):** DEV-1 ya tiene los resultados del build «después», con 3 corridas por escenario. Falta:
> - la columna «antes» de la sección 5 (`run-profiling.sh antes`);
> - las columnas DEV-2 y DEV-3, que llena cada compañero en su teléfono con el mismo script.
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
| DEV-2 | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ |
| DEV-3 | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ |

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
| P-HU05 | Coleccionistas | Abrir la pestaña Coleccionistas → ir a Álbumes → **regresar a Coleccionistas** (prueba la caché) |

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
| Peticiones a la API | Log de OkHttp en logcat (`--> GET`). Las portadas las descarga Coil y no se cuentan aquí |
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

Valores de la rama `feature/sp2-desempeno` (después de las optimizaciones, con HU04 y #41 integrados), en DEV-1.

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
| Tiempo hasta ver el detalle (ms) | No medido (H-1) | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | No medido (H-1) | _TODO_ | _TODO_ |
| Memoria al final (MB) | No medido (H-1) | _TODO_ | _TODO_ |
| ANR | 0 (sin cierres) | _TODO_ | _TODO_ |

### P-HU05 · Listado de coleccionistas

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver la lista, primera vez / al regresar (ms) | 1 107 / 700 | _TODO_ | _TODO_ |
| Peticiones la primera vez / al regresar (esperado: 0) | 1 (`/collectors`) / **0** | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | 24,0 / 5,1 | _TODO_ | _TODO_ |
| Memoria total (PSS) al final (MB) | 113,8 | _TODO_ | _TODO_ |
| Frames lentos / congelados (de 180) | 29 / 0 (jank 11,2 %) | _TODO_ | _TODO_ |
| ANR | 0 | _TODO_ | _TODO_ |

**Comparación entre HU (DEV-1):** la memoria se mantiene entre 113,8 y 116,1 MB de PSS y el heap Java entre 16 y 22 MB en todos los recorridos. Al final siempre queda **1 sola Activity viva** y el RSS pico no pasa de 210 MB. Al navegar no se acumula memoria.

## 5. Antes y después de las optimizaciones

Se comparan el mismo recorrido y el mismo dispositivo: `develop` antes de los cambios (commit `8921089`) frente a `feature/sp2-desempeno`. Se hace al menos en el dispositivo de gama más baja de los tres. Si DEV-2 o DEV-3 son de menor gama que DEV-1, la comparación se repite en ese teléfono.

| Escenario | Métrica | Antes | Después (DEV-1) | Cambio esperado y por qué |
|---|---|---|---|---|
| P-HU02 | Peticiones al abrir el mismo álbum por segunda vez | _TODO_ | **0** | Antes, 2. Con la caché, el detalle y `/collectors` no se vuelven a pedir |
| P-HU03 | Peticiones al regresar a Artistas | _TODO_ | **0** | Antes, 2. `/musicians` y `/bands` salen de la caché |
| P-HU05 | Peticiones al regresar a Coleccionistas | _TODO_ | **0** | Antes, 1. `/collectors` sale de la caché |
| P-HU02 | Tiempo hasta ver el detalle la segunda vez (ms) | _TODO_ | 799 | Baja, porque no espera la red |
| P-HU01 | CPU en el hilo `main` durante el recorrido (ms) | _TODO_ | 4 540 | Baja: el mapeo pasa a IO y el orden a Default |
| P-HU01 | Memoria nativa / gráficos con las portadas en pantalla (MB) | _TODO_ | 18,8 / 18,7 | Baja: portadas en RGB_565, que usan 2 bytes por píxel en lugar de 4 |
| P-HU01 | Frames lentos durante el recorrido | _TODO_ | 56 de 402 | Bajan si sale trabajo del hilo `main` |

La tabla completa, con todas las métricas, la genera `e2e/profiling/summarize.js` en `results/summary.md` cuando existen los dos builds del mismo modelo.

## 6. Hallazgos y defectos

| ID | Escenario | Dispositivo | Hallazgo | Issue |
|---|---|---|---|---|
| H-1 | P-HU04 | DEV-1 | En las 3 corridas, al tocar a Rubén Blades (`artist_item_100`) en Artistas, el toque llega a la app pero no abre el detalle. No sale la petición `GET /musicians/100` y la lista sigue en pantalla después de 20 s. En el emulador API 21, la prueba Kraken K-HU04-01 sí pasa. Falta confirmar a mano en el teléfono. Si se reproduce, es un defecto de HU04 en Android 15. Logs: `e2e/profiling/reports/fallas/despues-P-HU04-*.log` | _TODO: crear issue (`bug`, `performance`) si se confirma_ |
| H-2 | P-ONB, P-HU02, P-HU03, P-HU05 | DEV-1 | Entre el 11 % y el 13 % de los frames tienen jank, con un p99 de entre 200 y 300 ms, concentrado en los cambios de pantalla. No hay frames congelados (> 700 ms). Puede deberse al build debug de Compose: hay que medirlo con el build `profiling` antes de abrir un issue | — |
| H-3 | P-HU02 | DEV-1 | La segunda apertura del detalle ya no hace peticiones, pero tarda 799 ms frente a 969 ms la primera vez. Casi todo ese tiempo es de navegación y composición, no de red | — |

Cada ANR, fuga de memoria o *jank* confirmado se registra como issue con las etiquetas `bug` y `performance` y se enlaza aquí.

## 7. Conclusiones

- **Onboarding.** El arranque en frío es de 2,8 s en debug, por debajo del umbral de 5 s de Android vitals y estable entre arranques (de 2 775 a 2 878 ms). No hay ANR ni cierres.
- **HU01.** El catálogo se ve en 1,6 s y solo hace 1 petición. La búsqueda y el filtro son locales (0 peticiones). Durante el deslizamiento hay 3,8 % de jank y ningún frame congelado. El hilo `main` concentra la composición, pero la red corre en los hilos de OkHttp.
- **HU02.** La caché cumple: abrir el mismo álbum por segunda vez no hace peticiones. La memoria se mantiene estable en 115,7 MB.
- **HU03.** Músicos y bandas se piden en paralelo la primera vez y salen de la caché al regresar (0 peticiones).
- **HU04.** No se pudo medir en DEV-1 (H-1). Queda pendiente confirmar el defecto y medir en DEV-2 y DEV-3.
- **HU05.** La lista aparece en 1,1 s y al regresar sale de la caché (0 peticiones).
- **General.** En DEV-1 no hubo ningún ANR ni cierre en 15 ejecuciones (5 escenarios × 3 corridas), y la memoria no crece al navegar. Para el sprint 3 quedan:
  - completar «antes» y DEV-2/DEV-3;
  - revisar el jank de las transiciones con el build `profiling`;
  - resolver H-1.
