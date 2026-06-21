# Backend library overview

Overview of IxDF's backend library (handbook.ixdf.org `/library/backend/`). The
two convention pages have dedicated verbatim references; the supplementary
pages are summarized here with links back to the handbook.

Source pages: `README.html`, `conventions--php.html`, `conventions--laravel.html`,
`clean-code-php.html`, `SOLID.html`, `literature.html`.

## Library contents

- **PHP conventions** → see `php.md` (verbatim)
- **Laravel conventions** → see `laravel.md` (verbatim)
- **Clean Code Principles for PHP** — summarized below
- **S.O.L.I.D. Principles for PHP** — summarized below
- **Literature** — summarized below

## Clean Code PHP: IxDF Way!

`https://handbook.ixdf.org/library/backend/clean-code-php.html`

Software engineering principles from Robert C. Martin's *Clean Code*, adapted
for PHP (7.1+). Read the full page before doing a substantial PHP refactor — it
has many before/after code examples. Sections:

- **Variables** — meaningful & pronounceable names; same vocabulary for the same type; searchable names; explanatory variables; avoid deep nesting / return early; avoid mental mapping; don't add unneeded context; default arguments instead of short-circuiting/conditionals.
- **Comparison** — use identical comparison (`===`); null coalescing operator.
- **Functions** — 2 or fewer arguments ideally; names say what they do; one level of abstraction; don't use flags as parameters; avoid side effects; names describe side effects; don't write to global functions; don't use a Singleton pattern; encapsulate conditionals; avoid negative conditionals; avoid conditionals (polymorphism); avoid type-checking; remove dead code.
- **Objects and Data Structures** — use object encapsulation; make members private/protected.
- **Classes** — prefer composition over inheritance; avoid fluent interfaces; prefer final classes.
- **Tests** — don't ship insufficient tests; use a coverage tool; don't skip trivial tests; an ignored test is a question about an ambiguity; test boundary conditions; exhaustively test near bugs; patterns of failure are revealing; test coverage patterns can be revealing; tests should be fast.
- **SOLID** — the five principles (see SOLID page).
- **Don't repeat yourself (DRY)**.

## S.O.L.I.D. Principles for PHP

`https://handbook.ixdf.org/library/backend/SOLID.html`

> Five agile principles that should guide you every time you write code.

1. **SRP**: Single Responsibility Principle — "A class should have one, and only one, reason to change." About actors and high-level architecture.
2. **OCP**: Open Closed Principle — open for extension, closed for modification.
3. **LSP**: Liskov Substitution Principle — subtypes must be substitutable for their base types.
4. **ISP**: Interface Segregation Principle — prefer many small, client-specific interfaces.
5. **DIP**: Dependency Inversion Principle — depend on abstractions, not concretions.

Each principle on the page has a worked PHP example and a conclusion. Read the
full page when designing class structure or reviewing architecture.

## Literature (back-end)

`https://handbook.ixdf.org/library/backend/literature.html`

Curated reading list IxDF expects backend developers to study. Highlights:

- Classic programming: *Clean Code* (Robert C. Martin) and/or *Code Complete, 2nd ed.* (Steve McConnell).
- Framework: official Laravel documentation.
- Design Patterns (GoF / *Head First Design Patterns* / Refactoring.Guru).
- Server management: *Servers for Hackers* (Chris Fidao).
- Clean Architecture (Robert C. Martin).
- Topics: SOLID; KISS, YAGNI & DRY.
- Optional: TDD in Laravel; *The Pragmatic Programmer*; *Domain-Driven Design Distilled*.
- Subscriptions: PHP Annotated Monthly, Laravel News; Laracon EU / PHP UK Conference (YouTube); blogs by Freek (freek.dev), Brent Roose (stitcher.io), Tim MacDonald.
