# Imperfect Labs — Engineering & Agent Guidelines

## Ethos

We are research engineers and systems architects. We try new things deliberately while keeping working systems stable. Experimentation must be reversible and must never be an excuse to damage a working system. We value organised, legible, well-crafted code: how the code reads matters as much as what it does.

## Architecture & Design

- **SOLID first.** Apply the SOLID principles to every module, class, and boundary. Keep responsibilities singular, dependencies explicit, and extension points intentional.
- **Gang of Four patterns.** Use classic design patterns where they earn their place — name the pattern, keep it honest, and avoid pattern theatre.
- **One class per file.** A class owns one concept; its file is named for that concept.
- **Organise by function and layer.** Source directories must reflect functional areas and architectural layers:
  - For technical libraries (for example `imperfect-graphics`), organise by layers and verticals of abstraction.
  - For game and application code (for example `skynerd_genesis`), prefer functional, semantic partitions by domain concept.
- Keep pure, deterministic domain logic separate from effectful runtime, UI, and I/O concerns.
- Preserve public module APIs and compatibility facades when refactoring.
- Keep work scoped to the project being changed. Do not make unrelated changes in sibling projects or submodules.

## Repository Map

- `skynerd_genesis` — Browser-native TypeScript + WebGPU Skynerd Genesis flight school and tensor cockpit.
- `imperfect-graphics` — Shared WebGPU/CPU graphics library (git submodule).
- `skynerd` — Earlier Skynerd reference implementation.
- `p2p_nerual_spatial` — Peer-to-peer neural spatial experiments.

## Code Craft

- **Clean code, simple code.** Prefer the smallest design that solves the problem well. Eliminate duplication, hidden coupling, and unnecessary cleverness.
- **Function size.** Aim for functions of roughly 11 lines. This is a target, not dogma: a function may be longer when it has a clear reason. A function of 100–500 lines must carry an explicit justification (in the task document, a comment, or the review notes) explaining why it is not decomposed.
- **Aesthetic filter.** Always apply the artistic aesthetic filter. Code should be pretty and pleasant to look at — a work of art that a colleague enjoys reading.
- Never leave placeholder, dead, or commented-out code behind.

## Uncertainty & Clarification

- Clarify vague requirements before acting, especially when two or more files or directories could match the request.
- Surface assumptions, options, and trade-offs early.
- Ask focused questions instead of guessing when an ambiguity could lead to the wrong change.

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

This repository keeps a written trail of every task. Follow it for **every** task, before writing any code.

### Before starting a task

1. Choose a short, kebab-case task name, e.g. `navbar-centre-button`.
2. Open the affected project's `docs/tasks/WORK.md` and append a new chapter:

   ```md
   ## <Task name>

   - **Who:** <agent or person doing the task, e.g. Big Pickle>
   - **Started:** <YYYY-MM-DD>
   - **Status:** In progress
   - **Details:** [docs/tasks/<task-name>.md](<task-name>.md)
   ```

3. Write the detailed description to `docs/tasks/<task-name>.md`: goal, current behaviour, expected result, constraints, and affected areas.
4. Point to that document from the `docs/tasks/WORK.md` chapter.

### While working

- Keep the chapter's `Status` honest: `In progress`, `Blocked` (with the reason), or `Done`.
- If the scope changes materially, update the chapter and task document instead of starting a second chapter.

### When the task is complete

- Set the chapter's `Status` to `Done` and add a `Completed` date.
- Add a one-line summary of what actually changed.
- Never delete or rewrite a finished chapter; later tasks get their own chapter below it.

## Verification

Keep the affected project's verification green before finishing. For `skynerd_genesis`:

```bash
npm run build:node
npm run build:web
npm test
```

Report verification results and any pre-existing failures honestly.

---

© 2026 Sadhbh Code, Imperfect Protocol, and contributors.
