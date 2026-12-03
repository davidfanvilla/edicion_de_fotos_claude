# Vitrina 3D

Tus fotos convertidas en volumen de partículas dentro de una caja de vidrio, con profundidad real calculada en el navegador (Depth Anything V2), disolución, lluvia de partículas, desenfoque por distancia y luz que sigue el relieve.

**Abrir:** https://davidfanvilla.github.io/edicion_de_fotos_claude/

- Abre o arrastra una foto (JPG, PNG, WebP; HEIC en Safari). La primera vez descarga el modelo de profundidad (~100 MB) y queda guardado.
- También acepta tu propio mapa de profundidad (blanco = cerca) y gaussian splats `.ply` (por ejemplo, de SHARP de Apple).
- En iPhone/iPad: **Ajustes** abre los controles, **Inclinar** mueve el volumen con el giroscopio, **Ocultar** deja la imagen limpia.
- En Mac: **H** oculta la interfaz, **espacio** pausa, **R** graba video.

Hecho con Three.js y Transformers.js.
