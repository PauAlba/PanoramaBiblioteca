# Panorama VR 360° de la Biblioteca

**Demo en línea:** [https://paualba.github.io/PanoramaBiblioteca/](https://paualba.github.io/PanoramaBiblioteca/) (no requiere instalación)

Recorrido virtual 360° de la biblioteca de la Universidad La Salle Bajío, con visor web y modo de realidad virtual. Incluye dos versiones del mismo panorama.

## Contenido

- `index.html`: visor 360° con A-Frame 1.5.0 y modo VR.
- `krpano/`: versión del tour con krpano (`tour.html`, `tour.xml`, `tour.js`).
- `panorama_Biblioteca.jpg` y `panorama_web.jpg`: panorama original y versión optimizada para web.

## Ejecutar en local

```bash
npx serve .
```

Abre `index.html` para el visor A-Frame o `krpano/tour.html` para el tour krpano.
