# Testing

This repo has no build step, no test suite, and no CI workflow. Nothing runs automatically on a PR, so a change is only verified if you exercise it.

## Verifying a behavior change

Call the action from a workflow that pins this repo at your branch or commit, for example in a fork or sandbox repo:

```yaml
- uses: auth0/sdk-actions/common/get-version@<your-branch-or-sha>
  id: version
- run: echo "version=${VERSION}"
  shell: bash
  env:
    VERSION: ${{ steps.version.outputs.version }}
```

- `get-version` and `get-prerelease` are safe to run anywhere. They only read a file or compare a string.
- `tag-exists` only reads, but needs a token for the repo it runs in.
- `get-release-notes` and `release-create` act on a real repository's PRs and releases. Run them only in a sandbox repo, never against an SDK repo. Ask first.

In the PR's Testing section, say which actions you exercised and how.
