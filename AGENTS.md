# AGENTS.md — Let's Go Code Standards

## Project Context

`letsgo` is a Go CLI that scaffolds reproducible Dev Container projects in one shot, in the spirit of `create-vite`. It uses Cobra for commands and lightweight sequential prompts (no full-screen TUI). It is deterministic and fire-and-forget: it generates a `Dockerfile`, a `.devcontainer/devcontainer.json`, and wires [squad-ai](https://github.com/alebak/squad-ai) into `postCreateCommand`. After scaffolding, the tool does not manage the project — changes are made by hand or by an AI agent editing files directly.

The main developer is learning Go. Code clarity and idiomatic patterns take priority over clever abstractions.

## Design Invariants

- **Deterministic.** Same inputs always produce the same output. No randomness, no network-dependent generation, no AI in the runtime.
- **Flag-complete, prompts optional.** Every interactive prompt must have a flag equivalent so the tool runs non-interactively in CI or under an AI driver.
- **One shot.** No state files, no idempotency machinery, no re-run/manage commands. Generate and exit.

## Language: Go

### General Rules

- Write idiomatic Go. Follow Effective Go and the Go Code Review Comments guide.
- Prefer simplicity over abstraction. If a function does one thing clearly, it's good enough.
- No global mutable state. Pass dependencies explicitly.
- Every exported function, type, and constant must have a godoc comment starting with the name.
- Keep functions short. If a function exceeds 40 lines, it probably needs to be split.
- Use `errors.New()` or `fmt.Errorf()` for errors. Wrap errors with `%w` for context.
- Handle every error. Never use `_` to discard errors silently.
- No `panic()` in library code. Only acceptable in `main()` for truly unrecoverable situations.

### Naming

- Use MixedCaps (not snake_case). Acronyms are all caps: `URL`, `HTTP`, `ID`.
- Package names are short, lowercase, singular: `scaffold`, `template`, `cli`.
- Interface names describe behavior: `Renderer`, `Scaffolder`, `Prompter`.
- Avoid stuttering: `template.Template` is bad, `template.Renderer` is good.
- Boolean variables and functions read as questions: `isInteractive`, `hasStack`.

### Error Handling

- Always add context when wrapping: `fmt.Errorf("rendering devcontainer: %w", err)`.
- Return errors to the caller. Let `main()` or the CLI layer decide how to present them.
- Use custom error types only when the caller needs to distinguish error kinds.
- Log errors at the boundary (CLI layer), not deep in the code.

### Dependencies

- Minimize external dependencies. stdlib is preferred when it can do the job.
- Approved dependencies: cobra, testify, and a lightweight prompt library (TBD).
- **No bubbletea / TUI dependencies** — this tool has no full-screen UI.
- Adding a new dependency requires justification. Do not add a library for something Go stdlib handles.

### Testing

- Test files live next to the code: `scaffold.go` → `scaffold_test.go`.
- Use table-driven tests for functions with multiple input/output combinations.
- Test names follow `TestFunctionName_Scenario`: `TestRender_AlpineBase`.
- Prefer golden-file tests for generated output (Dockerfile, devcontainer.json).
- Use testify for assertions, but don't overuse mocks. Prefer real implementations with test data.

### Commits

- Follow Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- Commit messages in English.
- One logical change per commit. Do not mix refactoring with features.

### Security

- Never execute user input as shell commands without validation.
- Validate and sanitize all user-provided values (project name, paths) before rendering into files.
- No hardcoded secrets or API keys.

## What the reviewer should flag

- Exported symbols without godoc comments.
- Discarded errors (`_`).
- Functions longer than 40 lines.
- New dependencies without clear justification (especially any TUI dependency).
- A prompt without a flag equivalent (breaks non-interactive use).
- Non-deterministic generation (randomness, unpinned network fetches).
- State files or manage/re-run logic (out of scope — this tool is one-shot).
- Global mutable state.
- Logic in `main.go` beyond wiring.
- Package name stuttering.
- Unsanitized user input rendered into generated files.
