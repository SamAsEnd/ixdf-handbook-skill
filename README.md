# coding-conventions skill

A distributable [Claude skill](https://docs.claude.com/en/docs/claude-code/skills)
that packages a general **coding standard for web projects** — PHP, Laravel,
SQL, JavaScript, JSDoc, CSS, and Vue.js — so Claude applies a consistent style
when writing, reviewing, or refactoring code. The conventions are adapted from
the Interaction Design Foundation (IxDF) Open Handbook (see **Source** below).

## What's inside

- **`SKILL.md`** — the skill entry point: scope, when to read which reference,
  and conventions at a glance.
- **`references/`** — the detail, one file per area, loaded on demand:
  - `php.md`, `laravel.md`, `sql.md` — backend conventions
  - `js.md`, `jsdoc.md`, `css.md`, `vuejs.md` — frontend conventions
  - `zen-code.md` — engineering philosophy (code-review mindset)
  - `backend.md`, `frontend.md` — reference overviews (Clean Code PHP/JS, SOLID,
    #UseThePlatform, recommended reading), summarized with links

The convention files preserve their good/bad code examples, because the exact
style is the point.

## Source

Conventions are adapted from the IxDF Open Handbook at
<https://handbook.ixdf.org/> (the convention pages under `/library/backend/`
and `/library/frontend/`, plus the IxDF "Zen Code"), **fetched on 2026-06-21**.
The original content is © Interaction Design Foundation; this repo adapts and
packages it as a general-purpose Claude skill. Re-fetch periodically to stay in
sync with the upstream handbook.

## Install

Pick one of the following.

### For a single project

Copy or symlink the skill into the project's `.claude/skills/` directory:

```bash
# Copy
cp -r /path/to/ixdf-handbook-skill /your/project/.claude/skills/coding-conventions

# …or symlink (keeps it in sync with this repo)
ln -s /path/to/ixdf-handbook-skill /your/project/.claude/skills/coding-conventions
```

### For all your projects

Install it into your personal skills directory so it's available everywhere:

```bash
# Copy
cp -r /path/to/ixdf-handbook-skill ~/.claude/skills/coding-conventions

# …or symlink
ln -s /path/to/ixdf-handbook-skill ~/.claude/skills/coding-conventions
```

The skill directory must be named `coding-conventions` (matching the `name` in
`SKILL.md`) and contain `SKILL.md` at its root. Once installed, Claude loads it
automatically when you work on PHP/Laravel/SQL/JS/CSS/Vue code or ask it to
check code against these standards.
