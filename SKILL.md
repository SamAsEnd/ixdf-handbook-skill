---
name: ixdf-handbook
description: >-
  IxDF's open handbook for Laravel + JavaScript developers: coding conventions
  for PHP, Laravel, SQL, JS, JSDoc, and CSS, plus the team's "Zen Code"
  engineering philosophy. Use whenever writing, reviewing, or refactoring
  backend (PHP/Laravel/SQL) or frontend (JS/CSS) code in an IxDF codebase, when
  checking code against IxDF style, or when the user references IxDF
  conventions, the handbook, or "how IxDF does X".
---

# IxDF Handbook

Coding conventions and engineering practices from the Interaction Design
Foundation's open handbook (handbook.ixdf.org), packaged so you apply IxDF
style when working in an IxDF-style Laravel + JavaScript codebase.

## How to use this skill

The conventions live in `references/`, one file per area. **Before you write,
review, or refactor code in an area, read the matching reference file** and
follow it — the exact style (naming, casing, code formatting, good/bad
examples) is the point, so match it rather than paraphrasing from memory.

When reviewing or being asked "how does IxDF do X", cite the specific rule from
the relevant reference.

## When to read which reference

| You are working on… | Read |
| --- | --- |
| PHP (types, OOP, docblocks, strings, exceptions, regex, perf) | `references/php.md` |
| Laravel (Eloquent, controllers, routing, validation, Blade, jobs, security) | `references/laravel.md` |
| Database / SQL (DATETIME vs TIMESTAMP, SQL style) | `references/sql.md` |
| JavaScript (style, async/await, DOM, destructuring) | `references/js.md` |
| JSDoc type annotations | `references/jsdoc.md` |
| CSS / PostCSS (ITCSS + BEM, utility classes, naming) | `references/css.md` |
| Vue.js components (SFCs, props, naming, templates) | `references/vuejs.md` |
| The "why" — engineering philosophy & code-review mindset | `references/zen-code.md` |
| Backend library at large (Clean Code PHP, SOLID, literature) | `references/backend.md` |
| Frontend library at large (Clean Code JS, #UseThePlatform, literature) | `references/frontend.md` |

For a cross-cutting task (e.g. a Laravel feature with a Vue component and a
migration), read each relevant reference. For a code review, also skim
`references/zen-code.md` — IxDF reviews are "ultimately constructive" and
quality-focused.

## Conventions at a glance

These are pointers, not the full rules — open the reference before applying.

- **PHP** — Java-like, less magic / more types: `declare(strict_types=1)`,
  explicit property/param/return types, `final` classes + `private` methods by
  default, named constructors, type-casting over `intval()`, string
  interpolation with `{}`. (`php.md`)
- **Laravel** — single-action invokable controllers (no base class), Action
  classes, `Model::query()`, explicit routes (no `Route::resource`), kebab-case
  URLs / camelCase route params & names, array-notation validation, `__()` for
  translations, security (SQL injection / XSS / CSRF / mass assignment).
  (`laravel.md`)
- **SQL** — `DATETIME` for datetime values, `TIMESTAMP` for metadata; uppercase
  keywords. (`sql.md`)
- **JS** — `const` over `let`, never `var`; `function` keyword for declarations;
  `===` always; async/await; `data-*` attribute selectors; JSDoc for types.
  (`js.md`, `jsdoc.md`)
- **CSS** — ITCSS (superset of BEM) with camelCase block names, Tailwind-3-style
  utility classes, minimal PostCSS nesting. (`css.md`)
- **Vue** — multi-word PascalCase component names, detailed prop definitions,
  `:key` with `v-for`, always use directive shorthands, `<script>`/`<template>`/`<style>`
  order. (`vuejs.md`)
- **Zen Code** — product-centric, never compromise on quality; do it, then do
  it right, then do it better; boy-scout & broken-windows; self-documenting
  code + tests as the missing documentation. (`zen-code.md`)

## Scope

This skill covers IxDF's published backend (PHP, Laravel, SQL) and frontend
(JS, JSDoc, CSS, Vue) coding conventions plus the Zen Code philosophy. It does
not cover the handbook's non-engineering guides (OKRs, onboarding, people
operations, roles). Don't invent rules that aren't in the references; if a
topic isn't covered, say so and fall back to general best practice.
