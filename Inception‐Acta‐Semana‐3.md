# Sprint 2 · Acta de reunión · Semana 6

| Campo | Valor |
|---|---|
| Fecha | Domingo 15 de noviembre de 2026 |
| Medio | Reunión sincrónica por Slack (huddle) |
| Asistentes | Jhon Edman Linares Rivera · Jesús Enrique Quesada Díaz · Nicolas Zambrano Madero · Juan Martin Santos Ayala |
| Ausentes | [confirmar] |
| Evidencia | Captura de la reunión en el [documento de actas del equipo](https://docs.google.com/document/d/18FE3xbBaMrto_UNlFDcZVraxfUT13bbsTulDw_RbJc0/edit?tab=t.0) |

## Temas tratados: cierre de la iteración 2 (Sprint 2)

- Se revisaron los comentarios del avance (W5, 47 %) y se identificó lo que faltaba: buenas prácticas de ANR y memoria, micro-optimizaciones, estrategia de pruebas, perfilamiento, resultados de pruebas con sus defectos, y la reflexión de la estimación con el burndown del Sprint 1.
- Se implementaron las buenas prácticas de ANR y memoria (dispatchers inyectados con Hilt, caché en memoria con LruCache y Coil) y las micro-optimizaciones (PR #44); Jhon subió además su PR de rendimiento (#41).
- Se corrigieron los defectos D-04, D-05 y D-06 y se registraron como issues (#38, #39 y #43).
- Se integró la HU04 a develop (#40) y se completó la HU05 según sus criterios y el wireframe (PR #46).
- Se creó la suite de perfilamiento `e2e/profiling` y se perfilaron los recorridos en un dispositivo físico (HONOR 400 Smart): 0 ANR, 0 cierres y memoria estable entre 112 y 116 MB.
- Se ejecutaron las pruebas automatizadas: 124 unitarias, 98 de UI y E2E Compose y 9 escenarios Kraken, todas en verde, y lint sin errores.
- Se actualizaron la wiki (documentos SP02) y el README.

## Resultados

- La iteración 2 queda con ANR, memoria y micro-optimizaciones implementados y evidenciados con pruebas y perfilamiento.
- La HU04 y la HU05 quedan implementadas y con pruebas automatizadas en verde.
- Quedan pendientes: conectar la HU05 con la HU06, revisar el jank de los cambios de pantalla (H-2) y repetir P-HU02 y P-HU03 con el proxy (H-4).