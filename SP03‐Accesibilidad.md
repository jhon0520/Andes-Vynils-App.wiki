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
| Defectos con fuente al 200 % y pantalla «más grande» (A11Y-03) | 4 (D-14 a D-17) | **0**: corregidos en [#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65), ver §6 |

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
| D-08 | [#54](https://github.com/jhon0520/Andes-Vynils-App/issues/54) | Contraste del texto bajo 4.5:1: terracota sobre crema (4.48) y gris secundario sobre arena (4.08) | ATF `TextContrastCheck` (9 advertencias) | HU02, HU03, HU06, HU07, HU08, ¿Quién eres? | Tokens del tema: terracota `#C2410C` → `#B53C0B` (**5.02:1**), `onSurfaceVariant` `#6B635A` → `#5E574E` (**4.92:1** sobre arena) |
| D-09 | [#55](https://github.com/jhon0520/Andes-Vynils-App/issues/55) | Portadas y fotos con `contentDescription = null`; las iniciales del coleccionista se leían antes del nombre | Revisión del código + TalkBack | HU03, HU04, HU05, HU06, ¿Quién eres? | «Portada de …» y «Foto de …»; las iniciales se ocultan a TalkBack con `invisibleToUser()` (siguen en el árbol para las pruebas) |
| D-10 | [#56](https://github.com/jhon0520/Andes-Vynils-App/issues/56) | Ningún título era encabezado: TalkBack no podía saltar entre secciones | Revisión del código + TalkBack | Todas | `semantics { heading() }` en `SectionTitle` y en los títulos de cada pantalla |
| D-11 | [#57](https://github.com/jhon0520/Andes-Vynils-App/issues/57) | Área táctil menor a 48 dp en «Leer más» y en las pestañas de género cortas | Revisión del código | HU01, HU02 | `sizeIn(minWidth = 48.dp, minHeight = 48.dp)` |
| D-12 | [#58](https://github.com/jhon0520/Andes-Vynils-App/issues/58) | Etiquetas repetidas: título y botón iguales en HU07 y HU08, separadores «·» en HU02, foto con el mismo texto que el título en HU04 | Scanner «Descripciones de elementos», ATF `DuplicateSpeakableTextCheck` | HU02, HU04, HU07, HU08 | Títulos «Datos del álbum» y «Nuevo track»; separadores ocultos; «Foto de …» |
| D-13 | [#59](https://github.com/jhon0520/Andes-Vynils-App/issues/59) | La foto de Rubén Blades (Wikimedia) no cargaba: 403 sin User-Agent y 400 por el ancho de 800 px. El aviso «Contraste de la imagen» (1.25:1) medía la foto vacía | Scanner y ATF `ImageContrastCheck` | HU03, HU04, HU06 | `ImageRequestInterceptor` en el cliente de Coil: User-Agent propio y miniaturas de Wikimedia a un ancho permitido (500 px) |
| D-14 | _Sin issue_ | Con fuente al 200 % y pantalla al máximo, la lista de «¿Quién eres?» queda en una franja de 19 dp entre el buscador y el botón «Continuar»: no se ve qué coleccionista se elige | Texto agrandado (A11Y-03) | ¿Quién eres? | [#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65): el título, el buscador y la nota se desplazan con la lista (un solo `LazyColumn`); solo «Continuar» queda fijo |
| D-15 | _Sin issue_ | Palabras partidas a mitad de línea: barra inferior («Coleccioni/stas» al 130 %, «Álbu/mes» al 200 %), pestaña «Músico/s» (130 %), botón «Agregar track» en 5 líneas, «Visitant/e», «Coleccio/nista» y «COLECCIONIST/A» (200 %) | Texto agrandado (A11Y-03) | Barra inferior, HU03, HU08, selección de perfil, ¿Quién eres?, HU06 | [#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65): corte por sílaba con guion (`Hyphens.Auto`) en etiquetas, pestañas, opciones de perfil, títulos de tarjeta y botones («Colec-cionista»); barra inferior en una línea con «…»; en HU08, «Agregar track» baja debajo de «Cancelar» (`FlowRow`); la carátula-logotipo del onboarding no escala (WCAG 1.4.4 exceptúa los logotipos) |
| D-16 | _Sin issue_ | El botón flotante «Crear álbum» tapa las pestañas de género y parte de las tarjetas del catálogo del coleccionista | Texto agrandado (A11Y-03) | HU01 (coleccionista), HU07 | [#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65): el margen inferior de la grilla sale del alto medido del botón, así al final de la lista no tapa ningún álbum |
| D-17 | _Sin issue_ | Al 200 %, el encabezado, el buscador, las pestañas y la barra inferior son fijos y dejan cerca de un octavo de la pantalla para la lista del catálogo; la insignia «CO» del perfil se sale del círculo | Texto agrandado (A11Y-03) | HU01 | [#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65): encabezado, buscador y pestañas son ítems de la grilla y se desplazan con los álbumes; la insignia crece con su texto |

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

## 6. Texto y pantalla agrandados (A11Y-03)

**Cómo se probó** (21/11/2026, `develop` + `a51da4c`, BackVynils local): se subió la fuente y el tamaño de pantalla con adb y se recorrió la app con [`explore.py`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/e2e/recognition/README.md), que toca cada elemento de cada pantalla y guarda una captura. El flujo del coleccionista (HU07 y HU08) se completó además a mano, porque el explorador no hace *scroll* y al 200 % la opción «Coleccionista» queda debajo del borde.

| Dispositivo | Fuente | Tamaño de pantalla | Pantallas capturadas | Resultado |
|---|---|---|---:|---|
| Motorola moto e20 (físico, DEV-3), Android 11 | **130 %** (`font_scale 1.3`, el máximo de Android 11) | «Más grande» (`wm density 360`, de 280) | 25 | Todo se lee y se alcanza. Se parten «Coleccioni/stas» y «Músico/s»; «Crear álbum» tapa tarjetas |
| Emulador Pixel 3a, Android 11 (API 30) | **200 %** (`font_scale 2.0`, el máximo de Android 14+; aquí se escala lineal, más estricto que la escala no lineal de Android 14) | «Más grande» (`wm density 572`, de 440) | 20 + 6 a mano | Las 8 HU y el onboarding se completan, pero con los defectos D-14 a D-17 |

```bash
adb shell settings put system font_scale 2.0   # 1.3 en el moto e20
adb shell wm density 572                         # tamaño de pantalla «más grande»
python3 e2e/recognition/explore.py --serial <serial> --out e2e/recognition/results/a11y-large-text/<dispositivo> --max-actions 200
adb shell settings put system font_scale 1.0 && adb shell wm density reset
```

**Qué se revisó en cada captura:** texto cortado o superpuesto, palabras partidas, controles tapados y si cada control se puede alcanzar (con *scroll* si hace falta).

**Lo que funciona bien:** todo el texto usa `sp` y crece; nada se superpone con otro texto; los formularios de HU07 y HU08 se desplazan y sus botones se alcanzan; los nombres largos se cortan con «…» en una sola línea sin romper la fila; las fichas de álbum, artista y coleccionista se leen completas con *scroll*.

| Al 130 % (moto e20) | | | |
|---|---|---|---|
| ![Catálogo](images/sp03-accesibilidad/texto-grande/130-catalog-visitor.jpg) | ![Quién eres](images/sp03-accesibilidad/texto-grande/130-collector-picker.jpg) | ![Artistas: Músico/s](images/sp03-accesibilidad/texto-grande/130-artist-list.jpg) | ![Crear álbum tapa tarjetas](images/sp03-accesibilidad/texto-grande/130-catalog-collector.jpg) |
| Catálogo: bien | ¿Quién eres?: bien | «Músico/s» y «Coleccioni/stas» (D-15) | «Crear álbum» sobre las tarjetas (D-16) |

| Al 200 % (emulador API 30) | | | |
|---|---|---|---|
| ![Lista de coleccionistas aplastada](images/sp03-accesibilidad/texto-grande/200-02-collector-picker.jpg) | ![Catálogo con poco espacio](images/sp03-accesibilidad/texto-grande/200-catalog-visitor.jpg) | ![Catálogo del coleccionista](images/sp03-accesibilidad/texto-grande/200-03-catalog-collector.jpg) | ![Agregar track en 5 líneas](images/sp03-accesibilidad/texto-grande/200-05-add-track-sheet.jpg) |
| Lista de 19 dp (D-14) | Poco espacio para la lista (D-17) | Botón sobre pestañas, «CO» recortado (D-16, D-17) | «Ag/reg/ar/tra/ck» (D-15) |
| ![Selección de perfil](images/sp03-accesibilidad/texto-grande/200-01-role-selection.jpg) | ![Artistas](images/sp03-accesibilidad/texto-grande/200-artist-list.jpg) | ![Perfil del coleccionista](images/sp03-accesibilidad/texto-grande/200-collector-detail.jpg) | ![Hoja de track con scroll](images/sp03-accesibilidad/texto-grande/200-06-add-track-sheet-scrolled.jpg) |
| «Visitant/e», «Coleccio/nista» (D-15) | «Todo/s», «Músi/cos», «Band/as» (D-15) | «COLECCIONIST/A» (D-15) | Los campos se alcanzan con *scroll* |

Capturas completas: [`e2e/recognition/results/a11y-large-text/`](https://github.com/jhon0520/Andes-Vynils-App/tree/develop/e2e/recognition/results/a11y-large-text).

**Resultado A11Y-03:** con el máximo de un Android 11 real (130 %) la app es usable; quedan dos etiquetas partidas y el botón flotante sobre las tarjetas. Al 200 % ningún control queda del todo inalcanzable, pero «¿Quién eres?» es prácticamente inutilizable (D-14).

**Después de la corrección** ([#65](https://github.com/jhon0520/Andes-Vynils-App/pull/65), en `develop` desde el 22/11/2026, emulador API 30 al 200 % y pantalla «más grande»): «¿Quién eres?» muestra las filas completas y se elige el coleccionista viéndolo; las palabras se cortan por sílaba («Visi-tante», «Colec-cionista», «AC-TUALES»); el encabezado del catálogo se va con el *scroll* y al final de la lista «Crear álbum» no tapa ningún álbum; «Agregar track» ocupa su propia línea. Lo que se acepta: la barra inferior termina en «…» al 200 % («Álbu…»), porque tiene alto fijo; el ícono y TalkBack siguen dando el nombre completo.

Pruebas nuevas, con la fuente al 200 % en un teléfono de 360 × 640 dp (`PhoneWithFontScale`): cada fila de «¿Quién eres?» cabe completa en la lista (D-14); «Agregar track» baja debajo de «Cancelar» y con la fuente normal siguen en la misma línea (D-15); el último álbum queda por encima de «Crear álbum» (D-16); una tarjeta de álbum cabe completa en la grilla y la insignia del perfil crece y sigue redonda (D-17).

## 7. Recorrido con TalkBack (A11Y-02)

_Pendiente._ Este recorrido lo tiene que hacer una persona: TalkBack no responde a los gestos que envía `adb shell input` (se probó en el moto e20 con TalkBack 17.1 y el foco no se movió), así que no se puede automatizar.

**Cómo hacerlo** (unos 30 minutos, en un físico con TalkBack activado y la pantalla cubierta o con la «cortina de pantalla» de TalkBack):
- Gestos: deslizar a la derecha o a la izquierda = siguiente o anterior elemento; doble toque = activar; deslizar hacia arriba y luego a la derecha = menú de lectura (para saltar por **encabezados**); deslizar hacia abajo y luego a la izquierda = atrás.
- En cada recorrido anotar: si se completa, si el orden de lectura es lógico, si cada botón tiene nombre y si se anuncian estado, errores y cambios.

| # | Recorrido | Qué se debe oír | Resultado |
|---|---|---|---|
| ONB | Elegir «Coleccionista» y un coleccionista en «¿Quién eres?» | Encabezado «¿Quién eres?»; cada fila como botón de opción con su estado («seleccionado / no seleccionado»); «Continuar» deshabilitado hasta elegir | _Pendiente_ |
| HU01 | Buscar «Abbey» y filtrar por «Rock» | Pestañas con rol de pestaña y estado seleccionado; «N resultados» al filtrar; tarjeta leída como un solo elemento | _Pendiente_ |
| HU02 | Abrir un álbum y llegar a las reseñas | Encabezados por sección (Tracks, Reseñas); reseña agrupada con «Calificación: 4 de 5»; intérprete como enlace | _Pendiente_ |
| HU03 | Filtrar «Bandas» | Pestañas con estado; fila «Queen, Banda» como un elemento | _Pendiente_ |
| HU04 | Abrir un músico y su banda | «Foto de …»; encabezados Banda y Discografía | _Pendiente_ |
| HU05 | Buscar un coleccionista sin resultados y limpiar | Encabezado «Esta funda está vacía»; botón «Limpiar búsqueda» | _Pendiente_ |
| HU06 | Abrir un coleccionista | Teléfono y correo con su etiqueta; encabezados Artistas favoritos y Colección | _Pendiente_ |
| HU07 | Enviar el formulario vacío y luego completarlo | Cada campo con su etiqueta; errores anunciados al enviar; confirmación al crear | _Pendiente_ |
| HU08 | Agregar un track con duración inválida y luego válida | Encabezado «Nuevo track»; error de duración anunciado; «Agregar track» con nombre | _Pendiente_ |

## 8. Cómo repetir el análisis

```bash
# Automático (ATF), con el backend arriba y el emulador conectado
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.dev.wine.music.app.a11y.AccessibilityAuditE2ETest \
  -Pandroid.injected.androidTest.leaveApksInstalledAfterRun=true
adb pull /sdcard/Android/data/com.dev.wine.music.app/files/a11y   # reporte .md y capturas
```

Con Accessibility Scanner: activar *Prueba de accesibilidad* en Ajustes → Accesibilidad, abrir cada pantalla, tocar el botón azul → **Instantánea**, y revisar la lista de sugerencias.
