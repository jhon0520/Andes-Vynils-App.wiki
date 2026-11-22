# SP03 · Análisis de accesibilidad

Análisis de accesibilidad de las pantallas de las 8 HU (HU01–HU08) y del onboarding, hecho el 21/11/2026 sobre la rama `feature/sp3-accesibilidad`. Se usaron dos herramientas con el mismo motor de reglas, el Accessibility Test Framework (ATF) de Google, y se revisó el código contra las buenas prácticas de accesibilidad de Android.

| Herramienta | Dónde | Qué aporta |
|---|---|---|
| **Accessibility Scanner** 2.x (app de Google) | Motorola **moto g13** físico, Android 14 (API 34), 720 × 1600 | Las capturas con los hallazgos marcados en pantalla. Detecta además *texto no expuesto* (texto dentro de imágenes) con OCR. |
| **`AccessibilityAuditE2ETest`** (ATF 4.1.1 dentro de una prueba instrumentada) | Emulador Pixel, Android 16 (API 36), 1080 × 2400 | Las mismas reglas, automatizadas: recorre las 10 pantallas contra el backend real y **falla si hay algún hallazgo de tipo ERROR**, así que un problema nuevo rompe la prueba. |
| Revisión del código | `app/src/main/java/.../ui` | Lo que el Scanner no ve: encabezados para TalkBack, imágenes dentro de filas que ya tienen texto, tamaño del texto en `sp` y orden de lectura. |

El backend fue BackVynils local con los datos semilla. Para el teléfono se usó `adb reverse tcp:3000 tcp:3000`.

## 1. Resumen

