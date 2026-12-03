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

## Registro (castellano peninsular, tuteo)

- Registro crudo y coloquial del original conservado donde el texto lo pide.
- Los coloquialismos sin equivalente natural peninsular se adaptaron a fórmulas latinas de comprensión internacional.
