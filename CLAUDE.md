# Forge198x — org container

This folder is the local mirror of the **`forge198x` GitHub org**. It is a
*container*, not a git repo: each subfolder is its own independent repo with its
own history and remote (the same pattern as `Code198x/`, `Asm198x/`, and
`Cat198x/`). The umbrella `198x/` repo gitignores this folder; commit inside
the specific subfolder, never here.

Forge198x is a deferred sibling of the 198x family — the development
workbench / IDE that drives Asm198x (assemble) and Emu198x (run / debug). See the
umbrella context at [`../CLAUDE.md`](../CLAUDE.md) and the binding decision at
[`../decisions/forge198x-ide.md`](../decisions/forge198x-ide.md).

**Status: deferred.** Gated on Asm198x and Emu198x maturing. These repos hold the
work; the build waits — don't start the IDE here until the decision record's gate
is met.

## Repos in this org

| Folder | GitHub repo | Role |
|--------|-------------|------|
| [`forge198x/`](forge198x/) | `forge198x/forge198x` | **Flagship.** The workbench (placeholder for now). |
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
