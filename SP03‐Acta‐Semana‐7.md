# Sprint 3 · Acta de reunión · Semana 7

| Campo | Valor |
|---|---|
| Fecha | Sábado 21/11/2026 |
| Medio | Reunión sincrónica por Slack |
| Asistentes | Jhon Edman Linares Rivera, Jesús Enrique Quesada Diaz, Nicolás Zambrano Madero |
| Evidencia | [Documento de actas del equipo · Semana 7](https://docs.google.com/document/d/18FE3xbBaMrto_UNlFDcZVraxfUT13bbsTulDw_RbJc0/edit?usp=sharing) |

## Avance de la iteración 3 (sprint 3)

- Se revisaron las instrucciones y la rúbrica de la entrega final, y se identificaron los pendientes para completar las HU01 a HU08.
- Se repasaron los pendientes de la semana 6: navegación de HU05 a HU06, *jank* en los cambios de pantalla (H-2), repetir P-HU02 y P-HU03 con el proxy (H-4) y completar las actas de las semanas 5 y 6.

## Avance de historias de usuario

- **HU06 · Detalle de coleccionista** ([PR #51](https://github.com/jhon0520/Andes-Vynils-App/pull/51)): Jhon la integró a `develop`.
  - Se agregaron el endpoint en `CollectorApi`, el caso de uso `GetCollectorDetailUseCase`, el mapper y la pantalla `CollectorDetailScreen` con su ViewModel.
  - Se creó el componente `RatingStars` para mostrar la calificación.
  - Se conectó la navegación desde el listado de coleccionistas (HU05) hasta el detalle, con lo que se cierra el TODO de `WineMusicNavHost`.
  - Pruebas: unitarias de mapper, repositorio, caso de uso y ViewModel; UI de componente; E2E Compose del flujo feliz y de errores; y el escenario Kraken `HU06-collector-detail`.
- **HU07 · Crear álbum** ([PR #48](https://github.com/jhon0520/Andes-Vynils-App/pull/48)): la desarrolló Juan Martín.
  - Se crearon el formulario `AlbumCreateScreen` con validaciones, el caso de uso `CreateAlbumUseCase` y el DTO `AlbumRequestDto`.
  - Se agregó una máscara para la fecha de lanzamiento (`MaskedDigitsTransformation`) y un acceso desde el catálogo de álbumes.
  - Pruebas: unitarias de repositorio, caso de uso y ViewModel; UI de componente; E2E Compose del flujo feliz y de errores; y el escenario Kraken `HU07-album-create`.
- **HU08 · Asociar track a un álbum** ([PR #49](https://github.com/jhon0520/Andes-Vynils-App/pull/49)): la desarrolló Juan Martín.
  - Se crearon la hoja `AddTrackSheet` desde el detalle del álbum, el caso de uso `AddTrackUseCase` y el DTO `TrackRequestDto`.
  - Pruebas: unitarias, UI de componente, E2E Compose del flujo feliz y de errores, y el escenario Kraken `HU08-add-track`.
- HU07 y HU08 se integraron a `develop` en el [PR #50](https://github.com/jhon0520/Andes-Vynils-App/pull/50).
- Con esto quedan implementadas las 8 HU del proyecto (HU01–HU08).

## Retrospectiva del sprint 2

Se hizo con la técnica Empezar · Dejar · Continuar. El detalle está en [Retrospectiva del sprint 2](SP03‐Retrospectiva‐SP02).

- Seguimiento de compromisos anteriores: 3 de 5 cumplidos y 2 en curso.
- Temas más votados: abrir los PR con más anticipación; mantener las sesiones sincrónicas de mitad de semana; probar en API 21 y correr las pruebas antes de hacer merge.
- Compromisos nuevos: PR a más tardar el jueves; pruebas y API 21 antes del merge; tareas de máximo un día; respuesta a comentarios de PR en menos de 24 h; *pair programming* en la HU de mayor riesgo.

## Resultados de las pruebas (21/11, HONOR 400 Smart LGN-NX3, Android 15)

| Suite | Resultado |
|---|---|
| Pruebas unitarias | 170 de 170 |
| Lint con configuración estricta | 0 errores |
| UI de componente y E2E Compose | 140 de 140 |
| Escenarios Kraken | 12 de 12 |
| Emulador Lollipop (API 21), hasta HU08 | 140 de 140 instrumentadas y 12 de 12 Kraken |

## Resultados de la reunión

- Las HU06, HU07 y HU08 quedan implementadas e integradas a `develop`, con pruebas unitarias, de UI, E2E Compose y Kraken.
- Queda resuelta la navegación de HU05 al detalle de coleccionista.
- Tareas pendientes para la entrega final (domingo 29/11):
  - [ ] Ejecutar la suite completa en un emulador API 21 y en el dispositivo físico, y registrar los resultados.
  - [ ] Hacer el perfilamiento de HU06, HU07 y HU08 en al menos 3 dispositivos físicos.
  - [ ] Revisar el *jank* de los cambios de pantalla (H-2) y repetir P-HU02 y P-HU03 con el proxy (H-4).
  - [ ] Actualizar la wiki del sprint 3 (arquitectura con HU06–HU08, estrategia de pruebas, resultados, burndown y retrospectiva).
  - [ ] Registrar como issues los defectos que aparezcan.
  - [ ] Hacer el merge de `develop` a `main`, etiquetar el release y actualizar el APK en `distributions/`.
