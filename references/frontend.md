# Frontend principles (Clean Code & UseThePlatform)

> Adapted from the IxDF Open Handbook (handbook.ixdf.org `/library/frontend/`).

Cross-cutting frontend principles that the JS, JSDoc, CSS, and Vue conventions
build on. The concrete rules live in `js.md`, `jsdoc.md`, `css.md`, and
`vuejs.md`; this file is the design checklist to apply when writing or reviewing
frontend code, especially during refactors. The JS conventions explicitly extend
the Clean Code principles below.

## Clean Code for JavaScript

Software engineering principles from Robert C. Martin's *Clean Code*, applied to
JavaScript. Use as a review checklist:

- **Variables** — meaningful & pronounceable names; same vocabulary for the same type; searchable names; explanatory variables; avoid mental mapping; don't add unneeded context; default arguments instead of short-circuiting/conditionals.
- **Functions** — 2 or fewer arguments ideally; do one thing; names say what they do; one level of abstraction; remove duplicate code; set default objects with `Object.assign`; don't use flags as parameters; avoid side effects; don't write to global state; favor functional over imperative; encapsulate conditionals; avoid negative conditionals; avoid type-checking; don't over-optimize; remove dead code.
- **Objects and Data Structures** — use getters and setters; make members private.
- **Classes** — prefer ES2015+ classes over ES5 plain functions; avoid fluent interfaces; prefer composition over inheritance.
- **Testing** — single concept per test.
- **Concurrency** — use Promises, not callbacks; `async/await` is cleaner still.
- **Error Handling** — don't ignore caught errors; don't ignore rejected promises.
- **Formatting** — consistent capitalization; keep callers and callees close.
- **Comments** — only comment business-logic complexity; no commented-out code; no journal comments; no positional markers.

## #UseThePlatform

Favor native web-platform features over heavy abstractions: reach for built-in
DOM/Web APIs, Web Components, and progressive enhancement before adding a
framework or library to solve something the platform already does.

## Further reading

- *Clean Code: JavaScript*
- *Eloquent JavaScript*
- *Refactoring*, 2nd ed. — Martin Fowler
- *Learning JavaScript Design Patterns* — Addy Osmani
- *CSS Secrets* — Lea Verou
- BEM methodology (MindBEMding, BEM 101)
- Principles: KISS, YAGNI, DRY
