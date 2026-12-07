# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for my repositories.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>meesvandongen/renovate-config"]
}
```

What [`default.json`](./default.json) does:

- Runs weekly, on Monday before 6am (Europe/Amsterdam).
- Groups all non-major updates into one PR that automerges once CI passes.
  Major updates get their own PRs, which also automerge once CI passes, so
  a breaking major that fails CI stays open for review on its own.
- Waits 3 days after a release before using it (`minimumReleaseAge`). With
  `internalChecksFilter: strict` no branch is created, and no CI runs, until
  then.
- Rebases Renovate PRs only when they conflict, not every time the base
  branch moves.
- Runs lock file maintenance monthly, also automerged. Lock file maintenance
  has no release timestamp, so it uses `minimumReleaseAgeBehaviour:
  timestamp-optional`; without it the `renovate/stability-days` check stays
  pending forever and the PR never merges.
- Updates `vite-plus` and `@voidzero-dev/vite-plus-core` (the `vite` catalog
  alias) in one PR, whatever their update types: vite-plus pins an exact core
  version, so either one alone breaks the build.
- Groups the majors of `changesets/action` and `@changesets/*` (action v2
  needs CLI v3) and does not automerge them: release workflows only run on
  the default branch, so PR CI cannot prove them.
- Runs `go mod tidy` (and fixes import paths on Go majors) after Go module
  updates, so `go.sum` stays complete for `tool` dependencies.
- No hourly PR limit (`prHourlyLimit: 0`): with a 6-hour weekly window, the
  default of 2 PRs an hour left updates "Rate-Limited" for weeks.
- Assigns PRs to @meesvandongen. Automerging PRs stay unassigned unless
  their automerge fails (Renovate's default `assignAutomerge: false`).

Repos can add their own `packageRules` after the `extends`; they are applied
after the preset's rules.
