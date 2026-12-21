# intent-map

[![version](https://img.shields.io/badge/version-0.0.0-orange.svg)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> Translates raw user intent into precise technical vocabulary, without touching the original message.

[Español: lee LEEME.md](LEEME.md)

---

## What it is

`intent-map` is a skill for AI agents (OpenCode, Claude Code, Codex, and others compatible with the [Agent Skills](https://agentskills.io) standard). It engages when the request is **obscured** — vague or ambiguous and in need of term clarification — or when you invoke it explicitly with `@intent-map`. It does not engage for clear requests. Once engaged, the skill:

1. Detects the language you wrote in and works **in that same language**.
2. Decides the technical domain itself (it does not assume it from the language or the project).
3. Produces a short note with: domain, vocabulary table, rephrased intent, and a verification line.
4. Saves the analysis to `/tmp/opencode/intent-map/<id>/analysis.md` and the note to `/tmp/opencode/intent-map/<id>/vocabulary.md`.
5. Invites you to correct the reading; if you do, it regenerates the note from the original intent **plus** your correction.

Your original message **is not modified**, and nothing is written to skills, agents, `AGENTS.md`, config, or persistent memory. The only destination is the temp directory and the session reply.

## Installation

Main command (single skill in the repo):

```bash
npx skills add chris-cadev/intent-map
```

Pin this exact version:

```bash
npx skills add chris-cadev/intent-map@v0.0.0
```

Useful options:

```bash
# Install for OpenCode only, at user scope, without prompts
npx skills add chris-cadev/intent-map -a opencode -g -y

# Preview what would be installed
npx skills add chris-cadev/intent-map --list
```

You can also copy [`SKILL.md`](SKILL.md) into your agent's skills folder.

## Usage

The skill engages automatically only when the request is obscured (vague or ambiguous); for clear requests it stays out of the way. You can always invoke it explicitly with `@intent-map` or by asking to use it.

Example output (from [`examples/01-vago.md`](examples/01-vago.md)):

> Note for this session: I will use these terms from now on.
>
> ## Domain
> Software performance.
>
> ## Vocabulary
> | Term | Meaning | Why it fits |
> |---|---|---|
> | *latency* | Time an operation takes to complete. | "Better" usually means lower latency. |
>
> ## Rephrased intent
> "Optimize the latency of the operation I point to."
>
> Was the reading correct? No answer is needed to proceed.

## Examples

- [`01-vago.md`](examples/01-vago.md) — vague request ("make this work better").
- [`02-ambiguo.md`](examples/02-ambiguo.md) — doubtful domain ("the locale error").
- [`03-correccion.md`](examples/03-correccion.md) — user correction ("it wasn't a summary, I wanted STE").

## Versioning

`v0.0.0` is an intentionally early first version: content may change without notice until `0.1.0`. If you depend on specific behavior, pin the tag (`@v0.0.0`). See [CHANGELOG.md](CHANGELOG.md).

## Note

The OpenCode plugin with hooks (`intent-map-plugin.backup.ts`) exists separately and is **not** included in this package. Only the skill (`SKILL.md`) is published here.

## License

MIT — see [LICENSE](LICENSE).
