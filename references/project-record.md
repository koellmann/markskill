# Project record

Use this reference at task start inside a repository, and whenever a task establishes a durable fact that code alone does not carry. Reuse whatever record files the repository already has — never create a parallel authority.

## Conventional owners

| File | Owns | Never holds |
| --- | --- | --- |
| `AGENTS.md` / `CLAUDE.md` | Operating rules, commands, architecture pointers, non-negotiables | Product copy, raw token dumps, session logs |
| `PRODUCT.md` | Users, positioning, capabilities/constraints, voice exemplars, real evidence & absences | Visual recipes, invented proof |
| `DESIGN.md` | Visual direction, token/component locations, canonical asset paths | Copied token values that live in CSS |
| Repo memory / docs index (if present) | Non-derivable decisions, invariants, and task routing | Anything `grep`, tests, or `git log` returns |

## Read first, write on learn, reconcile

1. **Read first:** Load only the record files relevant to the task. Verify against code whenever a doc looks stale; a doc that misdescribes verified code loses and is fixed in the same change.
2. **Write on learn:** Record a fact only if it was derived at real cost, is not cheaply derivable from code/git, and matters to future tasks (e.g., accepted decisions with rejected alternatives, canonical asset paths, invariant owners, exact verification commands). Date decisions with an absolute date (`YYYY-MM-DD`). Prefer file paths over descriptions. Never write outside the repository.
3. **Keep it thin:** Entry files stay short enough to read carefully on every session. Update or delete wrong entries instead of appending contradictions.
4. **Reconcile at boundaries:** At meaningful completions, integrations, or releases, fix stale commands/paths in touched docs, mark superseded specs as historical with a pointer to their replacement, and close fulfilled items. Do not audit every Markdown file after a small edit.
