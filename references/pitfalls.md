# Common Pitfalls

1. **Composite `run:` steps require `shell:`.** Unlike workflow steps, there is no default shell. With no CI here, a missing `shell:` only surfaces when a caller's workflow fails.

2. **Outputs must be wired twice.** The step writes `KEY=value` to `$GITHUB_OUTPUT` (needs an `id:`), and the action's `outputs.<name>.value` must reference `${{ steps.<id>.outputs.KEY }}`. A typo in either half yields an empty output with no error.

3. **Booleans are strings.** Outputs like `prerelease` and `exists` are the strings `'true'`/`'false'`. Callers compare with `== 'true'`, so changing the format (e.g. to `True` or `1`) is a breaking change.

4. **`required: false` without a `default:` means empty string.** Composite actions don't enforce `required`, and an omitted optional input is `''`. For example, `common/get-release-notes` declares `repo_name` as optional with no default, so a caller that omits it makes the API call with an empty repo name. Give optional inputs a sensible default, or handle `''` explicitly. Adding a default to an existing input still changes behavior, so ask first.

5. **`tag-exists` treats any non-404 as "exists".** A 401/403 from a bad token reports `EXISTS=true`. Keep this in mind when debugging release workflows that skip unexpectedly.

6. **New ecosystem directories need a Dependabot entry.** `.github/dependabot.yml` only scans the directory globs it lists, so actions in an unlisted directory keep stale SHAs.
