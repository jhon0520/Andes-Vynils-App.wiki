# Historia de Usuario: HU03 · Consultar el listado de artistas

* **ID:** HU03
* **Prioridad:** Alta
* **Estimación:** 5 puntos

## Descripción
**Como** usuario visitante,  
**quiero** ver el listado de artistas,  
**para** escoger los que más me interesan.

## Criterios de Aceptación
- [ ] La lista reúne músicos y bandas, obtenidos de los dos servicios, en una sola vista.
- [ ] El filtro Todos / Músicos / Bandas limita la lista al tipo elegido.
- [ ] La forma del avatar distingue el tipo: cuadrado para banda, redondo para músico.
- [ ] Cada músico indica la banda a la que pertenece o el texto «Sin banda».
- [ ] Tocar un artista abre su detalle (HU04), en la variante de banda o de músico según el tipo.
- [ ] Mientras carga se muestra un estado de carga; si alguno de los dos servicios falla, se muestra un mensaje de error con «Reintentar».
- [ ] Si un filtro no tiene artistas, se muestra un mensaje de «sin resultados».

## Notas Técnicas / Adjuntos
* Endpoints asociados: `GET /musicians` y `GET /bands`
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)