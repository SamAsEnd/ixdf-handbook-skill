# Frontend reference overview

> Adapted from the IxDF Open Handbook (handbook.ixdf.org `/library/frontend/`).

The JS, JSDoc, CSS, and Vue conventions have dedicated reference files; the
supplementary frontend material (Clean Code, #UseThePlatform, recommended
reading) is summarized here with links back to the source.

## Contents

- **JavaScript conventions** → see `js.md`
- **JSDoc conventions** → see `jsdoc.md`
- **Vue.js conventions** → see `vuejs.md`
- **CSS conventions** → see `css.md`
- **Clean Code Principles for JavaScript** — summarized below
- **#UseThePlatform** — summarized below
- **Recommended reading** — summarized below

## Clean Code for JavaScript

`https://handbook.ixdf.org/library/frontend/clean-code-js.html`

Software engineering principles from Robert C. Martin's *Clean Code*, adapted
for JavaScript. The JS conventions explicitly extend this page. Read it in full
before a substantial JS refactor — it's example-heavy. Sections:

- **Variables** — meaningful & pronounceable names; same vocabulary for the same type; searchable names; explanatory variables; avoid mental mapping; don't add unneeded context; default arguments instead of short-circuiting/conditionals.
- **Functions** — 2 or fewer arguments ideally; do one thing; names say what they do; one level of abstraction; remove duplicate code; set default objects with `Object.assign`; don't use flags as parameters; avoid side effects; don't write to global functions; favor functional over imperative programming; encapsulate conditionals; avoid negative conditionals; avoid conditionals; avoid type-checking; don't over-optimize; remove dead code.
- **Objects and Data Structures** — use getters and setters; make objects have private members.
- **Classes** — prefer ES2015/ES6 classes over ES5 plain functions; avoid fluent interfaces; prefer composition over inheritance.
- **SOLID** — the five principles applied to JS.
- **Testing** — single concept per test.
- **Concurrency** — use Promises, not callbacks; async/await is even cleaner than Promises.
- **Error Handling** — don't ignore caught errors; don't ignore rejected promises.
- **Formatting** — consistent capitalization; callers and callees should be close.
- **Comments** — only comment things with business-logic complexity; don't leave commented-out code; no journal comments; avoid positional markers.

## #UseThePlatform

`https://handbook.ixdf.org/library/frontend/use-the-platform.html`

A principle (and resource list) favoring native web platform features over
heavy abstractions. Curated resources:

- The Vanilla JavaScript Repository
- Web Components created by GitHub
- What PWA Can Do Today
- Plain Vanilla

## Recommended reading (front-end)

`https://handbook.ixdf.org/library/frontend/literature.html`

A curated reading list for frontend developers. Highlights:

- **Backend foundations** for frontend devs: Laravel Blade (`@extend`, `@include`, `@component`, `@section`, `@push`, `@foreach`, `@if`; escaped `{{ }}` vs unescaped `{!! !!}`).
- **Frontend foundations**: *Clean Code: JavaScript*; *Eloquent JavaScript*; *Refactoring* (Martin Fowler, 2nd ed.); *Learning JavaScript Design Patterns* (Addy Osmani); *CSS Secrets* (Lea Verou); BEM methodology (MindBEMding, BEM 101); KISS, YAGNI & DRY; optional *High Performance Browser Networking*.
- **Subscriptions**: JavaScript Weekly, Frontend Focus, Google Chrome Developers (YouTube), dev-channel (Medium); optional CSS Weekly, Inclusive Components.
- **Awesome lists**: Awesome JavaScript, Awesome CSS, Awesome BEM.
