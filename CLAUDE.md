# CLAUDE.md — Let's Go

`letsgo` is a Go CLI that scaffolds reproducible Dev Container projects in one shot (like `create-vite`). It is fire-and-forget: it generates files and gets out of the way. Companion to [squad-ai](https://github.com/alebak/squad-ai), which installs the AI agents.

## Project Rules

**Read the full code standards in `AGENTS.md`**. Key rules:

- Go idiomatic, stdlib first, minimize deps
- **No TUI** — Cobra for commands + lightweight sequential prompts. Every prompt has a flag equivalent (flag-complete core, prompts optional).
- Deterministic: same inputs → same output. No AI in the runtime.
- Conventional Commits: `feat(scope):`, `fix(scope):`, `docs:`, `refactor:`, etc.
- Branch naming: `feat/`, `fix/`, `docs/`, `chore/`, etc.
- Exported symbols need godoc comments
- Handle every error, no panic in library code
- Table-driven tests with testify

## SDD Workflow

This project uses Spec-Driven Development via OpenSpec.

- Spec files live in `openspec/specs/`
- Active changes in `openspec/changes/`
- Archived changes in `openspec/changes/archive/`

SDD phases: explore → propose → spec → design → tasks → apply → verify → archive

## Project Structure (intended — evolves via SDD)

```
cmd/letsgo/         Entry point only
internal/cli/       Cobra commands + prompts
internal/scaffold/  Project generation orchestration
internal/template/  Dockerfile / devcontainer.json templates and rendering
```

## Testing

```bash
go test ./...
```

## Build

```bash
go build -o letsgo ./cmd/letsgo
```
