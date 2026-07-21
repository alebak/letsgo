# Let's Go

**Scaffold reproducible dev container projects in one shot.**

[![Go 1.24+](https://img.shields.io/badge/Go-1.24+-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-early%20development-orange.svg)](#status)

> Lea este documento en [español](README.es.md).

---

## What It Does

`letsgo` is a deterministic CLI that scaffolds a reproducible Dev Container project **in one shot** — the way `create-vite` scaffolds a frontend app. You answer a few prompts (or pass flags), and it generates:

- A `Dockerfile` (Debian slim by default, Alpine supported) with the runtimes your stack needs.
- A `.devcontainer/devcontainer.json` wired with the right volume mounts.
- A `postCreateCommand` that delegates AI agent installation to [squad-ai](https://github.com/alebak/squad-ai).

Then it gets out of your way. After scaffolding, any change is yours to make — by hand or with an AI agent editing the files directly. `letsgo` is fire-and-forget, not a manager.

## Philosophy

- **One shot, like Vite.** Scaffold once, own the result. The generated files are committed and self-contained, so any teammate spins the project up intact — reproducibility lives in the repo, not in re-running the tool.
- **Deterministic.** Same inputs, same output. No AI in the runtime; the tool is a plain binary that runs in `postCreateCommand` or CI with zero tokens.
- **Flag-complete, prompts optional.** Every prompt has a flag equivalent, so humans get an interactive flow and machines (CI, AI agents) drive it non-interactively.
- **Composable.** `letsgo` owns the environment; `squad-ai` owns the agents. Two small tools, one clean seam.

## Planned Usage

```bash
# Interactive: prompts for name, base image, and stack
letsgo

# Non-interactive: fully flag-driven (CI / AI agents)
letsgo my-app --base debian-slim --stack node
```

## Status

🚧 **Early development.** This repository is in the design phase — the specification is being written via Spec-Driven Development (see `openspec/`). The CLI is not yet functional. The API described above is the intended design and may change.

## Related

- [squad-ai](https://github.com/alebak/squad-ai) — the companion tool that installs and manages AI coding agents inside the dev container.

## Contributing

- **Conventional Commits**: `feat(scope):`, `fix(scope):`, `docs:`, etc.
- **Branch naming**: `feat/`, `fix/`, `docs/`, `chore/`
- **Code standards**: idiomatic Go, stdlib first, godoc on exports. See [AGENTS.md](AGENTS.md).

## License

MIT © [Alebak](https://github.com/alebak)
