# Historia de Usuario: HU04 · Consultar el detalle de un artista

* **ID:** HU04
* **Prioridad:** Media
* **Estimación:** 8 puntos

## Descripción
**Como** usuario visitante,  
**quiero** ver el detalle de un artista,  
**para** ampliar la información sobre él.

## Criterios de Aceptación
- [ ] La variante banda muestra imagen cuadrada, nombre, fecha de creación, descripción, integrantes, discografía y premios.
- [ ] La variante músico muestra imagen redonda, nombre, fecha de nacimiento, descripción, discografía y premios.
- [ ] Si la banda no tiene integrantes o el músico no pertenece a una banda, se muestra un mensaje vacío en esa sección.
- [ ] Cada premio muestra nombre, organización y fecha de premiación (dd/mm/aaaa).
- [ ] Cada álbum de la discografía muestra portada, nombre, año y sello, y al tocarlo abre su detalle (HU02).
- [ ] Si el artista no existe (respuesta 404), se muestra la pantalla de «no encontrado».
- [ ] Mientras carga se muestra un estado de carga; si el servicio falla, se muestra un mensaje de error con «Reintentar».

## Notas Técnicas / Adjuntos
* Endpoints asociados: `GET /bands/{id}`, `GET /musicians/{id}` y `GET /performerprizes`
* El artista trae sus premios solo con id y fecha; el nombre y la organización se obtienen de `GET /performerprizes`.
* Diseño de la HU04 en [Figma](https://www.figma.com/design/4CKmBMf3pZgEf5rkBU9XRv/Wireframe-App-Vinilos?node-id=17-6&t=eL3Ndg8hSUcBuqfP-0)
* [Ver diseño en el wireframe comprometido](https://send-sauna-69077229.figma.site/)
