---
name: coding-conventions
description: >-
  Coding conventions and best practices for PHP, Laravel (Eloquent, validation,
  security), SQL, JavaScript (async/await, JSDoc), CSS (BEM/ITCSS), and Vue.js
  components. Use when writing, reviewing, or refactoring backend or frontend
  web code, checking code against these standards, or applying SOLID/Clean Code
  principles. Adapted from the IxDF Open Handbook.
---

# Coding conventions

This file is an **index**, not the rules themselves. The actual conventions
live in `references/`, one file per area, loaded on demand. Use the table below
to route to the right file.

## How to use this skill

**Before you write, review, or refactor code in an area, read the matching
reference file** and follow it — the exact style (naming, casing, code
formatting, good/bad examples) is the point, so match it rather than
paraphrasing from memory.

When reviewing, cite the specific rule from the relevant reference.

## When to read which reference

| You are working on… | Read |
| --- | --- |
| PHP (types, OOP, enums, docblocks, strings, exceptions, regex, testing/QA, security, performance) | `references/php.md` |
| Laravel (Eloquent, DI/facades, migrations, controllers, routing, validation, Blade, jobs, events, config, security) | `references/laravel.md` |
| Database / SQL (DATETIME vs TIMESTAMP, SQL style) | `references/sql.md` |
| JavaScript (style, ESLint, async/await, DOM, destructuring, explicit type defs) | `references/js.md` |
| JSDoc type annotations | `references/jsdoc.md` |
| CSS / PostCSS (ITCSS + BEM, utility classes, naming) | `references/css.md` |
| Vue.js components (SFCs, props & casing, naming, templates, `v-if`/`v-for`, base components) | `references/vuejs.md` |
| The "why" — engineering philosophy & code-review mindset | `references/zen-code.md` |
| Backend reference at large (Clean Code PHP, SOLID, recommended reading) | `references/backend.md` |
| Frontend reference at large (Clean Code JS, #UseThePlatform, recommended reading) | `references/frontend.md` |

For a cross-cutting task (e.g. a Laravel feature with a Vue component and a
migration), read each relevant reference. For a code review, also skim
`references/zen-code.md` to set the reviewing mindset.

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
  `:key` with `v-for` (never `v-if` on the same element), always use directive
  shorthands, `<script>`/`<template>`/`<style>` order. (`vuejs.md`)
- **Engineering philosophy** — product-centric, never compromise on quality;
  do it, then do it right, then do it better; boy-scout & broken-windows;
  self-documenting code + tests as the missing documentation. (`zen-code.md`)

## Scope

This skill covers backend (PHP, Laravel, SQL) and frontend (JS, JSDoc, CSS,
Vue) coding conventions plus the engineering philosophy. Don't invent rules
that aren't in the references; if a topic isn't covered, say so and fall back
to general best practice.

## Source

Conventions adapted from the IxDF Open Handbook (handbook.ixdf.org), © Interaction
Design Foundation. See `README.md` for details.
