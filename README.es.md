# Let's Go

**Genera proyectos de Dev Container reproducibles, de una sola vez.**

[![Go 1.24+](https://img.shields.io/badge/Go-1.24+-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-early%20development-orange.svg)](#estado)

> Read this document in [English](README.md).

---

## Qué hace

`letsgo` es un CLI determinista que genera un proyecto de Dev Container reproducible **de una sola vez** — como `create-vite` genera una app de frontend. Respondes unas preguntas (o pasas flags) y produce:

- Un `Dockerfile` (Debian slim por defecto, Alpine soportado) con los runtimes que tu stack necesita.
- Un `.devcontainer/devcontainer.json` cableado con los volúmenes correctos.
- Un `postCreateCommand` que delega la instalación de agentes de IA a [squad-ai](https://github.com/alebak/squad-ai).

Y después se aparta. Una vez generado el proyecto, cualquier cambio es tuyo — a mano o con un agente de IA editando los archivos directamente. `letsgo` es fire-and-forget, no un gestor.

## Filosofía

- **De una sola vez, como Vite.** Generas una vez, el resultado es tuyo. Los archivos generados quedan commiteados y self-contained, así cualquier compañero levanta el proyecto intacto — la reproducibilidad vive en el repo, no en re-ejecutar la herramienta.
- **Determinista.** Mismas entradas, misma salida. Sin IA en el runtime; es un binario que corre en `postCreateCommand` o CI con cero tokens.
- **Flag-complete, prompts opcionales.** Cada prompt tiene su flag equivalente: los humanos tienen flujo interactivo y las máquinas (CI, agentes de IA) lo manejan sin interacción.
- **Componible.** `letsgo` dueña el entorno; `squad-ai` dueña los agentes. Dos herramientas pequeñas, una costura limpia.

## Uso previsto

```bash
# Interactivo: pregunta nombre, imagen base y stack
letsgo

# No-interactivo: manejado por flags (CI / agentes de IA)
letsgo mi-app --base debian-slim --stack node
```

## Estado

🚧 **Desarrollo temprano.** Este repositorio está en fase de diseño — la especificación se está escribiendo mediante Spec-Driven Development (ver `openspec/`). El CLI aún no funciona. La API descrita arriba es el diseño previsto y puede cambiar.

## Relacionado

- [squad-ai](https://github.com/alebak/squad-ai) — la herramienta compañera que instala y gestiona agentes de IA dentro del dev container.

## Contribuir

- **Conventional Commits**: `feat(scope):`, `fix(scope):`, `docs:`, etc.
- **Nombres de rama**: `feat/`, `fix/`, `docs/`, `chore/`
- **Estándares de código**: Go idiomático, stdlib primero, godoc en exports. Ver [AGENTS.md](AGENTS.md).

## Licencia

MIT © [Alebak](https://github.com/alebak)
