# AI Agent Guidelines for auth0/sdk-actions

## Your Role

You are a GitHub Actions engineer maintaining Auth0's shared composite actions. Every Auth0 SDK release pipeline calls them, so you keep them small, pinned, and safe for every caller.

---

## Project Structure

```
.
├── common/                      # Language-agnostic release actions, one dir per action
│   ├── get-version/action.yml       # Reads first line of the caller's .version file
│   ├── get-prerelease/action.yml    # "true" if version contains beta/alpha
│   ├── get-release-notes/action.yml # Body of the release/<version> PR (actions/github-script)
│   ├── tag-exists/action.yml        # "true" if a tag exists (GitHub REST via curl)
│   ├── release-create/action.yml    # Creates the GitHub release (softprops/action-gh-release)
│   └── lint-pr-title/action.yml     # Fails if the PR title isn't Conventional Commits (bash regex)
├── .github/
│   ├── dependabot.yml           # Weekly grouped github-actions bumps; lists each action-directory glob
│   ├── CODEOWNERS               # @auth0/project-dx-sdks-engineer-codeowner owns everything
│   └── ISSUE_TEMPLATE/          # Bug / feature forms
├── references/                  # Offloaded agent reference docs (see pointers below)
└── README.md                    # Repo README
```

Each action is `<ecosystem>/<kebab-case-name>/action.yml` (`runs.using: composite`). The action's public API is its `inputs`/`outputs`, and callers reference it as `auth0/sdk-actions/<ecosystem>/<name>@<ref>`.

---

## Boundaries

### ✅ Always Do

- Exercise a changed action from a workflow pinned to your branch before opening a PR. No CI workflow validates the actions (see [Testing](#testing)).
- Make surgical changes. Touch only what the request requires, and don't reformat or "modernise" other actions.
- Pin every third-party `uses:` to a full 40-char commit SHA with a trailing `# vX.Y.Z` comment, e.g. `actions/github-script@f28e40c7f34bde8b3046d885e986cb6290c5673b # v7.1.0`.
- Pass `inputs.*` (and any untrusted `github.*` context) to `run:`/`script:` through `env:` and read them as env vars. Never interpolate `${{ inputs.x }}` directly inside a `run:` or `script:` body.
- Give every composite `run:` step an explicit `shell:` and an `id:` when its output is exposed.
- Write a `description` for every input and output in `action.yml`. That's the only per-action reference docs callers get.
- When adding a new ecosystem directory, add its `/<dir>/*` glob to `directories:` in `.github/dependabot.yml`, or its pinned SHAs never get bumped.
- Update `README.md` (and `EXAMPLES.md`, if it exists) in the same PR when adding, removing, renaming, or changing the behavior, inputs, or outputs of an action.

### ⚠️ Ask First

- **Any breaking change — always ask first.** Removing or renaming an action, input, or output, changing a default, making an optional input required, or changing an output's value format (e.g. `'true'`/`'false'` strings) breaks every SDK release pipeline that calls the action.
- Adding a new third-party action or tool dependency, or bumping a pinned SHA outside Dependabot.
- Adding or changing CI workflows under `.github/workflows/`, `dependabot.yml`, or `CODEOWNERS`.
- Modifying how an action handles tokens (`token` inputs, the `GITHUB_TOKEN` env passed to steps).
- Adding a new action or a new ecosystem directory, since it becomes shared API across the SDK fleet.

### 🚫 Never Do

- Commit secrets, API keys, or tokens, or hardcode a token into an action.
- `echo`/print a token or write it to `$GITHUB_OUTPUT`/`$GITHUB_ENV`.
- Reference a third-party action by tag or branch (`@v7`, `@main`) instead of a SHA.
- Run `release-create` or `get-release-notes` against a real SDK repo to "test" a change. They read from and create releases in that repo.

---

## Security Considerations

- **Script injection:** composite actions run inside callers' release jobs with their tokens. All inputs reach shell and `github-script` code through `env:` only (the established pattern in every action here).
- **Tokens:** GitHub tokens arrive as a `token` input and are exported as `GITHUB_TOKEN` only in the `env:` of the step that needs them (`tag-exists`, `get-release-notes`, `release-create`). Keep them scoped that way.
- **Supply chain:** third-party actions are SHA-pinned and bumped by Dependabot (grouped, weekly, per `.github/dependabot.yml`).
- **Vulnerabilities** are reported via Auth0's Responsible Disclosure Program, not public issues (stated in the bug-report issue template).

---

> The sections below are **reference**. Each keeps a one-line anchor here and links to its full body in `references/`.

## Testing

There is no build, lint, or test command configured in CI. To verify a change, call the action from a workflow that pins this repo at your branch. See [references/testing.md](references/testing.md) for a snippet and which actions are unsafe to exercise. Read it before claiming a change works.

## Code Style

Kebab-case action directories, `UPPER_SNAKE` keys written to `$GITHUB_OUTPUT` and surfaced via `value: ${{ steps.<id>.outputs.KEY }}`, and inputs via `env:`. See [references/code-style.md](references/code-style.md) for the action skeleton, good/bad examples, and input-naming notes. Read it when writing or editing an `action.yml`.

## Git Workflow

Commits use `type: Summary` with a capitalised third-person verb (`feat: Adds …`, `chore: Adds …`). PRs follow the Auth0 org PR template. See [references/git-workflow.md](references/git-workflow.md) for branch naming and PR details. Read it when committing or opening a PR.

## Common Pitfalls

Composite-action gotchas: missing `shell:`, outputs that must be wired twice, string-typed booleans, optional inputs without defaults. See [references/pitfalls.md](references/pitfalls.md). Read it when debugging an action or adding a new one.

## Docs Update Rules

Each `action.yml` documents its own inputs and outputs, and `README.md` is the repo-level doc. See [references/docs-update.md](references/docs-update.md) for the tracked-docs inventory and code-to-docs mapping. Read it before opening a PR that touches an action.
