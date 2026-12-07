# Git Workflow

## Branch naming

Branches are `<type>/<short-kebab-topic>`, matching the commit type, e.g. `feat/common-sdk-actions` and `feat/setup-dependabot`. Dependabot opens its own `dependabot/github_actions/...` branches. Target `main`.

## Commit messages

`<type>: <Summary>`, where the summary starts with a capitalised third-person verb. Types on `main` are `feat` and `chore`.

```
feat: Adds common sdk release actions (#3)
chore: Setup dependabot.yml (#4)
chore: Adds Issue Templates (#2)
chore: Adds CODEOWNERS
```

Recent PRs were squash-merged, so the PR title becomes the commit on `main` with ` (#N)` appended. Give the PR title the same format.

## Pull requests

There is no local `.github/PULL_REQUEST_TEMPLATE.md`, so the [Auth0 org-level PR template](https://github.com/auth0/.github/blob/master/.github/PULL_REQUEST_TEMPLATE.md) applies. Its sections are Description, References, Testing, and Checklist. In the checklist, address adding test coverage for new/changed functionality, documenting new/changed functionality, and targeting the correct base branch if it isn't the default.

- `CODEOWNERS` routes every review to `@auth0/project-dx-sdks-engineer-codeowner`.
- There are no CI checks, so under Testing say how the action change was exercised (see [testing.md](testing.md)).
- Call out any change to an action's inputs/outputs explicitly. Callers across the SDK fleet depend on them.
