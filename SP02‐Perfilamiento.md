# SP02 · Perfilamiento de la app

**Wine Music (Vinilos)** · Equipo 10 · Sprint 2

Reporte del consumo de recursos de las 5 HU de las iteraciones 1 y 2 (HU01–HU05) y del onboarding, medido en **3 dispositivos físicos distintos**. La metodología y los umbrales están en [SP02 · Estrategia de pruebas › Análisis de desempeño](SP02‐Estrategia‐de‐pruebas#12-análisis-de-desempeño).

> **Cómo leer las celdas _TODO_:** son datos que se toman con el Profiler en cada teléfono. Cada responsable perfila en su dispositivo y llena su columna.

## Contenido

1. [Dispositivos](#1-dispositivos)
2. [Escenarios](#2-escenarios)
3. [Cómo se tomaron las medidas](#3-cómo-se-tomaron-las-medidas)
4. [Resultados por HU](#4-resultados-por-hu)
5. [Antes y después de las optimizaciones](#5-antes-y-después-de-las-optimizaciones)
6. [Hallazgos y defectos](#6-hallazgos-y-defectos)
7. [Conclusiones](#7-conclusiones)

## 1. Dispositivos

| ID | Dispositivo | Android (API) | RAM | CPU | Gama | Responsable |
|---|---|---|---|---|---|---|
| DEV-1 | Motorola moto e20 | 11 (API 30) | _TODO_ | _TODO_ | Baja | _TODO_ |
| DEV-2 | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ |
| DEV-3 | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ |

Se eligen gamas y versiones distintas porque el problema que se quiere ver es la **fragmentación**: lo que en un teléfono de gama alta pasa desapercibido, en uno de gama baja se nota como *jank* o ANR.

## 2. Escenarios

Cada escenario se ejecuta igual en los 3 dispositivos, esperando 3 segundos entre pasos para que el Profiler separe los eventos. El backend es BackVynils local con datos semilla.

| ID | HU | Recorrido |
|---|---|---|
| P-ONB | Onboarding | Abrir la app (arranque en frío) → «Coleccionista» → buscar «bellon» → seleccionar → Continuar |
| P-HU01 | Catálogo | Abrir el catálogo → hacer scroll hasta el final → buscar «rubén» → filtrar «Salsa» → limpiar |
| P-HU02 | Detalle de álbum | Abrir «Buscando América» → expandir la descripción → volver → **abrirlo de nuevo** (prueba la caché) |
| P-HU03 | Artistas | Abrir la pestaña Artistas → filtrar «Bandas» → «Músicos» → «Todos» → volver al catálogo → **regresar a Artistas** (prueba la caché) |
| P-HU04 | Detalle de artista | Abrir una banda → abrir un álbum de su discografía → volver → abrir un músico |
| P-HU05 | Coleccionistas | Abrir la pestaña Coleccionistas → buscar por nombre → buscar por correo → limpiar |

## 3. Cómo se tomaron las medidas

1. Compilar con la rama a medir e instalar con **Profiler › «Profile 'app' as profileable»**, sin el depurador adjunto.
2. **Live Telemetry:** CPU (%), hilos vivos y memoria total durante el recorrido.
3. **Track Memory Consumption (Java/Kotlin Allocations):** asignaciones por tipo (`Album`, `Artist`, `Collector`, `String`, `JSONObject`) y heap al final del recorrido.
4. **Capture System Activities (System Trace):** reparto del trabajo entre el hilo `main` y los hilos de fondo (`DefaultDispatcher-worker-*`, `OkHttp`), y *frames* lentos o congelados.
5. **App Inspection › Network Inspector:** cantidad de peticiones por recorrido.
6. **Logcat** filtrado por `ANR` y `FATAL`.

Se guarda una captura de cada vista en `images/profiling/<HU>-<DEV>-<vista>.png` en este repositorio de la wiki.

## 4. Resultados por HU

Valores de la rama `feature/sp2-desempeno` (después de las optimizaciones).

### P-ONB · Onboarding

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo de arranque en frío hasta «¿Cómo quieres ingresar?» (ms) | _TODO_ | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | _TODO_ | _TODO_ |
| Memoria total al final (MB) | _TODO_ | _TODO_ | _TODO_ |
| Peticiones de red | _TODO_ | _TODO_ | _TODO_ |
| Frames lentos / congelados | _TODO_ | _TODO_ | _TODO_ |
| ANR | _TODO_ | _TODO_ | _TODO_ |

### P-HU01 · Catálogo de álbumes

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver el catálogo (ms) | _TODO_ | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | _TODO_ | _TODO_ |
| Memoria Java/Kotlin y nativa (bitmaps) al final (MB) | _TODO_ | _TODO_ | _TODO_ |
| ¿El parseo y el mapeo están fuera del hilo `main`? (System Trace) | _TODO_ | _TODO_ | _TODO_ |
| Frames lentos / congelados durante el scroll | _TODO_ | _TODO_ | _TODO_ |
| Peticiones de red (portadas + `/albums`) | _TODO_ | _TODO_ | _TODO_ |
| ANR | _TODO_ | _TODO_ | _TODO_ |

### P-HU02 · Detalle de álbum

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver el detalle, primera vez (ms) | _TODO_ | _TODO_ | _TODO_ |
| Tiempo hasta ver el detalle, segunda vez (desde la caché, ms) | _TODO_ | _TODO_ | _TODO_ |
| Peticiones de red la segunda vez (esperado: 0) | _TODO_ | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | _TODO_ | _TODO_ |
| Memoria al final (MB) | _TODO_ | _TODO_ | _TODO_ |
| ANR | _TODO_ | _TODO_ | _TODO_ |

### P-HU03 · Listado de artistas

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver la lista (ms) | _TODO_ | _TODO_ | _TODO_ |
| Peticiones al regresar a Artistas (esperado: 0) | _TODO_ | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | _TODO_ | _TODO_ |
| Memoria al final (MB) | _TODO_ | _TODO_ | _TODO_ |
| ANR | _TODO_ | _TODO_ | _TODO_ |

### P-HU04 · Detalle de artista

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver el detalle (ms) | _TODO_ | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | _TODO_ | _TODO_ |
| Memoria al final (MB) | _TODO_ | _TODO_ | _TODO_ |
| ANR | _TODO_ | _TODO_ | _TODO_ |

### P-HU05 · Listado de coleccionistas

| Métrica | DEV-1 | DEV-2 | DEV-3 |
|---|---|---|---|
| Tiempo hasta ver la lista (ms) | _TODO_ | _TODO_ | _TODO_ |
| Peticiones al buscar (esperado: 0, la búsqueda es local) | _TODO_ | _TODO_ | _TODO_ |
| CPU pico / promedio (%) | _TODO_ | _TODO_ | _TODO_ |
| Memoria al final (MB) | _TODO_ | _TODO_ | _TODO_ |
| ANR | _TODO_ | _TODO_ | _TODO_ |

## 5. Antes y después de las optimizaciones

Mismo recorrido y dispositivo, comparando `develop` antes de los cambios (commit `8921089`) con `feature/sp2-desempeno`. Se recomienda hacerlo al menos en DEV-1, el de gama más baja.

| Escenario | Métrica | Antes | Después | Cambio esperado y por qué |
|---|---|---|---|---|
| P-HU02 | Peticiones al abrir el mismo álbum dos veces | _TODO_ | _TODO_ | De 4 a 2: el detalle y `/collectors` salen de la caché la segunda vez |
| P-HU03 | Peticiones al regresar a Artistas | _TODO_ | _TODO_ | De 4 a 2: `/musicians` y `/bands` salen de la caché |
| P-HU01 | Trabajo en el hilo `main` al cargar el catálogo (ms, System Trace) | _TODO_ | _TODO_ | Baja: el mapeo pasa a IO y el orden a Default |
| P-HU02 | Asignaciones de `Pair` / `Integer` al abrir el detalle | _TODO_ | _TODO_ | Baja: el cruce de autores usa `SparseArrayCompat` |
| P-HU01 | Memoria nativa con 20 portadas en pantalla (MB) | _TODO_ | _TODO_ | Baja: portadas en RGB_565 (2 bytes por píxel en lugar de 4) |
| P-HU01 | Asignaciones de `String` al ordenar el catálogo | _TODO_ | _TODO_ | Baja: el orden usa `CASE_INSENSITIVE_ORDER` sin copias en minúscula |

## 6. Hallazgos y defectos

| ID | Escenario | Dispositivo | Hallazgo | Issue |
|---|---|---|---|---|
| _TODO_ | | | | |

Cada ANR, fuga de memoria o *jank* encontrado se registra como issue con las etiquetas `bug` y `performance`, y se enlaza aquí.

## 7. Conclusiones

_TODO: una conclusión por HU (qué consume más, en qué dispositivo y si se cumple el umbral), y qué queda para el sprint 3._
