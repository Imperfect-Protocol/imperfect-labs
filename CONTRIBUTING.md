# Imperfect Labs Engineering

> This file is to be read by AI coding agents and humans before contributing to this repository.

## Ethos

We are research engineers and systems architects. We try new things deliberately while keeping working systems stable. Code must be organised, clean, simple, and pleasant to read — a work of art.

## Architecture & Design

- Apply SOLID principles to every module, class, and boundary.
- Use Gang of Four patterns where they earn their place; name the pattern and avoid pattern theatre.
- One class per file, named for the concept it owns.
- Organise source directories by functional area and architectural layer:
  - Technical libraries (graphics, renderers): layers and verticals of abstraction.
  - Game and application code: functional, semantic domain partitions.
- Keep pure deterministic domain logic separate from effectful runtime, UI, and I/O.
- Preserve public module APIs and compatibility facades when refactoring.
- Keep changes scoped to the affected project. Do not make unrelated changes in sibling projects or submodules.

## Repository Map

- `skynerd_genesis` — Browser-native TypeScript + WebGPU Skynerd Genesis flight school and tensor cockpit.
- `imperfect-graphics` — Shared WebGPU/CPU graphics library (git submodule).
- `skynerd` — Earlier Skynerd reference implementation.
- `p2p_nerual_spatial` — Peer-to-peer neural spatial experiments.

## Code Craft

- Prefer the smallest design that solves the problem well.
- Remove duplication, hidden coupling, and unnecessary cleverness.
- Target functions of roughly 11 lines. Longer functions need a clear reason; 100–500-line functions require explicit justification.
- Apply the aesthetic filter: consistent naming, clean formatting, readable flow, no noise.
- Never leave placeholder or dead code behind.

## Requirements & Ambiguity

- Clarify vague requirements before acting, especially when multiple files or directories could match.
- Surface assumptions, options, and trade-offs early.
- Do not guess when an ambiguity could cause the wrong change.

## Documentation

- `<folder>/README.md` reflects only things inside `<folder>` — never parent, sibling, or outside folders.
- Keep READMEs easy to digest: short briefs, short code snippets under one-line titles, one concept per snippet, no long explanations.
- Detailed documentation lives in `<folder>/docs`.
- Worklog lives in `<folder>/docs/tasks/WORK.md`.
- Task detail documents live in `<folder>/docs/tasks/<task-name>.md`.
- End every `README.md` with a horizontal rule and a copyright/license line including contributors, Sadhbh Code, and Imperfect Protocol:

  ```md
  ---

  © 2026 Sadhbh Code, Imperfect Protocol, and contributors.
  ```

## Task Bookkeeping

Before starting a task:

1. Choose a short kebab-case task name.
2. Append a chapter to the affected project's `docs/tasks/WORK.md`:
   - `Who`, `Started`, `Status: In progress`, `Details` link.
3. Write `docs/tasks/<task-name>.md` with goal, current behaviour, expected result, constraints, and affected areas.

While working, keep `Status` honest (`In progress`, `Blocked`, `Done`).

When complete, set `Status: Done`, add `Completed`, and add a one-line summary. Never rewrite finished chapters.

## Submodules

`imperfect-graphics` is a git submodule. When changing it:

1. Commit the change inside `imperfect-graphics`.
2. Commit the updated submodule pointer in the parent repository.
3. Keep the parent and submodule working trees clean.

## Verification

Keep the affected project's verification green before finishing. For `skynerd_genesis`:

```bash
npm run build:node
npm run build:web
npm test
```

- Report verification results and any pre-existing failures honestly.

---

© 2026 Sadhbh Code, Imperfect Protocol, and contributors.
