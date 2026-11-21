# SP02 · Velocidad y reflexión de la estimación del sprint 1

**Wine Music (Vinilos)** · Equipo 10 · Revisión hecha al inicio del sprint 2 (semana 5), como pide la iteración 2: comparar lo estimado para el sprint 1 con la ejecución real, graficar la velocidad y sacar decisiones para el sprint 2.

## 1. Qué se comprometió y qué se entregó

| HU | Puntos estimados (inception) | Responsable en el tablero | Integrada en `develop` | PR | Issue cerrado | Horas reales | Estado al cierre (01/11) |
|---|---:|---|---|---|---|---:|---|
| [HU01 · Catálogo de álbumes](HU01-‐-Consultar-catálogo-de-álbumes) | 5 | Jesús Quesada | 31/10/2026 19:11 | [#19](https://github.com/jhon0520/Andes-Vynils-App/pull/19) | 08/11/2026 | 12 horas | Terminada |
| [HU02 · Detalle de álbum](HU02-‐-Consultar-la-información-detallada-de-un-álbum) | 5 | Jhon Linares | 01/11/2026 12:49 | [#21](https://github.com/jhon0520/Andes-Vynils-App/pull/21), [#22](https://github.com/jhon0520/Andes-Vynils-App/pull/22) | 01/11/2026 | 12 horas | Terminada |
| [HU03 · Listado de artistas](HU03-‐-Consultar-el-listado-de-artistas) | 5 | Nicolás Zambrano | 31/10/2026 20:13 | [#20](https://github.com/jhon0520/Andes-Vynils-App/pull/20) | 01/11/2026 | 12 horas | Terminada |
| **Total** | **15** | | | | | 36 | **15 de 15 puntos** |

Fechas en hora de Colombia, tomadas de GitHub (fecha de *merge* de cada PR a `develop`). Las horas reales las completa cada responsable.

**Velocidad del sprint 1: 15 puntos** (3 HU). Se cumplió el compromiso completo, pero todo se integró en los dos últimos días.

## 2. Gráfica de velocidad (burndown) del sprint 1

![Burndown del sprint 1](images/burndown-sp01.png)

- **Eje X:** días del sprint 1, del lunes 19/10 al domingo 01/11/2026 (semanas 3 y 4).
- **Eje Y:** puntos de historia que faltan por integrar a `develop` al final de cada día.
- **Ideal:** 15 puntos repartidos de forma pareja en los 14 días (unos 1,07 puntos por día).
- **Real:** la línea sigue en 15 puntos hasta el 30/10. El 31/10 bajan 10 puntos (HU01 y HU03) y el 01/11 los últimos 5 (HU02).

## 3. Reflexión: estimado frente a real

**Lo que salió bien**

- Se entregaron las 3 HU comprometidas (15 de 15 puntos), con pruebas unitarias, de componente, E2E y Kraken en verde ([resultados del sprint 1](SP01-Estrategia-de-pruebas#14-resultados-de-ejecución-y-defectos)).
- La estimación de HU01 y HU03 (5 puntos cada una) fue razonable para su alcance.

**Lo que no salió como se estimó**

1. **Todo el trabajo se integró al final.** La línea real queda plana 12 días y cae el 31/10 y el 01/11. Hubo avance durante el sprint, pero en ramas largas: ninguna HU llegó a `develop` antes del penúltimo día. Si una HU se hubiera atrasado, no habría quedado tiempo para recuperarla. Esto coincide con el comentario del tutor («No dejen todo para lo último») y con la nota «dejar todo pa lo último» de la [retrospectiva del sprint 1](SP01-Retrospectiva).
2. **Hubo trabajo sin estimar.** La semana 3 se dedicó en buena parte a la arquitectura base (PR [#11](https://github.com/jhon0520/Andes-Vynils-App/pull/11) y [#13](https://github.com/jhon0520/Andes-Vynils-App/pull/13), 25/10) y a documentación (PR [#15](https://github.com/jhon0520/Andes-Vynils-App/pull/15)). Ese trabajo no estaba en el backlog con puntos, así que no aparece en el burndown aunque consumió tiempo del sprint.
3. **HU02 era más grande que HU01 y HU03.** Se estimó igual (5 puntos), pero necesitó un segundo servicio (`GET /collectors`, para el autor de cada reseña), el manejo de errores por tipo y dos PR (#21 y #22). Fue la última en integrarse.
4. **El tablero no reflejó el estado real.** El issue de HU01 se cerró el 08/11, una semana después de integrada la HU. Así, el tablero mostraba trabajo pendiente que ya estaba hecho.

## 4. Decisiones para el sprint 2

| # | Decisión | Cómo se verifica |
|---|---|---|
| D1 | Partir cada HU en tareas (issues) de máximo 1 día, con su punto o fracción, para que el burndown se mueva a diario. | El tablero del SP02 tiene tareas por HU y el burndown del sprint 2 baja antes de la última semana. |
| D2 | Estimar también el trabajo transversal: onboarding, desempeño (dispatchers, caché, micro-optimizaciones), perfilamiento y documentación. | Esos ítems aparecen en el milestone SP02 con puntos. |
| D3 | Integrar a `develop` por PR al menos una vez por semana por persona, y no solo al final. | Hay PR mergeados en `develop` durante la semana 5. |
| D4 | Cerrar los issues desde el PR (`Closes #n`) para que el tablero no se desactualice. | Los issues de HU se cierran el mismo día del merge. |
| D5 | Ajustar el compromiso a la velocidad medida: unos 15 puntos por sprint. | El sprint 2 compromete HU04 (8) + HU05 (3) + HU06 (5) = 16 puntos, más el trabajo de desempeño. Es un poco más que la velocidad del sprint 1, así que el equipo prioriza HU04 y HU05 (las que completan las 5 HU exigidas) y deja HU06 como la primera que se puede mover al sprint 3. |

## 5. Burndown del sprint 2

El burndown y la reflexión del sprint 2 están en [SP03 · Velocidad y reflexión de la estimación del sprint 2](SP03‐Velocidad‐y‐estimación), revisión hecha al inicio del sprint 3.
