# Historia de Usuario: HU07 · Crear un álbum

* **ID:** HU07
* **Prioridad:** Alta
* **Estimación:** 8 puntos

## Descripción
**Como** coleccionista,  
**quiero** agregar un álbum al listado,  
**para** que quede disponible en el catálogo de Vinilos.

## Criterios de Aceptación
- [ ] El formulario se abre desde el botón «Crear álbum» del catálogo, visible solo con perfil coleccionista.
- [ ] Son obligatorios: URL de la portada, nombre, fecha de lanzamiento, género, sello y descripción.
- [ ] La URL de la portada debe empezar por https://; al pegarla se muestra una vista previa de la portada.
- [ ] La fecha de lanzamiento usa el formato dd/mm/aaaa y no puede ser futura.
- [ ] El género se elige entre Clásica, Salsa, Rock y Folk (valores del servicio: Classical, Salsa, Rock, Folk); el sello, entre Sony Music, EMI, Discos Fuentes, Elektra y Fania Records.
- [ ] La descripción admite hasta 500 caracteres y muestra el contador.
- [ ] El botón «Crear álbum» permanece deshabilitado hasta que el formulario sea válido.
- [ ] Cada error aparece bajo su campo, y un aviso arriba indica cuántos campos revisar.
- [ ] Durante el envío el botón muestra que está enviando y no permite un segundo envío.
- [ ] Si el servicio rechaza o falla (400, 412 o 500), se muestra el mensaje y se conservan los datos ingresados.
- [ ] Al crear el álbum se confirma con las opciones «Agregar tracks» (HU08), «Ver álbum» y «Ahora no», y el álbum aparece en el catálogo.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `POST /albums`
* Diseño de la HU07 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-9&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)