# Backend principles (Clean Code & SOLID)

> Adapted from the IxDF Open Handbook (handbook.ixdf.org `/library/backend/`).

Cross-cutting backend principles that the PHP and Laravel conventions build on.
The concrete rules live in `php.md` and `laravel.md`; this file is the design
checklist to apply when writing or reviewing PHP, especially during refactors
and architecture reviews.

## Clean Code for PHP

Software engineering principles from Robert C. Martin's *Clean Code*, applied to
modern PHP. Use as a review checklist:

- **Variables** — meaningful & pronounceable names; same vocabulary for the same type; searchable names; explanatory variables; avoid deep nesting / return early; avoid mental mapping; don't add unneeded context; default arguments instead of short-circuiting/conditionals.
- **Comparison** — use identical comparison (`===`); use the null coalescing operator.
- **Functions** — 2 or fewer arguments ideally; names say what they do; one level of abstraction per function; don't use flags as parameters; avoid side effects; name functions for their side effects; don't write to global state; avoid the Singleton pattern; encapsulate conditionals; avoid negative conditionals; replace conditionals with polymorphism; avoid type-checking; remove dead code.
- **Objects and Data Structures** — encapsulate; make members private/protected.
- **Classes** — prefer composition over inheritance; avoid fluent interfaces; prefer `final` classes.
- **Tests** — don't ship insufficient tests; use a coverage tool; don't skip "trivial" tests; an ignored test is a question about an ambiguity; test boundary conditions; exhaustively test near bugs; patterns of failure are revealing; tests should be fast.
- **DRY** — don't repeat yourself.

## S.O.L.I.D. Principles for PHP

Five principles to guide class and module design:

1. **SRP — Single Responsibility**: a class should have one, and only one, reason to change.
2. **OCP — Open/Closed**: open for extension, closed for modification.
3. **LSP — Liskov Substitution**: subtypes must be substitutable for their base types.
4. **ISP — Interface Segregation**: prefer many small, client-specific interfaces over one fat interface.
5. **DIP — Dependency Inversion**: depend on abstractions, not concretions.

Apply these when designing class structure or reviewing architecture.

## Further reading

- *Clean Code* — Robert C. Martin
- *Code Complete, 2nd ed.* — Steve McConnell
- *Clean Architecture* — Robert C. Martin
- *The Pragmatic Programmer*
- *Domain-Driven Design Distilled*
- Design Patterns (GoF) / *Head First Design Patterns*
- Official Laravel documentation
