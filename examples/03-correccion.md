# Example 3 — Correction / Corrección

## ES

**Raw intent:** «haz un resumen del vídeo»

**First note (domain: content summarization):** se generó una nota con términos como *transcript* y *summary*.

**User correction:** «o sea, no era un resumen: quería la ficha técnica en STE»

### Nota regenerada
> Nota regenerada tras tu corrección; usa estos términos revisados para el resto de la sesión. Archivos:
> `/tmp/opencode/intent-map/<id>/analysis.md` y `/tmp/opencode/intent-map/<id>/vocabulary.md`.

## Dominio
Documentación técnica simplificada (ASD-STE100 / español técnico simplificado), no resumen de contenido.

## Vocabulario

| Término | Significado | Por qué encaja con esta intención |
|---|---|---|
| STE | Simplified Technical English, estándar de lenguaje controlado. | La corrección lo nombra explícitamente. |
| *controlled language* | Lenguaje con vocabulario y gramática restringidos. | Base del STE. |
| *technical note* | Documento corto con información técnica esencial. | Formato que sustituye al resumen. |

## Intención reformulada
«Convierte el vídeo en una ficha técnica en STE, no en un resumen.»

¿Fue correcta la lectura? No hace falta responder para continuar; si no lo fue, corrígeme en el siguiente mensaje.

---

## EN

**Raw intent:** "summarize the video"

**First note (domain: content summarization):** a note with terms like *transcript* and *summary* was generated.

**User correction:** "I mean, it wasn't a summary: I wanted the technical note in STE"

### Regenerated note
> Note regenerated after your correction; use these revised terms for the rest of the session. Files:
> `/tmp/opencode/intent-map/<id>/analysis.md` y `/tmp/opencode/intent-map/<id>/vocabulary.md`.

## Domain
Simplified technical documentation (ASD-STE100 / simplified technical language), not content summarization.

## Vocabulary

| Term | Meaning | Why it fits this intent |
|---|---|---|
| STE | Simplified Technical English, a controlled-language standard. | The correction names it explicitly. |
| *controlled language* | Language with restricted vocabulary and grammar. | Basis of STE. |
| *technical note* | Short document with essential technical information. | Format that replaces the summary. |

## Rephrased intent
"Convert the video into a technical note in STE, not a summary."

Was the reading correct? No answer is needed to proceed; if not, correct me in the next message.
