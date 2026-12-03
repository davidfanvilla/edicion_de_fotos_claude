# Vitrina 3D

Tus fotos convertidas en volumen de partículas dentro de una caja de vidrio, con profundidad real calculada en el navegador (Depth Anything V2), disolución, lluvia de partículas, desenfoque por distancia y luz que sigue el relieve.

**Abrir:** https://davidfanvilla.github.io/edicion_de_fotos_claude/

- Abre o arrastra una foto (JPG, PNG, WebP; HEIC en Safari). La primera vez descarga el modelo de profundidad (~100 MB) y queda guardado.
- También acepta tu propio mapa de profundidad (blanco = cerca) y gaussian splats `.ply` (por ejemplo, de SHARP de Apple).
- En iPhone/iPad: **Ajustes** abre los controles, **Inclinar** mueve el volumen con el giroscopio, **Ocultar** deja la imagen limpia.
- **Grabar** graba en horizontal 16:9 o vertical 9:16 (Ajustes → formato) a 1080p, 1440p o 4K (Ajustes → video), sin importar cómo sostengas el iPhone. Mientras grabas puedes seguir moviendo la cámara y los ajustes en vivo: el recuadro se acomoda en el espacio libre y los menús no salen en el video. Lo que ves en el recuadro es lo que se graba, sin menús. En iPhone/iPad, al terminar, **Guardar** lo manda a Fotos.
- En Mac: **H** oculta la interfaz, **espacio** pausa, **R** graba video.

Hecho con Three.js y Transformers.js.
