# Example 1 — Vague intent / Intención vaga

## ES

**Raw intent:** «haz que esto funcione mejor»

### Análisis
- **Dominio probable:** rendimiento de software (incierto, requiere confirmación).
- **Interpretaciones candidatas:**
  1. Optimizar el rendimiento de una función o consulta concreta.
  2. Mejorar la legibilidad/mantenibilidad del código.
  3. Reducir el tiempo de respuesta de una petición.
- **Ambigüedades:** «esto» y «mejor» no están definidos; hay que confirmar el objetivo.

### Nota generada
> Nota para esta sesión: usaré estos términos en adelante. Archivos:
> `/tmp/opencode/intent-map/<id>/analysis.md` y `/tmp/opencode/intent-map/<id>/vocabulary.md`.

## Dominio
Rendimiento de software (*performance*), con reservas: el pedido es demasiado vago para fijar el dominio.

## Vocabulario

| Término | Significado | Por qué encaja con esta intención |
|---|---|---|
| *latency* | Tiempo que tarda una operación en completarse. | «Mejor» suele significar menos latencia. |
| *throughput* | Número de operaciones completadas por unidad de tiempo. | Alternativa a «mejor» si el problema es de capacidad. |

## Intención reformulada
«Optimiza la latencia o el *throughput* de la operación que indique, y dime cuál de las dos perseguimos.»

¿Fue correcta la lectura? No hace falta responder para continuar; si no lo fue, corrígeme en el siguiente mensaje.

---

## EN

**Raw intent:** "make this work better"

### Analysis
- **Likely domain:** software performance (uncertain, needs confirmation).
- **Candidate interpretations:**
  1. Optimize the performance of a specific function or query.
  2. Improve code readability/maintainability.
  3. Reduce the response time of a request.
- **Ambiguities:** "this" and "better" are undefined; the goal must be confirmed.

### Generated note
> Note for this session: I will use these terms from now on. Files:
> `/tmp/opencode/intent-map/<id>/analysis.md` and `/tmp/opencode/intent-map/<id>/vocabulary.md`.

## Domain
Software performance, with reservations: the request is too vague to pin down the domain.

## Vocabulary

| Term | Meaning | Why it fits this intent |
|---|---|---|
| *latency* | Time an operation takes to complete. | "Better" usually means lower latency. |
| *throughput* | Operations completed per unit of time. | Alternative to "better" if the problem is capacity. |

## Rephrased intent
"Optimize either the latency or the *throughput* of the operation I point to, and tell me which one we are targeting."

Was the reading correct? No answer is needed to proceed; if not, correct me in the next message.