| Métrica | Antes | Después |
|---|---:|---:|
| Hallazgos ATF de tipo **ERROR** (10 pantallas) | 0 | **0** |
| Advertencias ATF (10 pantallas) | 13 | **1** (aceptada) |
| Sugerencias de Accessibility Scanner en el moto g13 (10 pantallas) | 15 | **11** (todas aceptadas, ver §4) |
| Imágenes con contenido sin `contentDescription` | 5 | **0** (quedan 9 `null`, todos en íconos decorativos) |
| Textos con rol de encabezado | 0 | **10 títulos de pantalla** y todos los títulos de sección (`SectionTitle`) |
| Defectos registrados | — | **6** issues: [#54](https://github.com/jhon0520/Andes-Vynils-App/issues/54) a [#59](https://github.com/jhon0520/Andes-Vynils-App/issues/59) |

**Qué se comparó:**
- *Antes* en ATF es `develop` @ a5a1605.
- La primera pasada del Scanner se hizo con la primera ronda de correcciones ya aplicada (contraste, descripciones, encabezados y 48 dp). Por eso su «antes» ya no muestra los problemas de contraste.
- La segunda pasada del Scanner incluye la segunda ronda: etiquetas repetidas y la foto de Wikimedia.

## 2. Resultados por pantalla

| Pantalla | HU | ATF antes | ATF después | Scanner 1.ª pasada | Scanner final |
|---|---|---:|---:|---:|---:|
| Elegir perfil | ONB | 0 | 0 | 0 | 0 |
| ¿Quién eres? | ONB | 3 | 1 | 1 | 1 |
| Catálogo de álbumes | HU01 | 0 | 0 | 6 | 6 |
| Detalle de álbum | HU02 | 1 | 0 | 1 | **0** |
| Artistas | HU03 | 3 | 0 | 1 | 1 |
| Detalle de artista | HU04 | 1 | 0 | 3 | **2** |
| Coleccionistas | HU05 | 0 | 0 | 1 | 1 |
| Detalle de coleccionista | HU06 | 1 | 0 | 0 | 0 |
| Crear álbum | HU07 | 2 | 0 | 1 | **0** |
| Agregar track | HU08 | 2 | 0 | 1 | **0** |
| **Total** | | **13** | **1** | **15** | **11** |

### Capturas de Accessibility Scanner (moto g13)

Antes (primera pasada) y después (pasada final). Los recuadros naranjas son los elementos con sugerencias.

| Pantalla | Antes | Después |
|---|---|---|
| HU01 · Catálogo | ![](images/sp03-accesibilidad/scanner-antes/HU01-album-list-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/HU01-album-list-scanner.jpg) |
| HU02 · Detalle de álbum | ![](images/sp03-accesibilidad/scanner-antes/HU02-album-detail-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/HU02-album-detail-scanner.jpg) |
| HU03 · Artistas | ![](images/sp03-accesibilidad/scanner-antes/HU03-artist-list-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/HU03-artist-list-scanner.jpg) |
| HU04 · Detalle de artista | ![](images/sp03-accesibilidad/scanner-antes/HU04-artist-detail-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/HU04-artist-detail-scanner.jpg) |
| HU05 · Coleccionistas | ![](images/sp03-accesibilidad/scanner-antes/HU05-collector-list-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/HU05-collector-list-scanner.jpg) |
| HU06 · Detalle de coleccionista | ![](images/sp03-accesibilidad/scanner-antes/HU06-collector-detail-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/HU06-collector-detail-scanner.jpg) |
| HU07 · Crear álbum | ![](images/sp03-accesibilidad/scanner-antes/HU07-album-create-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/HU07-album-create-scanner.jpg) |
| HU08 · Agregar track | ![](images/sp03-accesibilidad/scanner-antes/HU08-add-track-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/HU08-add-track-scanner.jpg) |
| ¿Quién eres? | ![](images/sp03-accesibilidad/scanner-antes/00-collector-picker-scanner.jpg) | ![](images/sp03-accesibilidad/scanner-despues/00-collector-picker-scanner.jpg) |

Listas de sugerencias del Scanner (pasada final):
- [HU01](images/sp03-accesibilidad/scanner-despues/HU01-album-list-scanner-list.jpg)
- [HU03](images/sp03-accesibilidad/scanner-despues/HU03-artist-list-scanner-list.jpg)
- [HU04](images/sp03-accesibilidad/scanner-despues/HU04-artist-detail-scanner-list.jpg)
- [HU05](images/sp03-accesibilidad/scanner-despues/HU05-collector-list-scanner-list.jpg)
- [¿Quién eres?](images/sp03-accesibilidad/scanner-despues/00-collector-picker-scanner-list.jpg)

Las capturas que toma la prueba ATF están en [`images/sp03-accesibilidad/atf/`](images/sp03-accesibilidad/atf/HU01-album-list.jpg).

## 3. Hallazgos y defectos

| ID | Issue | Hallazgo | Herramienta | Pantallas | Corrección |
|---|---|---|---|---|---|
| D-07 | [#54](https://github.com/jhon0520/Andes-Vynils-App/issues/54) | Contraste del texto bajo 4.5:1: terracota sobre crema (4.48) y gris secundario sobre arena (4.08) | ATF `TextContrastCheck` (9 advertencias) | HU02, HU03, HU06, HU07, HU08, ¿Quién eres? | Tokens del tema: terracota `#C2410C` → `#B53C0B` (**5.02:1**), `onSurfaceVariant` `#6B635A` → `#5E574E` (**4.92:1** sobre arena) |
| D-08 | [#55](https://github.com/jhon0520/Andes-Vynils-App/issues/55) | Portadas y fotos con `contentDescription = null`; las iniciales del coleccionista se leían antes del nombre | Revisión del código + TalkBack | HU03, HU04, HU05, HU06, ¿Quién eres? | «Portada de …» y «Foto de …»; las iniciales se ocultan a TalkBack con `invisibleToUser()` (siguen en el árbol para las pruebas) |
| D-09 | [#56](https://github.com/jhon0520/Andes-Vynils-App/issues/56) | Ningún título era encabezado: TalkBack no podía saltar entre secciones | Revisión del código + TalkBack | Todas | `semantics { heading() }` en `SectionTitle` y en los títulos de cada pantalla |
| D-10 | [#57](https://github.com/jhon0520/Andes-Vynils-App/issues/57) | Área táctil menor a 48 dp en «Leer más» y en las pestañas de género cortas | Revisión del código | HU01, HU02 | `sizeIn(minWidth = 48.dp, minHeight = 48.dp)` |
| D-11 | [#58](https://github.com/jhon0520/Andes-Vynils-App/issues/58) | Etiquetas repetidas: título y botón iguales en HU07 y HU08, separadores «·» en HU02, foto con el mismo texto que el título en HU04 | Scanner «Descripciones de elementos», ATF `DuplicateSpeakableTextCheck` | HU02, HU04, HU07, HU08 | Títulos «Datos del álbum» y «Nuevo track»; separadores ocultos; «Foto de …» |
| D-12 | [#59](https://github.com/jhon0520/Andes-Vynils-App/issues/59) | La foto de Rubén Blades (Wikimedia) no cargaba: 403 sin User-Agent y 400 por el ancho de 800 px. El aviso «Contraste de la imagen» (1.25:1) medía la foto vacía | Scanner y ATF `ImageContrastCheck` | HU03, HU04, HU06 | `ImageRequestInterceptor` en el cliente de Coil: User-Agent propio y miniaturas de Wikimedia a un ancho permitido (500 px) |

## 4. Sugerencias aceptadas (no se corrigen)

| Sugerencia | Pantalla | Por qué se acepta |
|---|---|---|
| **Texto no expuesto** (5 en HU01, 2 en HU04) | Portadas del catálogo y de la discografía | El OCR del Scanner lee el texto impreso en la carátula del disco («AMERICA», «EMI»). Ese texto es parte de la obra; la portada ya se anuncia como «Portada de …» con el nombre del álbum. En la funda de color (álbum sin portada), el nombre y el sello se ocultan a TalkBack porque la tarjeta ya los lee debajo. |
| **Descripciones de elementos** (HU01, HU03, HU05) | Título «Álbumes», «Artistas», «Coleccionistas» | El título de la pantalla repite la etiqueta de la pestaña de navegación que está seleccionada. Es el patrón de Material: la pestaña dice a dónde se va y el título dónde se está. Cambiar uno de los dos haría inconsistente la navegación (WCAG 3.2.4). |
| **Contraste del texto** 2.23:1 (¿Quién eres?) | Botón «Continuar» deshabilitado | WCAG 1.4.3 excluye los controles inactivos. En cuanto se elige un coleccionista, el botón se habilita con contraste 5.02:1. |

## 5. Buenas prácticas revisadas en el código

| Práctica | Estado | Dónde |
|---|---|---|
| Imágenes con contenido llevan `contentDescription`; las decorativas, `null` | Cumple | Portadas (`AlbumRecord`, `ArtistDetailScreen`, `CollectorDetailScreen`), fotos de artistas. Quedan 9 `null`, todos íconos decorativos: lupa de los 3 buscadores, 2 chevrones de fila, ícono de cada opción de rol, «+» del botón con texto, ícono del contacto (la fila tiene su propia descripción) e íconos de la barra inferior (tienen etiqueta) |
| Encabezados (`heading()`) para navegar con TalkBack | Cumple | `SectionTitle` y títulos de pantalla |
| Área táctil mínima de 48 × 48 dp | Cumple | Filas completas como objetivo de toque (`clickable` en la fila, no en el texto); `IconButton` de Material; `sizeIn` en «Leer más» y pestañas |
| Contraste ≥ 4.5:1 en texto pequeño | Cumple | Tokens en `ui/theme/Color.kt` |
| Texto en `sp` (respeta el tamaño de fuente del sistema) | Cumple | Toda la tipografía sale de `ui/theme/Type.kt` en `sp`; no hay `fontSize` en `dp` |
| Elementos agrupados se leen como uno | Cumple | Filas `clickable` fusionan sus hijos; el perfil se lee «Perfil: coleccionista …» con `clearAndSetSemantics`; las estrellas se leen «Calificación: 4 de 5» |
| Orden de lectura de TalkBack | Cumple | El orden sigue la composición (arriba a abajo, de izquierda a derecha); no hay `traversalIndex` ni `zIndex` que lo alteren |
| Estado y rol de los controles | Cumple | `Role.Button`, `Role.Tab` en las pestañas, `Role.RadioButton` en el selector de coleccionista |

## 6. Cómo repetir el análisis

```bash
# Automático (ATF), con el backend arriba y el emulador conectado
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.dev.wine.music.app.a11y.AccessibilityAuditE2ETest \
  -Pandroid.injected.androidTest.leaveApksInstalledAfterRun=true
adb pull /sdcard/Android/data/com.dev.wine.music.app/files/a11y   # reporte .md y capturas
```

Con Accessibility Scanner: activar *Prueba de accesibilidad* en Ajustes → Accesibilidad, abrir cada pantalla, tocar el botón azul → **Instantánea**, y revisar la lista de sugerencias.
