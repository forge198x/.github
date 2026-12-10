# Studio198x — org container

> Read [`PRINCIPLES.md`](.github/PRINCIPLES.md) first. [`MANIFESTO.md`](.github/MANIFESTO.md) is why the project exists.

This folder is the org container for the **`studio198x` GitHub organisation**. It is not a Git repo; each child folder is an independent repo with its own remote. Commit inside the repo that owns the file.

Studio198x is a deferred sibling of the 198x family — the creation
sibling: the workbench that drives Asm198x (assemble), Emu198x (run / debug),
Build198x and Play198x (media), per the decision that merged the earlier
Forge198x and Studio198x-authoring records. See the
198x family's shared project context (private; not part of this repository) and the binding decision, the
198x family's decision *Studio198x absorbs Forge198x* (private; not part of this repository).

**Status: deferred.** Gated on Asm198x and Emu198x maturing. Treat these repos as
design/documentation holders until the decision record's gate is met.

## Repos in this org

| Folder | GitHub repo | Role |
|--------|-------------|------|
| [`studio198x/`](studio198x/) | `studio198x/studio198x` | **Flagship.** Deferred workbench repo. |
| [`.github/`](.github/) | `studio198x/.github` | Org profile (`profile/README.md`) and shared community-health files. |
| [`docs/`](docs/) | `studio198x/docs` | Design notes; user docs in time. |

## Working here

- **Commit in the right subfolder.** Each repo is independent; `git status` from
  the container shows nothing (it isn't a repo).
- **Thin front-end, not a backend** — Studio198x consumes Emu198x's MCP /
  scriptable surface and Asm198x's CLI; it does not reimplement them.
  Agent-native parity: no human-only paths.
- **Cross-project decisions** live in the 198x family's decisions (private; not part of this repository);
  Studio198x-only decisions live in this org's own `decisions/` folder once it starts.
