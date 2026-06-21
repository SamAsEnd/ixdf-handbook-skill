---
name: coding-conventions
description: >-
  House coding standard for Laravel + JavaScript/Vue web projects: conventions
  for PHP, Laravel, SQL, JavaScript, JSDoc, CSS, and Vue.js. Use when writing,
  reviewing, or refactoring code in such a project, or checking it against this
  standard. Best fit for PHP/Laravel back ends and Vue front ends; not meant for
  other languages or frameworks.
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
| PHP (types, OOP, exceptions, testing, security, …) | `references/php.md` |
| Laravel (Eloquent, controllers, routing, validation, security, …) | `references/laravel.md` |
| Database / SQL (DATETIME vs TIMESTAMP, SQL style) | `references/sql.md` |
| JavaScript (style, async/await, DOM, destructuring) | `references/js.md` |
| JSDoc type annotations | `references/jsdoc.md` |
| CSS / PostCSS (ITCSS + BEM, utility classes, naming) | `references/css.md` |
| Vue.js components (SFCs, props, naming, templates) | `references/vuejs.md` |
| Backend design principles (Clean Code, SOLID) | `references/backend.md` |
| Frontend design principles (Clean Code, UseThePlatform) | `references/frontend.md` |
| The "why" — engineering philosophy & review mindset | `references/zen-code.md` |

For a cross-cutting task (e.g. a Laravel feature with a Vue component and a
migration), read each relevant reference. For a code review, also skim
`references/zen-code.md` to set the reviewing mindset. Don't summarize a rule
from this table — open the file and apply the actual rule and its examples.

## Scope

This skill covers backend (PHP, Laravel, SQL) and frontend (JS, JSDoc, CSS,
Vue) coding conventions plus the engineering philosophy. Don't invent rules
that aren't in the references; if a topic isn't covered, say so and fall back
to general best practice.

## Source

Conventions adapted from the IxDF Open Handbook (handbook.ixdf.org), © Interaction
Design Foundation. See `README.md` for details.
