# Historia de Usuario: HU01 · Consultar catálogo de álbumes

* **ID:** HU01
* **Prioridad:** Alta
* **Estimación:** 5 puntos

## Descripción
**Como** usuario visitante,  
**quiero** navegar el catálogo de los álbumes,  
**para** escoger los que más me interesan.

## Criterios de Aceptación
- [ ] El catálogo muestra todos los álbumes en una cuadrícula de dos columnas, con portada, nombre, intérprete, año y género.
- [ ] Si el catálogo no carga, se muestra una funda con mensaje de error asociado al fallo.
- [ ] La búsqueda por nombre de álbum o de intérprete filtra la lista ya cargada, sin hacer nuevas llamadas al servicio.
- [ ] El filtro por género ofrece categorías de acuerdo a la colección de álbumes presentes en la lista.
- [ ] Si la búsqueda o el filtro no tienen resultados, se muestra una ilustración asociada al mensaje «sin resultados».
- [ ] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra una ilustración asociada a un error con el botón «Reintentar».
- [ ] Tocar un álbum abre su detalle (HU02).
- [ ] El botón «Crear álbum» solo aparece con el perfil coleccionista y abre el formulario de HU07.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `GET /albums`
* Diseño de la HU01 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-3&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)