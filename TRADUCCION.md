# Wayward — ES Patch (v2026-11-09)

Traducción completa al español de `index.html` (juego autocontenido en un único archivo).

## Qué incluye

- `index.html` — el juego completo con todo el texto en español (narración, diálogos, UI, mensajes de error, ayuda y registro de cambios). El original en inglés queda en `wayward-2026-11-09.html` y en la rama `main`.
- El bundle JavaScript interno fue parcheado in situ (21.442 cadenas sustituidas) y re-verificado sintácticamente con acorn tras el parcheo.

## Alcance de la traducción

- ~14.072 cadenas de juego extraídas por AST y traducidas: 11.283 en la fase de lotes + 2.796 recuperadas en una pasada final.
- Segunda pasada sobre el binario resultante: se localizaron y tradujeron 161 cadenas que el primer extractor no cubría (etiquetas de acción, reacciones de intimidad y escenas con `{w}`/`{target}`).
- Integridad verificada: placeholders (`{w}`, `{p}`, `{when}`, `{target}`, `%w`, `%p`…) intactos; marcadores de interpolación (⟦n⟧) presentes exactamente una vez por cadena.
- Quedan en inglés de forma intencionada: etiquetas de generación de imágenes (prompts SDXL), clases CSS/Tailwind y slugs internos de código.

## Pase de verificación final (jsdom)

- Arnés jsdom con partida completa: verificación de edad → aviso de contenido → título → nueva partida → selección de personaje (Elena) → personalidad → gameplay (Día 1, Preparación). 0 errores en consola.
- Compatibilidad de guardados verificada: una partida generada en el build inglés se carga en el build español sin errores y con el estado rehidratado (día, hora, oro, deuda, stock).
- Pasada de restos sobre la UI real en ejecución: corregidos mapas de etiquetas semi-traducidos (fases del día, días de la semana, clima, estaciones, habitaciones, atributos, reputación, hechizos del grimorio, pestañas de la galería), los mensajes del validador de paquetes de imágenes, la relación "Step-sister" → "Hermanastra", el encabezado de personalidad ("¿Cómo es Elena?"), el changelog ("Mostrar N versiones anteriores"), botones de pago/mejoras y varias plantillas dinámicas a medio traducir ("X está en…", "X está…", "Pay/Pagar", "Go on/Adelante").
- Auditoría final acotada (2 iteraciones) con diccionario inverso + clasificación AST de contexto de visualización: los únicos textos en inglés que quedan son prompts SDXL, clases CSS y slugs internos, todos intencionados.
- Integridad sintáctica re-verificada con acorn tras cada ronda de parcheo.

## Registro (castellano peninsular, tuteo)

- Registro crudo y coloquial del original conservado donde el texto lo pide.
- Los coloquialismos sin equivalente natural peninsular se adaptaron a fórmulas latinas de comprensión internacional.
