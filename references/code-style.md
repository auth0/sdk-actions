# Code Style

No linter or formatter is configured in the repo. Follow the patterns in the existing `common/*/action.yml` files.

## Layout & naming

- One action per directory: `<ecosystem>/<kebab-case-name>/action.yml` (`common/` holds the language-agnostic actions).
- `name:` is a short sentence describing the result ("Return the version from the .version file"). `description:` says what it returns or does, including edge cases ("…or an empty string if no such pull request exists").
- Step `id`s are snake_case or kebab-case (`get_version`, `tag-exists`). Keys written to `$GITHUB_OUTPUT` are `UPPER_SNAKE` (`VERSION`, `PRERELEASE`, `EXISTS`, `RELEASE_NOTES`). The public `outputs:` name is lower-case (`version`, `prerelease`, `exists`, `release-notes`).
- Input naming is **mixed**: mostly snake_case (`repo_name`, `repo_owner`, `fail_on_unmatched_files`), with one kebab-case input (`working-directory` in `get-version`). Match the action you're editing, and **never rename** an existing input to make it consistent, because renaming breaks callers.
- Boolean inputs/outputs are the strings `'true'` / `'false'`, with string defaults (`default: 'false'`).

## Action skeleton

```yaml
name: Return a boolean indicating if the version contains prerelease identifiers
description: Returns true if the version contains a "beta" or "alpha" identifier, otherwise false.

inputs:
  version:
    description: The version to inspect, e.g. 1.2.3 or 1.2.3-beta.1.
    required: true

outputs:
  prerelease:
    description: "'true' if the version is a prerelease, otherwise 'false'."
    value: ${{ steps.get_prerelease.outputs.PRERELEASE }}

runs:
  using: composite

  steps:
    - id: get_prerelease
      shell: bash
      run: |
        if [[ "${VERSION}" == *"beta"* || "${VERSION}" == *"alpha"* ]]; then
          echo "PRERELEASE=true" >> $GITHUB_OUTPUT
        else
          echo "PRERELEASE=false" >> $GITHUB_OUTPUT
        fi
      env:
        VERSION: ${{ inputs.version }}
```

(From `common/get-prerelease/action.yml`.)

## ✅ Good vs ❌ Bad

**✅ Good:** input goes through `env:`, third-party action pinned to a SHA, output exposed via the step id.

```yaml
    - uses: actions/github-script@f28e40c7f34bde8b3046d885e986cb6290c5673b # v7.1.0
      id: get_release_notes
      with:
        result-encoding: string
        script: |
          const { data: pulls } = await github.rest.pulls.list({
            owner: process.env.REPO_OWNER,
            repo: process.env.REPO_NAME,
            state: 'all',
            head: `${process.env.REPO_OWNER}:release/${process.env.VERSION}`,
          });
          core.setOutput('RELEASE_NOTES', pulls[0] ? pulls[0].body : '');
      env:
        GITHUB_TOKEN: ${{ inputs.token }}
        REPO_OWNER: ${{ inputs.repo_owner }}
        REPO_NAME: ${{ inputs.repo_name }}
        VERSION: ${{ inputs.version }}
```

**❌ Bad:** tag-pinned action, inputs interpolated straight into code (script injection), no `shell:` on the run step.

```yaml
    - uses: actions/github-script@v7
      with:
        script: |
          const head = '${{ inputs.repo_owner }}:release/${{ inputs.version }}';
    - run: echo "VERSION=${{ inputs.version }}" >> $GITHUB_OUTPUT
```

## Patterns used in this project

- **Thin wrappers around pinned upstream actions.** `release-create` wraps `softprops/action-gh-release` and `get-release-notes` wraps `actions/github-script`. Inputs are forwarded via `with:` and tokens via `env: GITHUB_TOKEN`.
- **Plain bash for simple logic.** `get-version`, `get-prerelease`, and `tag-exists` are single `shell: bash` steps that write one key to `$GITHUB_OUTPUT`.
