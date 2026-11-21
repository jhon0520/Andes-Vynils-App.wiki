# SP03 · Velocidad y reflexión de la estimación del sprint 2

**Wine Music (Vinilos)** · Equipo 10 · Revisión hecha al inicio del sprint 3 (semana 7), como pide la iteración 3: comparar lo estimado para el sprint 2 con la ejecución real, graficar la velocidad y sacar decisiones para el sprint 3. La misma revisión del sprint 1 está en [SP02 · Velocidad y estimación](SP02‐Velocidad‐y‐estimación).

## 1. Qué se comprometió y qué se entregó

| HU | Puntos estimados (inception) | Desarrolló | Integrada en `develop` | PR | Issue cerrado | Horas reales | Estado al cierre (15/11) |
|---|---:|---|---|---|---|---:|---|
| [HU04 · Detalle de artista](HU04-‐-Consultar-la-información-detallada-de-un-artista) | 8 | Juan Martín Santos | 14/11/2026 16:44 | [#40](https://github.com/jhon0520/Andes-Vynils-App/pull/40), [#42](https://github.com/jhon0520/Andes-Vynils-App/pull/42), [#45](https://github.com/jhon0520/Andes-Vynils-App/pull/45) | 14/11/2026 | 8 horas | Terminada |
| [HU05 · Listado de coleccionistas](HU05-‐-Consultar-listado-de-coleccionistas) | 3 | Nicolás Zambrano | 14/11/2026 20:49 | [#46](https://github.com/jhon0520/Andes-Vynils-App/pull/46) | 14/11/2026 | 8 horas | Terminada |
| [HU06 · Detalle de coleccionista](HU06-‐-Consultar-la-información-detallada-de-coleccionista) | 5 | Jhon Linares | No (pasó al sprint 3; integrada el 21/11/2026 con el [PR #51](https://github.com/jhon0520/Andes-Vynils-App/pull/51)) | — | 21/11/2026 | 8 horas (en el sprint 3) | *Carry over* al sprint 3 |
| **Total** | **16** | | | | | 16 (sprint 2) | **11 de 16 puntos (69 %)** |

Fechas en hora de Colombia, tomadas de GitHub (fecha de *merge* de cada PR a `develop`). Cada HU tomó 8 horas de implementación; las de HU06 se invirtieron en el sprint 3.

**Velocidad del sprint 2: 11 puntos** (2 HU), frente a 15 puntos del sprint 1. Se alcanzó el hito de 5 HU acumuladas (HU01–HU05), pero quedó pendiente HU06.

### Trabajo del sprint que no tenía puntos

Además de las HU, el sprint 2 integró a `develop` trabajo transversal que no estaba estimado en puntos y, por eso, no aparece en el burndown:

| Trabajo | PR | Integrado |
|---|---|---|
| Micro-optimizaciones: R8, reducción de recursos y Lint (issue #29) | [#31](https://github.com/jhon0520/Andes-Vynils-App/pull/31) | 08/11/2026 |
| Correcciones de la retroalimentación del sprint 1 | [#32](https://github.com/jhon0520/Andes-Vynils-App/pull/32) | 08/11/2026 |
| Onboarding (selección de perfil visitante o coleccionista) con E2E | [#33](https://github.com/jhon0520/Andes-Vynils-App/pull/33) | 08/11/2026 |
| Rediseño del catálogo y del detalle de álbum | [#36](https://github.com/jhon0520/Andes-Vynils-App/pull/36) | 08/11/2026 |
| Instalación en Android L, API 21–23 (issue #28) | [#31](https://github.com/jhon0520/Andes-Vynils-App/pull/31) | 08/11/2026 |
| Rendimiento: caché de repositorios y *dispatchers* | [#41](https://github.com/jhon0520/Andes-Vynils-App/pull/41), [#44](https://github.com/jhon0520/Andes-Vynils-App/pull/44) | 14/11/2026 |
| Perfilamiento y su documentación | [#47](https://github.com/jhon0520/Andes-Vynils-App/pull/47) | 14/11/2026 |

## 2. Gráfica de velocidad (burndown) del sprint 2

![Burndown del sprint 2](images/burndown-sp02.png)

- **Eje X:** días del sprint 2, del lunes 02/11 al domingo 15/11/2026 (semanas 5 y 6).
- **Eje Y:** puntos de historia que faltan por integrar a `develop` al final de cada día.
- **Ideal:** 16 puntos repartidos de forma pareja en los 14 días (unos 1,14 puntos por día).
- **Real:** la línea sigue en 16 puntos hasta el 13/11. El 14/11 bajan 11 puntos (HU04 y HU05) y el sprint cierra con 5 puntos pendientes (HU06), que pasan al sprint 3.

**Comparación con el sprint 1:** la forma de la curva se repite. En los dos sprints la línea real queda plana casi todo el sprint y cae en los dos últimos días. La diferencia es que en el sprint 1 se alcanzó a llegar a 0 y en el sprint 2 no.

## 3. Reflexión: estimado frente a real

**Lo que salió bien**

- Se cumplió el hito de la iteración: **5 HU acumuladas** (HU01–HU05) con pruebas unitarias, E2E Compose y Kraken ([resultados del sprint 2](SP02‐Estrategia‐de‐pruebas#14-resultados-de-ejecución-y-defectos)).
- La priorización acordada en D5 funcionó: se aseguraron primero HU04 y HU05, y HU06 era la que estaba prevista para moverse si faltaba tiempo.
- Los issues de HU04 y HU05 se cerraron el mismo día del *merge* (D4 cumplida), así que el tablero quedó al día al cierre.
- El trabajo transversal sí se integró de forma más temprana: cuatro PR llegaron a `develop` el 08/11, en la mitad del sprint.

**Lo que no salió como se estimó**

1. **El compromiso superó la velocidad medida.** Se comprometieron 16 puntos cuando la velocidad del sprint 1 fue de 15, y el sprint 2 traía además mucho trabajo transversal (desempeño, micro-optimizaciones, perfilamiento en 3 dispositivos, onboarding y rediseño de álbum). Ese trabajo consumió buena parte de la capacidad del equipo y no estaba estimado, por lo que el compromiso real fue bastante mayor que 16 puntos.
2. **Las HU se volvieron a integrar al final.** Aunque la decisión D1 era partir cada HU en tareas de máximo un día, no se crearon esas tareas en el tablero: el milestone SP02 solo tiene los issues de las HU y de los defectos. Por eso el burndown no se movió hasta el 14/11, igual que en el sprint 1.
3. **HU04 costó más de lo previsto.** Necesitó tres PR (#40, #42 y #45) y la corrección del defecto D-06 ([#43](https://github.com/jhon0520/Andes-Vynils-App/issues/43)), detectado en el perfilamiento el mismo día de la entrega.
4. **El trabajo transversal se estimó solo a medias.** La decisión D2 pedía estimarlo en puntos; se crearon los issues #28 y #29 en el milestone, pero sin puntos, así que su costo no se ve en la velocidad.
5. **HU06 se re-estimó al alza.** Al planear el sprint 3 se vio que, además del detalle, debía conectarse la navegación desde HU05 y crear el componente de calificación (`RatingStars`), así que pasó de 5 a 8 puntos.
6. **Los puntos no fueron proporcionales al esfuerzo.** HU04 (8 puntos) y HU05 (3 puntos) tomaron las mismas 8 horas de implementación. HU05 resultó más costosa de lo estimado porque, con la arquitectura base ya armada, cada HU arrastra un costo fijo parecido: pruebas unitarias, E2E Compose, escenario Kraken, perfilamiento y documentación. Para el sprint 3 conviene incluir ese costo fijo en la estimación de cada HU.

### Seguimiento de las decisiones del sprint 1

| # | Decisión | Resultado en el sprint 2 |
|---|---|---|
| D1 | Tareas de máximo 1 día por HU | No se cumplió: no hubo tareas por HU en el tablero y el burndown volvió a quedar plano. |
| D2 | Estimar el trabajo transversal | Parcial: hubo issues (#28, #29), pero sin puntos. |
| D3 | Integrar a `develop` al menos una vez por semana por persona | Parcial: el trabajo transversal se integró el 08/11, pero las HU llegaron el 14/11. |
| D4 | Cerrar los issues desde el PR | Cumplida para HU04 y HU05 (cerradas el mismo día del *merge*). |
| D5 | Ajustar el compromiso a la velocidad y priorizar HU04 y HU05 | Cumplida la priorización; el compromiso total quedó por encima de la capacidad real. |

## 4. Decisiones para el sprint 3

Estas decisiones recogen la reflexión anterior y los compromisos de la [retrospectiva del sprint 2](SP03‐Retrospectiva‐SP02).

| # | Decisión | Cómo se verifica |
|---|---|---|
| D6 | Comprometer en el sprint 3 las HU pendientes: HU06 (8, re-estimada) + HU07 (8) + HU08 (5) = **21 puntos**, por encima de la velocidad medida (11–15), y por eso empezar por ellas en la primera semana. | Las tres HU integradas a `develop` en la semana 7 (cumplido el 21/11 con los PR #48–#51). |
| D7 | Dejar la semana 8 para el trabajo transversal de la entrega final, estimado en puntos: accesibilidad (análisis con Accessibility Scanner y correcciones), pruebas de reconocimiento, perfilamiento de HU06–HU08 en 3 dispositivos físicos y release. | Esos ítems aparecen como issues con puntos en el milestone SP03. |
| D8 | Partir el trabajo en tareas de máximo un día y actualizar el tablero a diario, no al final de la semana. | El burndown del sprint 3 baja antes del último fin de semana. |
| D9 | Abrir los PR a más tardar el jueves y correr las pruebas y el emulador API 21 antes de cada *merge*. | Fecha de apertura de los PR y resultados de las pruebas en el acta de la semana 8. |
| D10 | Registrar las horas reales por HU al cerrar cada una, para comparar puntos con horas. | La columna de horas reales de esta página y la del sprint 3 completas. |
