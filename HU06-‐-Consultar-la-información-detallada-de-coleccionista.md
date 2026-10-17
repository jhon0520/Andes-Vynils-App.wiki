# Historia de Usuario: HU06 · Consultar el detalle de un coleccionista

* **ID:** HU06
* **Prioridad:** Media
* **Estimación:** 8 puntos

## Descripción
**Como** usuario visitante,  
**quiero** ver el detalle de un coleccionista,  
**para** conocer sus gustos musicales.

## Criterios de Aceptación
- [ ] Muestra el nombre del coleccionista y sus datos de contacto: teléfono y correo.
- [ ] Muestra sus artistas favoritos; tocar uno abre su detalle (HU04).
- [ ] Muestra los álbumes de su colección con precio y estado (Activo o Inactivo); tocar uno abre su detalle (HU02).
- [ ] Muestra las reseñas que ha escrito, con su calificación y el álbum al que pertenecen.
- [ ] Cada sección sin datos (favoritos, colección o reseñas) muestra un mensaje vacío.
- [ ] Si el coleccionista no existe (respuesta 404), se muestra la pantalla de «no encontrado».
- [ ] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra un mensaje de error con «Reintentar».

## Notas Técnicas / Adjuntos
* Endpoints asociados: `GET /collectors/{id}` y `GET /collectors/{id}/albums`
* El precio no trae moneda en el servicio, por lo que se muestra sin símbolo de moneda.
* Diseño de la HU06 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=3-9&t=eAkbsfly3dKv5HI9-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)
