# intent-map

[![versión](https://img.shields.io/badge/version-0.0.0-orange.svg)](CHANGELOG.md)
[![licencia](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> Convierte la intención cruda del usuario en vocabulario técnico preciso, sin tocar su mensaje original.

[English: read README.md](README.md)

---

## Qué es

`intent-map` es una skill para agentes de IA (OpenCode, Claude Code, Codex y otros compatibles con el estándar de [Agent Skills](https://agentskills.io)). Se activa cuando el pedido está **ofuscado** —vago o ambiguo y necesita aclaración de términos— o cuando la invocas explícitamente con `@intent-map`. No se activa ante pedidos claros. Una vez activada, la skill:

1. Detecta el idioma en que escribiste y trabaja **en ese mismo idioma**.
2. Decide el dominio técnico por sí misma (no lo asume por el idioma ni por el proyecto).
3. Produce una nota corta con: dominio, tabla de vocabulario, intención reformulada y una línea de verificación.
4. Guarda el análisis en `/tmp/opencode/intent-map/<id>/analysis.md` y la nota en `/tmp/opencode/intent-map/<id>/vocabulary.md`.
5. Te invita a corregir la lectura; si corriges, regenera la nota desde la intención original **más** tu corrección.

Tu mensaje original **no se modifica**, y no se escribe nada en skills, agentes, `AGENTS.md`, configuración ni memoria persistente. El único destino es el directorio temporal y la respuesta de la sesión.

## Instalación

Comando principal (un solo skill en el repo):

```bash
npx skills add chris-cadev/intent-map
```

Fijar esta versión concreta:

```bash
npx skills add chris-cadev/intent-map@v0.0.0
```

Opciones útiles:

```bash
# Instalar solo para OpenCode, en el ámbito de usuario, sin preguntas
npx skills add chris-cadev/intent-map -a opencode -g -y

# Previsualizar qué instalaría
npx skills add chris-cadev/intent-map --list
```

También puedes copiar [`SKILL.md`](SKILL.md) a la carpeta de skills de tu agente.

## Uso

La skill se activa sola solo cuando el pedido está ofuscado (vago o ambiguo); ante pedidos claros no interviene. Siempre puedes invocarla explícitamente con `@intent-map` o pidiéndole al agente que la use.

Salida de ejemplo (de [`examples/01-vago.md`](examples/01-vago.md)):

> Nota para esta sesión: usaré estos términos en adelante.
>
> ## Dominio
> Rendimiento de software (*performance*).
>
> ## Vocabulario
> | Término | Significado | Por qué encaja |
> |---|---|---|
> | *latency* | Tiempo que tarda una operación. | «Mejor» suele significar menos latencia. |
>
> ## Intención reformulada
> «Optimiza la latencia de la operación que indique.»
>
> ¿Fue correcta la lectura? No hace falta responder para continuar.

## Ejemplos

- [`01-vago.md`](examples/01-vago.md) — pedido ambiguo («haz que esto funcione mejor»).
- [`02-ambiguo.md`](examples/02-ambiguo.md) — dominio dudoso («el error del locale»).
- [`03-correccion.md`](examples/03-correccion.md) — corrección del usuario («no era un resumen, quería STE»).

## Versionado

`v0.0.0` es una primera versión intencionalmente temprana: el contenido puede cambiar sin aviso hasta `0.1.0`. Si dependes de un comportamiento concreto, fija el tag (`@v0.0.0`). Ver [CHANGELOG.md](CHANGELOG.md).

## Aviso

El plugin de OpenCode con hooks (`intent-map-plugin.backup.ts`) existe por separado y **no** se incluye en este paquete. Aquí solo se publica la skill (`SKILL.md`).

## Licencia

MIT — ver [LICENSE](LICENSE).
