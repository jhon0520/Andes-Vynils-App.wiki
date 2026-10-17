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
- [ ] Si la portada no carga, se muestra una funda de color con el nombre del álbum y el sello.
- [ ] La búsqueda por nombre de álbum o de intérprete filtra la lista ya cargada, sin hacer nuevas llamadas al servicio.
- [ ] El filtro por género ofrece Todos, Salsa, Rock, Clásica y Folk, y se combina con la búsqueda.
- [ ] Si la búsqueda o el filtro no tienen resultados, se muestra un mensaje de «sin resultados».
- [ ] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra un mensaje de error con el botón «Reintentar».
- [ ] Tocar un álbum abre su detalle (HU02).
- [ ] El botón «Crear álbum» solo aparece con el perfil coleccionista y abre el formulario de HU07.

## Notas Técnicas / Adjuntos
* Endpoint asociado: `GET /albums`
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)