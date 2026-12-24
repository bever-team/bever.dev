# AGENTS.md

Guidance for coding agents working in this repository. Humans: see [CONTRIBUTING.md](CONTRIBUTING.md).

## What this is

The Bever website and user documentation, built with VitePress. The reference pages are the public contract of the language, semantic model, CLI, HTTP API, and SDK.

| Path | Contents |
| --- | --- |
| `docs/guide/` | Task-oriented guides |
| `docs/reference/language.md` | The complete language: source of truth for syntax |
| `docs/reference/semantic-model.md` | The model JSON contract |
| `docs/reference/http-api.md`, `cli.md`, `sdk.md` | Runtime, CLI, and SDK references |
| `docs/reference/diagnostics.md` | Every compiler diagnostic code |
| `docs/roadmap.md` | Links to the issues that are the roadmap |
| `docs/.vitepress/` | Site config, theme, `.bev` grammar (copied from bever-vscode) |
| `BRAND.md` | Name, logo, colors, and voice |

## Read first

- [CONTRIBUTING.md](CONTRIBUTING.md) for the writing style.
- [BRAND.md](BRAND.md) for voice: precise, calm, candid. Enterprise tone, no puns, no hype, no emoji.
- Contributor internals that stay out of user docs live in [bever/docs](https://github.com/bever-team/bever/tree/main/docs).

## Commands

```sh
npm install
npm run dev
npm run build     # must pass
```

## Rules

- `main` documents what the `main` branches of bever, bever-cli, and bever-js implement. Planned features, todos, and open questions are [issues](https://github.com/bever-team/bever/issues), never docs.
- The site is published from `live`, which moves to `main` at each release. Never push unreleased documentation to `live`. See [README.md](README.md).
- Docs change with code: a behavior change in bever, bever-cli, or bever-js comes with the matching page change here.
- Every model and command in the docs must work: run models through `bever check`.
- Keep `diagnostics.md` in sync with the compiler's codes and messages.
- Address the reader as "you"; short sentences; sentence-case headings.
- Do not redesign the logo or brand assets.
