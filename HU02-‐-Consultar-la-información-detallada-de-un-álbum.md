# Historia de Usuario: HU02 · Consultar el detalle de un álbum

* **ID:** HU02
* **Prioridad:** Alta
* **Estimación:** 5 puntos

## Descripción
**Como** usuario visitante,  
**quiero** ver el detalle de un álbum,  
**para** ampliar la información sobre él.

## Criterios de Aceptación
- [ ] Muestra la portada con el vinilo, el sello, la fecha de lanzamiento (dd/mm/aaaa), el género y la cantidad de tracks.
- [ ] Muestra el o los intérpretes; tocar uno abre su detalle (HU04).
- [ ] La descripción aparece recortada, con la opción «Leer más» para verla completa.
- [ ] El tracklist muestra cada track numerado por lado (A1, A2…) con su duración en mm:ss; si no hay tracks, se muestra un estado vacío.
- [ ] Las reseñas muestran el texto, el autor y la calificación de 0 a 5 estrellas; si no hay reseñas, se muestra un estado vacío.
- [ ] Si el álbum no existe (respuesta 404), se muestra la pantalla de «no encontrado» con opción de volver.
- [ ] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra un mensaje de error con «Reintentar».
- [ ] Con perfil coleccionista se muestra el botón «Agregar track» (HU08); el visitante no lo ve.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `GET /albums/{id}`
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

