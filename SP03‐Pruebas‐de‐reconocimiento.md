# SP03 · Pruebas de reconocimiento

Las pruebas de reconocimiento recorren la app **sin casos escritos de antemano**, para encontrar cierres, ANR, pantallas inesperadas o elementos que no responden, en caminos que las pruebas E2E no cubren. Se hicieron el 21/11/2026 sobre la rama `feature/sp3-accesibilidad` (HU01–HU08), con BackVynils local y los datos semilla.

Los scripts, cómo repetirlas y los resultados crudos están en el repositorio, en [`e2e/recognition/`](https://github.com/jhon0520/Andes-Vynils-App/tree/develop/e2e/recognition).

## 1. Resumen

| Tipo | Herramienta | Dispositivo | Volumen | Cierres | ANR | Defectos |
|---|---|---|---|---:|---:|---:|
| **Aleatorias** | `adb shell monkey` | Emulador Pixel, Android 16 (API 36) | 3 semillas × 3 000 eventos = **9 000 eventos** | 0 | 0 | 0 |
| **Aleatorias** | `adb shell monkey` | Motorola moto e20 (físico, DEV-3), Android 11 (API 30) | 3 semillas × 3 000 eventos = **9 000 eventos** | 0 | 0 | 0 |
| **Aleatorias** | `adb shell monkey` | Emulador Pixel, Android 5.0 (API 21) | 3 semillas × 3 000 eventos = **9 000 eventos** | 0 | 0 | 0 |
| **Aleatorias sin red** (REC-02) | `adb shell monkey` + `svc wifi disable` a los 3 min | Motorola moto e20 (físico, DEV-3), Android 11 (API 30) | 3 semillas × 5 000 eventos = **15 000 eventos** | 0 | 0 | 0 |
| **Exploración sistemática** | `e2e/recognition/explore.py` | Emulador Pixel, Android 16 (API 36) | **200 acciones**, **40 pantallas** distintas | 0 | 0 | 0 |
| **Exploración sistemática** | `e2e/recognition/explore.py` | Motorola moto g13, Android 14 (API 34) | **200 acciones**, **38 pantallas** distintas | 0 | 0 | 0 |

Durante estas pruebas (REC-01 a REC-03) no apareció ningún defecto nuevo de la app. Los 6 defectos del sprint 3 ([#54](https://github.com/jhon0520/Andes-Vynils-App/issues/54) a [#59](https://github.com/jhon0520/Andes-Vynils-App/issues/59)) salieron del [análisis de accesibilidad](SP03‐Accesibilidad), y están corregidos en la misma rama.

## 2. Pruebas aleatorias (monkey)

`monkey` envía eventos al azar solo a la app (`-p com.dev.wine.music.app`): toques, deslizamientos, gestos, navegación con teclado y cambios de app.

```bash
adb shell monkey -p com.dev.wine.music.app -s <semilla> --throttle 250 \
  --pct-syskeys 0 --pct-appswitch 5 --ignore-security-exceptions -v -v 3000
```

- **Semillas fijas** (1101, 2202, 3303): con la misma semilla, monkey repite exactamente la misma secuencia de eventos. Así, un fallo se puede reproducir.
- **`--throttle 250`:** 250 ms entre eventos, para que la app alcance a cargar los datos del backend y los eventos lleguen a pantallas con contenido.
- **`--pct-syskeys 0`:** sin teclas de sistema (volumen, llamar, colgar).
- En el teléfono físico, el script mantiene cerrada la barra de notificaciones durante la corrida (`cmd statusbar collapse` cada segundo), para que monkey no cambie ajustes del sistema (wifi, modo avión).

**Emulador Pixel, Android 16 (API 36)**

| Semilla | Eventos | Duración | Resultado | Cierres (`logcat -b crash`) | ANR |
|---|---:|---:|---|---:|---:|
| 1101 | 3 000 | 3 min 15 s | `// Monkey finished` | 0 | 0 |
| 2202 | 3 000 | 3 min 02 s | `// Monkey finished` | 0 | 0 |
| 3303 | 3 000 | 3 min 04 s | `// Monkey finished` | 0 | 0 |

Resultados: [`e2e/recognition/results/random/`](https://github.com/jhon0520/Andes-Vynils-App/tree/develop/e2e/recognition/results/random). Hay un archivo `monkey-emulator-seed<N>.txt` con la bitácora de cada evento, y un `…-crash.txt` con el buffer de cierres de Android, vacío en las tres corridas.

**Motorola moto e20 (físico, DEV-3), Android 11 (API 30)** y **emulador Pixel, Android 5.0 (API 21)**, 21/11/2026 con `develop` + `a51da4c` contra BackVynils local (`adb reverse tcp:3000`). Las dos se corrieron en paralelo con `e2e/recognition/scripts/run_monkey.sh`:

| Semilla | Dispositivo | Eventos | Duración | Resultado | Cierres (`logcat -b crash`) | ANR |
|---|---|---:|---:|---|---:|---:|
| 1101 | moto e20 | 3 000 | 3 min 45 s | `// Monkey finished` | 0 | 0 |
| 2202 | moto e20 | 3 000 | 3 min 38 s | `// Monkey finished` | 0 | 0 |
| 3303 | moto e20 | 3 000 | 3 min 37 s | `// Monkey finished` | 0 | 0 |
| 1101 | Emulador API 21 | 3 000 | 3 min 10 s | `// Monkey finished` | 0 | 0 |
| 2202 | Emulador API 21 | 3 000 | 2 min 59 s | `// Monkey finished` | 0 | 0 |
| 3303 | Emulador API 21 | 3 000 | 3 min 01 s | `// Monkey finished` | 0 | 0 |

Archivos: `monkey-moto-e20-seed<N>.txt` y `monkey-emulator-api21-seed<N>.txt`, cada uno con su `…-crash.txt` vacío. Entraron a `develop` con el [#64](https://github.com/jhon0520/Andes-Vynils-App/pull/64), junto con `scripts/run_monkey.sh` y los resultados de REC-02.

### REC-02: monkey con la conexión apagada a mitad de la corrida

Mismo comando con **5 000 eventos**. A los 3 minutos de cada corrida (más o menos a la mitad) el script apaga el wifi con `adb shell svc wifi disable`. El moto e20 no tiene SIM, así que queda sin ninguna red. Al terminar, el script vuelve a encender el wifi.

```bash
WIFI_OFF_AFTER=180 BACKEND_REVERSE=1 e2e/recognition/scripts/run_monkey.sh <serial> moto-e20-wifi-off 5000 1101 2202 3303
```

- **Backend usado:** la app se compiló contra BackVynils en el Mac por la red local (`api.base.url=http://192.168.0.236:3000/`), para que el tráfico pasara por el wifi del teléfono. Con `adb reverse` el tráfico viaja por el USB y apagar el wifi no lo corta. `BACKEND_REVERSE=1` quita también el túnel, por si se usa un APK compilado contra `localhost`. Render no se pudo usar: respondía 503 y después no respondía.
- **Antes del corte**, la red local entre el Mac y el teléfono perdía paquetes: algunas respuestas llegaron (200) y otras quedaron cargando. Esto no cambia el objetivo de la prueba, que es la segunda mitad.

| Semilla | Eventos | Inicio | Wifi apagado | Fin | Resultado | Cierres | ANR |
|---|---:|---|---|---|---|---:|---:|
| 1101 | 5 000 | 22:40:19 | 22:43:19 | 22:46:03 | `// Monkey finished` | 0 | 0 |
| 2202 | 5 000 | 22:46:04 | 22:49:04 | 22:52:00 | `// Monkey finished` | 0 | 0 |
| 3303 | 5 000 | 22:52:01 | 22:55:01 | 22:57:45 | `// Monkey finished` | 0 | 0 |

**Qué hizo la app sin red** (`monkey-moto-e20-wifi-off-http.txt`, registro de OkHttp de las semillas 2202 y 3303):
- 33 peticiones fallaron con `ConnectException` y 3 con `SocketException: Socket closed` (petición cancelada al salir de la pantalla). Ninguna terminó en cierre.
- Las pantallas que no tenían datos mostraron el estado de error «No hay conexión. Revisa tu red e intenta de nuevo.» con «Reintentar» (captura final de la semilla 2202, en «¿Quién eres?»).
- Las que ya tenían datos en caché (`RepositoryCache`) siguieron funcionando: búsqueda y filtros del catálogo (semilla 1101) y la lista de coleccionistas (semilla 3303).

| Semilla 1101 | Semilla 2202 | Semilla 3303 |
|---|---|---|
| ![Catálogo filtrado desde caché sin wifi](https://raw.githubusercontent.com/jhon0520/Andes-Vynils-App/develop/e2e/recognition/results/random/monkey-moto-e20-wifi-off-seed1101-last-screen.jpg) | ![Estado de error sin conexión](https://raw.githubusercontent.com/jhon0520/Andes-Vynils-App/develop/e2e/recognition/results/random/monkey-moto-e20-wifi-off-seed2202-last-screen.jpg) | ![Coleccionistas desde caché](https://raw.githubusercontent.com/jhon0520/Andes-Vynils-App/develop/e2e/recognition/results/random/monkey-moto-e20-wifi-off-seed3303-last-screen.jpg) |

**Resultado:** sin conexión la app no se cierra ni se congela: o muestra el estado de error con «Reintentar», o sigue con los datos en caché.

## 3. Exploración sistemática

Monkey es ciego: con 9 000 eventos no hay garantía de llegar a todas las pantallas. Por ejemplo, para crear un álbum hay que elegir el perfil coleccionista, escoger un coleccionista, tocar «Continuar» y luego «Crear álbum». La exploración sistemática recorre **todos los elementos tocables de cada pantalla** de forma ordenada:

1. Lee la pantalla con `uiautomator dump`. Cada pantalla se identifica por los `testTag` que tiene, que la app expone como `resource-id`.
2. Toca cada elemento tocable una vez por pantalla. En los campos de texto escribe «e2e».
3. Para volver a una pantalla, reinicia la app y repite los toques que llevan a ella. Así cada acción parte del mismo estado.
4. Después de cada toque revisa si la app sigue viva (`pidof`) y si hubo un ANR (`logcat -b events`, `am_anr`).
5. Guarda una captura de cada pantalla nueva.

**Reglas para acotar el recorrido:**
- **Listas:** de cada familia de ítems (`album_item_*`, `artist_item_*`) se tocan solo los 2 primeros.
- **Sin escribir en el backend:** no se tocan los botones que crean datos («Crear álbum» del formulario y «Agregar track» de la hoja).
- **Acciones que se habilitan con un toque:** también se exploran. Por ejemplo, elegir un coleccionista habilita «Continuar».

### Pantallas alcanzadas en el emulador

| HU | Pantallas (capturas en `results/systematic/emulator/screens/`) | Cómo se llegó |
|---|---|---|
| Onboarding | S00 elegir perfil, S02 «¿Quién eres?», S09 búsqueda sin resultados | Inicio · Coleccionista · escribir en el buscador |
| HU01 | S01 catálogo, S03 búsqueda, S04 filtro Clásica (vacío, con «Limpiar búsqueda»), S10 resultado de búsqueda | Visitante · buscador · pestañas de género |
| HU02 | S05, S06, S11, S12 detalles (con y sin reseñas, con y sin portada), S13 descripción expandida («Leer más») | Tocar 2 álbumes de cada lista |
| HU03 | S07 artistas, S14 solo músicos, S15 solo bandas | Pestaña Artistas y sus filtros |
| HU04 | S16 detalle de banda (Queen), S17 detalle de músico (Rubén Blades) | Tocar los 2 primeros artistas |
| HU05 | S08 coleccionistas, S18 búsqueda sin resultados | Pestaña Coleccionistas y su buscador |
| HU06 | S19 detalle de coleccionista | Tocar un coleccionista |
| HU07 | S26 formulario, S33 a S35 y S37 a S39 campos con errores de validación, menú de géneros y menú de sellos | Coleccionista › Continuar › «Crear álbum» › cada campo |
| HU08 | S31 y S36 hoja «Agregar track», con y sin tracks actuales | Coleccionista › detalle de álbum › «Agregar track» |
| Coleccionista | S20 catálogo con «Crear álbum», S22 a S25 y S27 a S30 y S32 detalles con «Agregar track» | El mismo recorrido de visitante, ahora como coleccionista |

**Resultado:** 200 acciones y 40 pantallas distintas, sin cierres ni ANR. Además, StrictMode no dejó ninguna línea en el logcat del emulador.

**Lo que confirmó la exploración, además de que no hay cierres:**
- **Validación de HU07:** escribir «e2e» en la portada muestra el error del campo («La URL debe empezar por https://») y el aviso de campos por revisar (S37). El envío no se probó, para no escribir en el backend.
- **Estado vacío:** los filtros sin resultados (S04 Clásica, S09 y S18 búsquedas) muestran «Esta funda está vacía» con «Limpiar búsqueda», en lugar de una pantalla en blanco.
- **Perfil:** «Crear álbum» y «Agregar track» no aparecen en ninguna de las 18 pantallas que se alcanzan como visitante.

**Limitación encontrada (del script, no de la app):** en el emulador, la tecla ESC no cierra el teclado de Gboard. Después de escribir en un buscador, el teclado tapa la barra inferior, y un toque en «Artistas» cae sobre el teclado (S21). Se comprobó a mano que, con el teclado cerrado, la navegación funciona.

### Exploración en el moto g13

Se corrió el mismo script en el teléfono físico, con el APK que incluye las correcciones de accesibilidad: **200 acciones, 38 pantallas distintas, 0 cierres y 0 ANR**. StrictMode tampoco dejó ninguna línea en el logcat del teléfono.

El recorrido llegó a todas las HU:
- HU02: 10 pantallas de detalle de álbum (como visitante y como coleccionista).
- HU04: detalle de músico y de banda.
- HU06: detalle de coleccionista.
- HU07: formulario, campos con error y menús.
- HU08: hoja «Agregar track».

Igual que en el emulador, «Crear álbum» y «Agregar track» no aparecen en ninguna de las 18 pantallas de visitante. La diferencia de 2 pantallas con el emulador es de cobertura: los dos recorridos se cortaron en 200 acciones con trabajo pendiente (17 en el emulador, 6 en el teléfono), y ninguna de las pantallas que faltan muestra un error.

Capturas y bitácora: `e2e/recognition/results/systematic/moto-g13/`.

## 4. Cómo repetirlas

Ver [`e2e/recognition/README.md`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/e2e/recognition/README.md).
