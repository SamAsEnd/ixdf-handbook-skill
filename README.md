# ixdf-handbook skill

A distributable [Claude skill](https://docs.claude.com/en/docs/claude-code/skills)
that packages the **Interaction Design Foundation (IxDF) Open Handbook** —
their Laravel + JavaScript coding conventions and engineering practices — so
Claude applies IxDF style when writing, reviewing, or refactoring code in an
IxDF-style codebase.

## What's inside

- **`SKILL.md`** — the skill entry point: scope, when to read which reference,
  and conventions at a glance.
- **`references/`** — the detail, one file per area, loaded on demand:
  - `php.md`, `laravel.md`, `sql.md` — backend conventions (verbatim)
  - `js.md`, `jsdoc.md`, `css.md`, `vuejs.md` — frontend conventions (verbatim)
  - `zen-code.md` — the IxDF "Zen Code" engineering philosophy
  - `backend.md`, `frontend.md` — library overviews (Clean Code PHP/JS, SOLID,
    #UseThePlatform, literature), summarized with links

Convention pages keep their code examples verbatim, because the exact style is
the point.

## Source

All content is sourced from the IxDF Open Handbook at
<https://handbook.ixdf.org/> (the convention pages under `/library/backend/`
and `/library/frontend/`, plus the "IxDF Zen Code" graphic). Conventions
were **fetched on 2026-06-21**. Content is © Interaction Design Foundation;
this repo packages it for use as a Claude skill. Re-fetch periodically to stay
in sync with the live handbook.

## Install

Pick one of the following.

### For a single project

Copy or symlink the skill into the project's `.claude/skills/` directory:

```bash
# Copy
cp -r /path/to/ixdf-handbook-skill /your/project/.claude/skills/ixdf-handbook

# …or symlink (keeps it in sync with this repo)
ln -s /path/to/ixdf-handbook-skill /your/project/.claude/skills/ixdf-handbook
```

### For all your projects

Install it into your personal skills directory so it's available everywhere:

```bash
# Copy
cp -r /path/to/ixdf-handbook-skill ~/.claude/skills/ixdf-handbook

# …or symlink
ln -s /path/to/ixdf-handbook-skill ~/.claude/skills/ixdf-handbook
```

The skill directory must be named `ixdf-handbook` (matching the `name` in
`SKILL.md`) and contain `SKILL.md` at its root. Once installed, Claude loads it
automatically when you work on PHP/Laravel/SQL/JS/CSS code in an IxDF codebase
or reference IxDF conventions.
