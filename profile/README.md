# Forge198x

The development workbench for the 198x family — an environment for writing, assembling, running, and debugging vintage code in one loop, over the family's own toolchain and emulator.

Forge198x is the integrator: it drives [Asm198x](https://github.com/asm198x) to assemble and [Emu198x](https://github.com/emu198x) to run and debug, so the edit → assemble → run → debug cycle lives in one place instead of scattered across per-machine tools.

## Status — deferred

Not built yet, and deliberately so. Forge198x is gated on its dependencies maturing first: Asm198x's toolchain and Emu198x's debug surface. Building the integrator before the things it integrates are stable would be building on sand. The repos exist to hold the work; the work waits.

The intended shape is a thin front-end over interfaces those projects already expose, with one rule: anything a human can do in Forge198x, an agent can do through the same tool surface.

## Repositories

- **[forge198x](https://github.com/forge198x/forge198x)** — the workbench itself (placeholder for now).
- **[docs](https://github.com/forge198x/docs)** — design notes, and user documentation in time.

## Part of the 198x family

A sibling project to retro-computing curriculum, emulator, assembler, and cataloguing work that share a hardware-reference layer.
