---

# Historia de Usuario: HU05 · Consultar el listado de coleccionistas

* **ID:** HU05
* **Prioridad:** Media
* **Estimación:** 3 puntos

## Descripción
**Como** usuario visitante,  
**quiero** consultar el listado de coleccionistas,  
**para** seleccionar el que más me interese.

## Criterios de Aceptación
- [x] La lista muestra cada coleccionista con sus iniciales, su nombre y su correo.
- [x] La búsqueda por nombre o correo filtra la lista ya cargada, sin nuevas llamadas al servicio.
- [x] Si la búsqueda no tiene resultados, se muestra un mensaje de «sin resultados».
- [x] Tocar un coleccionista abre su detalle (HU06). *Conectado en el sprint 3 con `CollectorDetailRoute` (PR #51).*
- [x] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra un mensaje de error con «Reintentar».

## Implementación y pruebas (sprint 2)

* Rama `feature/hu05-listado-coleccionistas`. Pantalla `CollectorListScreen`, `CollectorListViewModel`; búsqueda e iniciales compartidas con el onboarding en `ui/collector/CollectorSearch.kt`.
* Diseño: [SP02 · Arquitectura › HU05](SP02‐Arquitectura#hu05--listado-de-coleccionistas). Casos de prueba: [SP02 · Estrategia de pruebas › HU05](SP02‐Estrategia‐de‐pruebas#hu05--listado-de-coleccionistas).
* Resultados (14/11/2026, HONOR LGN-NX3, Android 15): 11 unitarias, 8 de UI de componente, 6 E2E Compose y el escenario Kraken K-HU05-01, todas en verde.

## Sprint 3

* La fila del coleccionista abre su detalle (HU06) con `CollectorDetailRoute(collectorId)` ([PR #51](https://github.com/jhon0520/Andes-Vynils-App/pull/51)).
* Resultados del 21/11/2026 (moto e20, API 30, backend local): las E2E Compose de HU05 y el escenario K-HU05-01 en verde.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `GET /collectors`
* Diseño de la HU05 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-7&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)
