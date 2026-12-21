---
name: intent-map
version: 0.0.0
description: Convierte la intención cruda del usuario en vocabulario técnico preciso para la sesión actual. Úsalo cuando el pedido esté ofuscado —vago o ambiguo— y necesite aclaración de términos, o cuando se invoque explícitamente con @intent-map. No lo uses para pedidos claros. Translates raw user intent into precise technical vocabulary. Use it when the request is obscured —vague or ambiguous— and needs term clarification, or when explicitly invoked with @intent-map. Do not use it for clear requests.
---

# Intent Map

Traduce la intención cruda del usuario a vocabulario técnico preciso, sin modificar su mensaje original y sin dejar rastro en la memoria del modelo.

Translates the user's raw intent into precise technical vocabulary, without modifying their original message and without leaving a trace in the model's memory.

## Reglas / Rules

- Detecta el idioma natural del mensaje del usuario y escribe **todo** en ese idioma: encabezados, tabla, prosa y línea de verificación. Conserva los términos técnicos canónicos en su forma estándar (`i18n`, `locale`, `UTF-8`) y explícalos en ese idioma.
  Detect the natural language of the user's message and write **everything** in that language: headings, table, prose, and the verification line. Keep canonical technical terms in their standard form (`i18n`, `locale`, `UTF-8`) and explain them in that language.
- No inventes jerga. Usa términos estándar del dominio. Si la intención no necesita jerga, dilo claramente y lista como máximo dos términos.
  Do not invent jargon. Use standard domain terms. If the intent needs no jargon, say so plainly and list at most two terms.
- El mensaje original del usuario queda intacto: no lo reescribas ni lo reemplaces.
  The user's original message stays intact: do not rewrite or replace it.
- No escribas nada en skills, agentes, `AGENTS.md`, configuración ni memoria persistente. El único destino es el directorio temporal de abajo y la respuesta de esta sesión.
  Do not write anything to skills, agents, `AGENTS.md`, config, or persistent memory. The only destination is the temp directory below and this session's reply.

## Pasos / Steps

1. Toma como intención cruda el mensaje más reciente del usuario, o el que él indique.
   Take the user's most recent message as the raw intent, or the one they indicate.
2. Decide tú el dominio técnico; no lo asumas por el idioma ni por el proyecto. Produce un análisis breve con: dominio probable, hasta 3 interpretaciones candidatas y ambigüedades a confirmar.
   Decide the technical domain yourself; do not assume it from the language or the project. Produce a brief analysis with: likely domain, up to 3 candidate interpretations, and ambiguities to confirm.
3. Mapea la intención a un documento markdown con estas partes:
   Map the intent to a markdown document with these parts:
   - Una línea inicial que diga que la nota es solo para esta sesión, que usarás estos términos en adelante, y las rutas de los dos archivos.
     An opening line stating the note is for this session only, that you will use these terms from now on, and the paths of the two files.
   - `## Dominio` / `## Domain` — dominio elegido y por qué encaja.
   - `## Vocabulario` / `## Vocabulary` — tabla `Término | Significado | Por qué encaja con esta intención` / `Term | Meaning | Why it fits this intent`.
   - `## Intención reformulada` / `## Rephrased intent` — el pedido original reescrito con los términos precisos.
   - Una línea final de verificación: no hace falta responder para continuar; pregunta si la lectura fue correcta e invita a corregir en el siguiente mensaje.
     A final verification line: no answer is needed to proceed; ask whether the reading was correct and invite a correction in the next message.
4. Guarda el análisis en `/tmp/opencode/intent-map/<id>/analysis.md` y el documento en `/tmp/opencode/intent-map/<id>/vocabulary.md`. Usa como `<id>` el ID de la sesión si lo conoces; si no, un slug corto del intent. Crea el directorio con permisos `700` y los archivos con `600`.
   Save the analysis to `/tmp/opencode/intent-map/<id>/analysis.md` and the document to `/tmp/opencode/intent-map/<id>/vocabulary.md`. Use `<id>` as the session ID if known; otherwise a short slug of the intent. Create the directory with `700` permissions and the files with `600`.
5. Responde con el documento completo (o resumen breve más la tabla) y úsalo como referencia de vocabulario durante el resto de la sesión.
   Reply with the full document (or a brief summary plus the table) and use it as a vocabulary reference for the rest of the session.

## Si el usuario corrige / If the user corrects

Regenera la nota desde la **intención original más la corrección**, sobrescribe `vocabulary.md` y responde con la versión revisada. La corrección prevalece sobre el análisis anterior.

Regenerate the note from the **original intent plus the correction**, overwrite `vocabulary.md`, and reply with the revised version. The correction overrides the earlier analysis.
