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
| Defectos del recorrido con TalkBack (A11Y-02) | 3 (D-18 a D-20) | **0**: corregidos en [#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67), ver §7 |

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
| D-18 | _Sin issue_ | Los cambios de estado no se anuncian: resultados al filtrar o buscar, confirmación al guardar un track y el aviso «Revisa N campos.» | TalkBack (A11Y-02) | HU01, HU05, HU07, HU08 | [#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67): Anuncios de estado con `AnnounceOnChange` (resultados al filtrar o buscar en HU01, HU03, HU05 y «¿Quién eres?», aviso del formulario) y confirmación «Se agregó el track «…»» en HU08 |
| D-19 | _Sin issue_ | El intérprete y «Leer más» del detalle del álbum se activan pero no se anuncian como botón o enlace | TalkBack (A11Y-02) | HU02 | [#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67): El `clickable` va en una caja alrededor del texto: TalkBack dice «Queen. Botón» y «Leer más. Botón» |
| D-20 | _Sin issue_ | Lecturas fragmentadas o repetidas: tracks en 3 paradas, metadatos del álbum en 4, teléfono y correo dos veces, «Portada de .» en la vista previa | TalkBack (A11Y-02) | HU02, HU06, HU07 | [#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67): Track y línea de metadatos en una sola parada; teléfono y correo leídos una vez; «Vista previa de la portada» sin nombre |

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

**Cómo se probó** (22/11/2026, `develop` @ `fed7034`, BackVynils local, Motorola moto e20 con Android 11 y TalkBack 17.1): las 8 HU y el onboarding se recorrieron **solo con TalkBack**, sin tocar la pantalla. TalkBack no reconoce los gestos que envía `adb shell input`, así que se manejó con sus **atajos de teclado** desde un teclado virtual (`adb shell hid -`): Acción + → / ← para ir al elemento siguiente o anterior, y Acción + Espacio para activar. El orden del foco y los anuncios son los mismos que con gestos. Lo que TalkBack dijo en cada paso se tomó de su registro detallado (`Speaking fragment text=…`).

- Script y cómo repetirlo: [`e2e/a11y/talkback/`](https://github.com/jhon0520/Andes-Vynils-App/tree/develop/e2e/a11y/talkback).
- Transcripción completa (367 pasos): [`transcript-moto-e20.txt`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/e2e/a11y/talkback/transcript-moto-e20.txt).

| # | Recorrido | Lo que dijo TalkBack (extracto) | Resultado |
|---|---|---|---|
| ONB | Elegir «Coleccionista» y a Manolo Bellon en «¿Quién eres?» | «¿CÓMO QUIERES INGRESAR?. Encabezado» · «Coleccionista. Comenta, marca favoritos y gestiona tu colección. Botón» · «¿Quién eres?. Encabezado» · «Sin seleccionar. Manolo Bellon. manollo@caracol.com.co. Botón de selección» → «Seleccionado» · «Continuar como Manolo Bellon. Botón» | Se completa |
| HU01 | Filtrar por «Rock» y buscar «Abbey» | «Álbumes. Encabezado» · «Rock. Pestaña» → «seleccionado» · «Portada de Abbey Road. Abbey Road. The Beatles. 1969 · ROCK. Botón» | Se completa. El cambio de resultados no se anuncia (D-18) |
| HU02 | Abrir Abbey Road y llegar a la reseña | «Abbey Road. Encabezado» · «LADO A. Encabezado» · «RESEÑAS · 1. Encabezado» · «“Un clásico que nunca pasa de moda.”. Ana María Rodríguez. Calificación: 5 de 5» | Se completa. «The Beatles» y «Leer más» sin rol (D-19); cada track en 3 paradas (D-20) |
| HU04 | Activar el intérprete «The Beatles» | «Foto de The Beatles. Imagen» · «The Beatles. Encabezado» · «INTEGRANTES · 4. Encabezado» · «DISCOGRAFÍA · 3. Encabezado» · «Portada de Let It Be. Let It Be. 1970 · EMI. Botón» | Se completa |
| HU03 | Ir a Artistas y filtrar «Bandas» | «Artistas. Pestaña. 2 de 3» · «Bandas. Pestaña. 3 de 3» → «seleccionado» · «Foto de Queen. Queen. Banda. Botón» | Se completa |
| HU05 | Buscar un coleccionista sin resultados y limpiar | «0 resultados» · «Esta funda está vacía. Encabezado» · «Limpiar búsqueda. Botón» → «Texto borrado» | Se completa. «0 resultados» no se anuncia solo (D-18) |
| HU06 | Abrir a Ana María Rodríguez | «Ana María Rodríguez. Encabezado» · «ARTISTAS FAVORITOS · 3. Encabezado» · «COLECCIÓN · 3. Encabezado» · «Portada de Abbey Road. Abbey Road. PRECIO: 60 · ACTIVO. Botón» | Se completa. Teléfono y correo se leen dos veces (D-20) |
| HU07 | Crear «TalkBack A11Y» (Rock, EMI) | «Datos del álbum. Encabezado» · «Error: Entrada no válida. Editando. Editar casilla. Nombre. Este campo es obligatorio.» · «Género. Lista desplegable» → «Ventana emergente» · «Diálogo» · ««TalkBack A11Y» ya está en el catálogo.» · «Agregar tracks. Botón» | Se completa. «Crear álbum» queda inhabilitado hasta que el formulario es válido, así que el formulario vacío no se puede enviar; los errores aparecen al salir de cada campo y se leen con el campo |
| HU08 | Agregar «Prueba» con 05:99 y luego 04:30 | «Hoja inferior» · «Nuevo track. Encabezado» · «Será el track A1» · «…Duración (mm:ss). Usa el formato mm:ss, con segundos entre 00 y 59.» · «Agregar track. Botón. Inhabilitado» | Se completa. Al guardar no se anuncia nada (D-18); el track aparece en «LADO A» |

**Lo que funciona bien:** cada pantalla tiene su título como encabezado y las secciones se pueden recorrer por encabezados; las filas y tarjetas se leen como un solo elemento con su rol; las pestañas dicen «Pestaña, 2 de 3» y su estado; los botones de opción de «¿Quién eres?» dicen «Seleccionado» o «Sin seleccionar»; los campos dicen su etiqueta y su error específico; los botones deshabilitados dicen «Inhabilitado».

**Hallazgos** (también en §3):

| ID | Severidad | Hallazgo | Criterio WCAG |
|---|---|---|---|
| D-18 | Media | Los cambios de estado no se anuncian: al filtrar o buscar (HU01, HU05) no se dice cuántos resultados quedan ni «Esta funda está vacía»; al guardar un track (HU08) no hay confirmación; el aviso «Revisa N campos.» (HU07) aparece sin anunciarse | 4.1.3 Mensajes de estado |
| D-19 | Baja | En HU02, el intérprete («The Beatles», que abre HU04) y «Leer más» se activan pero no se anuncian como botón o enlace | 4.1.2 Nombre, función, valor |
| D-20 | Baja | Lecturas fragmentadas o repetidas: cada track en 3 paradas («A1», «Come Together», «4:20») y los metadatos del álbum en 4; teléfono y correo de HU06 dos veces («Teléfono: 3104567890. 3104567890»); la vista previa de la portada en HU07 se lee «Portada de .» mientras el nombre está vacío | 1.3.1 Información y relaciones (buena práctica) |

**Observaciones (no se registran como defecto):** el título «Álbum creado» del diálogo de HU07 no se lee al abrirlo (TalkBack dice «Diálogo» y el título se alcanza con «anterior»); en el catálogo la insignia del perfil se lee antes del título «Álbumes» porque está a su derecha y arriba.

**Resultado A11Y-02:** las 8 HU y el onboarding **se completan solo con TalkBack**. Quedan 3 defectos (D-18 a D-20), ninguno impide terminar una tarea.

**Después de la corrección** ([#67](https://github.com/jhon0520/Andes-Vynils-App/pull/67), en `develop` desde el 22/11/2026, mismo teléfono y método; transcripción: [`transcript-moto-e20-fixes.txt`](https://github.com/jhon0520/Andes-Vynils-App/blob/develop/e2e/a11y/talkback/transcript-moto-e20-fixes.txt)):

| Hallazgo | Antes | Después |
|---|---|---|
| D-18 · HU01 filtrar por Rock | «Rock \| seleccionado» | «Rock \| seleccionado \| 8 resultados» |
| D-18 · HU05 búsqueda sin resultados | (nada) | «0 resultados. Esta funda está vacía» |
| D-18 · HU08 guardar un track | «Wine Music App» | «Se agregó el track «Prueba»» |
| D-18 · HU07 aviso del formulario | (nada) | «Revisa 2 campos.», en la cola de TalkBack: se oye cuando el usuario hace una pausa; si sigue navegando, TalkBack lo descarta (mensaje cortés, como `aria-live="polite"`) |
| D-19 · HU02 intérprete y «Leer más» | «The Beatles» · «Leer más» | «Queen. Botón» · «Leer más. Botón» |
| D-20 · HU02 metadatos y tracks | «EMI» · «10/12/1976» · «ROCK» · «2 TRACKS»; «A1» · «Somebody to Love» · «4:56» | «EMI. 10/12/1976. ROCK. 2 TRACKS»; «A1. Somebody to Love. 4:56» |
| D-20 · HU06 contacto | «Teléfono: 3104567890. 3104567890» | «Teléfono: 3104567890» |
| D-20 · HU07 vista previa sin nombre | «Portada de . Imagen» | «Vista previa de la portada. Imagen» |

Pruebas nuevas en `TalkBackFeedbackTest` (6): los anuncios de HU01, HU05 y HU07 (y que la carga inicial no se anuncia), el rol de botón del intérprete y de «Leer más», el track y los metadatos en un solo elemento, y la descripción de la vista previa.

## 8. Cómo repetir el análisis

```bash
# Automático (ATF), con el backend arriba y el emulador conectado
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.dev.wine.music.app.a11y.AccessibilityAuditE2ETest \
  -Pandroid.injected.androidTest.leaveApksInstalledAfterRun=true
adb pull /sdcard/Android/data/com.dev.wine.music.app/files/a11y   # reporte .md y capturas
```

Con Accessibility Scanner: activar *Prueba de accesibilidad* en Ajustes → Accesibilidad, abrir cada pantalla, tocar el botón azul → **Instantánea**, y revisar la lista de sugerencias.
