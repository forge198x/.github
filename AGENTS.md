# Forge198x — org container

> Read [`PRINCIPLES.md`](.github/PRINCIPLES.md) first. [`MANIFESTO.md`](.github/MANIFESTO.md) is why the project exists.

This folder is the org container for the **`forge198x` GitHub organisation**. It is not a Git repo; each child folder is an independent repo with its own remote. Commit inside the repo that owns the file.

Forge198x is a deferred sibling of the 198x family — the development
workbench / IDE that drives Asm198x (assemble) and Emu198x (run / debug). See the
umbrella context at [`../AGENTS.md`](../AGENTS.md) and the binding decision at
[`../decisions/forge198x-ide.md`](../decisions/forge198x-ide.md).

**Status: deferred.** Gated on Asm198x and Emu198x maturing. Treat these repos as
design/documentation holders until the decision record's gate is met.

## Repos in this org

| Folder | GitHub repo | Role |
|--------|-------------|------|
| [`forge198x/`](forge198x/) | `forge198x/forge198x` | **Flagship.** Deferred workbench repo. |
| [`.github/`](.github/) | `forge198x/.github` | Org profile (`profile/README.md`) and shared community-health files. |
| [`docs/`](docs/) | `forge198x/docs` | Design notes; user docs in time. |

## Working here

- **Commit in the right subfolder.** Each repo is independent; `git status` from
  the container shows nothing (it isn't a repo).
- **Thin front-end, not a backend** — Forge198x consumes Emu198x's MCP /
  scriptable surface and Asm198x's CLI; it does not reimplement them.
  Agent-native parity: no human-only paths.
- **Cross-project decisions** live in the umbrella [`../decisions/`](../decisions/);
  Forge198x-only decisions live in `forge198x/decisions/` once it starts.
