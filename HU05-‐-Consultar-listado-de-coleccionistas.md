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
- [ ] La lista muestra cada coleccionista con sus iniciales, su nombre y su correo.
- [ ] La búsqueda por nombre o correo filtra la lista ya cargada, sin nuevas llamadas al servicio.
- [ ] Si la búsqueda no tiene resultados, se muestra un mensaje de «sin resultados».
- [ ] Tocar un coleccionista abre su detalle (HU06).
- [ ] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra un mensaje de error con «Reintentar».

## Notas Técnicas / Adjuntos
* Endpoint asociado: `GET /collectors`
* Diseño de la HU06 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-7&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)
