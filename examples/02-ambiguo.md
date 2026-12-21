# Example 2 — Ambiguous domain / Dominio ambiguo

## ES

**Raw intent:** «necesito arreglar el error del locale»

### Análisis
- **Dominio probable:** internacionalización (*i18n*) o configuración regional del sistema.
- **Interpretaciones candidatas:**
  1. Un error de formato de fecha/número según el *locale*.
  2. Un problema de codificación de caracteres (`UTF-8`) al mostrar texto.
  3. Una ayuda incorrecta del temperatura (unidad de medida) en la interfaz.
- **Ambigüedades:** «el error» no dice si es de renderizado, de datos o de configuración.

### Nota generada
> Nota para esta sesión: usaré estos términos en adelante. Archivos:
> `/tmp/opencode/intent-map/<id>/analysis.md` y `/tmp/opencode/intent-map/<id>/vocabulary.md`.

## Dominio
Internacionalización (*i18n*): el término «locale» apunta a traducción y formato regional.

## Vocabulario

| Término | Significado | Por qué encaja con esta intención |
|---|---|---|
| *locale* | Configuración regional que define idioma y formatos. | Aparece literalmente en el pedido. |
| *i18n* | Internacionalización: diseñar software para varias regiones. | Dominio al que pertenece «locale». |
| *locale fallback* | Regla para usar otro *locale* cuando falta uno. | Causa común de errores de formato. |

## Intención reformulada
«Depura el error de formato asociado al *locale*, revisando el *locale fallback* y la codificación `UTF-8`.»

¿Fue correcta la lectura? No hace falta responder para continuar; si no lo fue, corrígeme en el siguiente mensaje.

---

## EN

**Raw intent:** "I need to fix the locale error"

### Analysis
- **Likely domain:** internationalization (*i18n*) or system regional configuration.
- **Candidate interpretations:**
  1. A date/number formatting error for the current *locale*.
  2. A character-encoding problem (`UTF-8`) when displaying text.
  3. A wrong temperature unit in the interface.
- **Ambiguities:** "the error" does not say whether it is rendering, data, or configuration.

### Generated note
> Note for this session: I will use these terms from now on. Files:
> `/tmp/opencode/intent-map/<id>/analysis.md` and `/tmp/opencode/intent-map/<id>/vocabulary.md`.

## Domain
Internationalization (*i18n*): the term "locale" points to translation and regional formatting.

## Vocabulary

| Term | Meaning | Why it fits this intent |
|---|---|---|
| *locale* | Regional configuration defining language and formats. | Appears literally in the request. |
| *i18n* | Internationalization: designing software for multiple regions. | Domain that "locale" belongs to. |
| *locale fallback* | Rule to use another *locale* when one is missing. | Common cause of formatting errors. |

## Rephrased intent
"Debug the formatting error tied to the *locale*, checking the *locale fallback* and `UTF-8` encoding."

Was the reading correct? No answer is needed to proceed; if not, correct me in the next message.
