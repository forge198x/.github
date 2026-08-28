# Forge198x

The development workbench for the 198x family — an environment for writing, assembling, building, running, and debugging vintage code in one loop, over the family's own toolchain, build tools, and emulator.

Forge198x is the integrator: it drives [Asm198x](https://github.com/asm198x) to assemble, [Build198x](https://github.com/build198x) to convert/package assets where needed, and [Emu198x](https://github.com/emu198x) to run and debug, so the edit → assemble/build → run → debug cycle lives in one place instead of scattered across per-machine tools.

## Status — deferred

Forge198x is deferred. It is gated on Asm198x, Build198x, and Emu198x surfaces maturing, so the repos currently hold design notes and future implementation space.

The intended shape is a thin front-end over interfaces those projects already expose, with one rule: anything a human can do in Forge198x, an agent can do through the same tool surface.

## Repositories

- **[forge198x](https://github.com/forge198x/forge198x)** — deferred workbench repo.
- **[docs](https://github.com/forge198x/docs)** — design notes, and user documentation in time.

## Part of the 198x family

Forge198x is the future workbench sibling in the 198x family, sharing the same hardware-reference and tooling layers as the curriculum, emulator, assembler, build-tools, and catalogue projects.

## Foundations

Every project in the 198x family shares three documents: [why it exists](https://github.com/forge198x/.github/blob/main/MANIFESTO.md), [the principles it decides by](https://github.com/forge198x/.github/blob/main/PRINCIPLES.md), and [how it works on a subject](https://github.com/forge198x/.github/blob/main/PRACTICE.md).
