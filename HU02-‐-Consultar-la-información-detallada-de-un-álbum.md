# Historia de Usuario: HU02 · Consultar el detalle de un álbum

* **ID:** HU02
* **Prioridad:** Alta
* **Estimación:** 5 puntos

## Descripción
**Como** usuario visitante o coleccionista,  
**quiero** ver el detalle de un álbum,  
**para** ampliar la información sobre él.

## Criterios de Aceptación
- [ ] Muestra la portada con el vinilo, el sello, la fecha de lanzamiento (dd/mm/aaaa), el género y la cantidad de tracks.
- [ ] Muestra el Interprete; tocar uno abre su detalle (HU04).
- [ ] La descripción aparece recortada.
- [ ] El tracklist muestra cada track numerado por lado (A1, A2…, An) con su duración en mm:ss; si no hay tracks, se muestra un estado vacío.
- [ ] Las reseñas muestran el texto, el autor y la calificación de 0 a 5 estrellas; si no hay reseñas, se muestra un estado vacío.
- [ ] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra una ilustración asociado a un error y un botón de  «Reintentar».
- [ ] Con perfil coleccionista se muestra el botón «Agregar track» (HU08); el visitante no lo ve.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `GET /albums/{id}`
* Diseño de la HU02 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-4&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)

