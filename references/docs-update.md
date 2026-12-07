# Docs Update Rules

A PR that adds an action or changes an action's inputs, outputs, or behavior is **not complete** until the docs below are updated in the same PR.

## Tracked docs

| Doc | What it covers | Exists |
|-----|----------------|--------|
| `README.md` | Repo-level overview of the shared actions | present |
| `<ecosystem>/<name>/action.yml` | `name`, `description`, and per-input/output `description`/`required`/`default`. This is the only per-action reference | present (one per action) |
| `EXAMPLES.md` | Caller workflow snippets | ❌ missing. Create it if you're adding usage examples |

## When you change code, update these docs

| When this changes | Update these docs |
|-------------------|-------------------|
| New action added | `README.md`: list the action with a one-line description |
| Action removed or renamed (directory moved) | `README.md`: remove or update references. This is a breaking change, so ask first |
| Action behavior / return value changed | `action.yml`: `description` and affected output `description`s. `README.md` if it describes the action |
| Input or output added, removed, renamed, or default changed | `action.yml`: that input/output's `description`/`default`/`required`. Removal, rename, or a new default is breaking, so ask first |
