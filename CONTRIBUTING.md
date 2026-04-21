# Contributing

## Commits and Releases

This repo follows [Conventional Commits](https://www.conventionalcommits.org/). Every PR title
must conform — it becomes the squash-merge commit message on `main` and drives automated releases.

### Allowed types

| Type       | When to use                              | Version bump (pre-1.0) |
|------------|------------------------------------------|------------------------|
| `feat`     | New feature or capability                | MINOR (0.x → 0.x+1)   |
| `fix`      | Bug fix                                  | PATCH (0.x.y → 0.x.y+1) |
| `docs`     | Documentation only                       | none                   |
| `refactor` | Code restructure, no behavior change     | none                   |
| `test`     | Add or fix tests                         | none                   |
| `chore`    | Maintenance, dependencies                | none                   |
| `perf`     | Performance improvement                  | PATCH                  |
| `ci`       | CI/CD changes                            | none                   |
| `style`    | Formatting, whitespace                   | none                   |
| `build`    | Build system changes                     | none                   |

Append `!` after the type for breaking changes: `feat!: drop support for macOS 12`

### Good PR title examples ✅

```
feat: add split-transaction support
fix(applescript): handle accounts with special characters
chore: upgrade @raycast/api to latest
feat!: rename defaultAccount preference key
docs: add troubleshooting entry for Tag column
```

### Bad PR title examples ❌

```
fixed stuff              # no type prefix
Feature/new-login        # branch name, not a commit message
WIP: auth changes        # not a Conventional Commits type
update code              # vague, no type
```

### How releases work

After a PR merges to `main`, release-please opens a Release PR within ~1 minute. Once all required
status checks pass on that PR, GitHub automatically squash-merges it — cutting the release, tagging
the version, and publishing the changelog. No manual merge step needed.

## AppleScript changes

The AppleScript in `src/utils/applescript.ts` is the most brittle part of the extension — Quicken's
UI can vary between versions. If you're testing against a different Quicken version, please note the
field order and any timing adjustments in your PR description.

## Before submitting

```bash
npm run lint      # check for issues
npm run fix-lint  # auto-fix most of them
```
