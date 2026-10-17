# Historia de Usuario: HU08 · Asociar tracks a un álbum

* **ID:** HU08
* **Prioridad:** Media
* **Estimación:** 5 puntos

## Descripción
**Como** coleccionista,  
**quiero** agregar tracks a un álbum,  
**para** actualizar el catálogo.

## Criterios de Aceptación
- [ ] El botón «Agregar track» aparece en el detalle del álbum solo con perfil coleccionista, y también se llega desde la confirmación de HU07.
- [ ] La hoja de agregar track muestra el álbum, los tracks actuales y la posición que ocupará el nuevo (por ejemplo, A3).
- [ ] Nombre y duración son obligatorios; la duración usa el formato mm:ss con segundos entre 00 y 59.
- [ ] El botón «Agregar track» queda deshabilitado mientras falte un dato o la duración no sea válida.
- [ ] Al guardar, la hoja se cierra y el detalle del álbum muestra el track nuevo en el tracklist.
- [ ] Si el servicio falla, se muestra el mensaje de error y se conservan los datos ingresados.
- [ ] «Cancelar» cierra la hoja sin cambios.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `POST /albums/{id}/tracks`
* Diseño de la HU08 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=3-13&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)