# devin-history

Exports Devin session history into durable formats: Obsidian-ready Markdown notes, a searchable JSON dump, CSV, and an audit report. GUI session metadata (`state.vscdb`) exports too.

## Why it exists

Sessions are trapped in `sessions.db`. History makes them searchable, archivable and reviewable — the raw material for memory, evals and audits.

## Install

```bash
pipx install devin-history
devin-history list
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-history list` | list sessions available in the store |
| `devin-history export --format md|json|csv` | export sessions to durable formats |

## What it touches

**Reads:** `sessions.db`, `state.vscdb`.
**Writes:** export files where you point them.

## Limitations

- Export formats are snapshots; re-export after new sessions.
- GUI metadata coverage depends on Desktop version.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
