# Reto Deusto

Minijuegos de cámara, realización y montaje de [@cursodeusto](https://instagram.com/cursodeusto): Toma del día, ¿Qué plano es? y Triángulo de exposición.

- Web instalable (PWA), sin servidor ni registro: el progreso se guarda en el móvil de cada jugador.
- Las palabras y el test de nivel se leen de una hoja de Google Sheets (`CONFIG.hojaID` en `index.html`). Si no se puede leer, se usan los contenidos incluidos en el código.
- Escena 3D con [Three.js](https://threejs.org) r149 (`three.min.js`, licencia MIT).
- Al cambiar código, sube `VERSION` en `sw.js` para que los móviles descarguen la versión nueva.
