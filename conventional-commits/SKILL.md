---
name: conventional-commits
description: Use whenever writing, drafting, suggesting, or reviewing a git commit message (git commit, amend, squash, PR title). Formats messages to the Conventional Commits 1.0.0 spec - type(scope): subject, optional body, and footers like BREAKING CHANGE.
---

# Conventional Commits

Every commit message follows [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

## Format

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

## Types

| Type | Use for |
|------|---------|
| `feat` | A new user-facing feature (bumps MINOR) |
| `fix` | A bug fix (bumps PATCH) |
| `docs` | Documentation only |
| `style` | Formatting, whitespace, semicolons; no logic change |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | Performance improvement |
| `test` | Adding or fixing tests |
| `build` | Build system or dependencies (npm, gradle, Docker) |
| `ci` | CI config and scripts |
| `chore` | Maintenance that touches no src or test code |
| `revert` | Reverts a previous commit |

Pick the type from what the change *does*, not which files it touches. If a commit needs two types, split it into two commits.

## Rules

1. **Subject line**
   - Imperative mood: "add", not "added" or "adds".
   - Lowercase after the colon; no trailing period.
   - Max 72 characters total (aim for ~50).
2. **Scope** (optional): a noun naming the affected area, in parentheses: `feat(auth):`, `fix(api):`. Reuse scopes already present in `git log` for this repo.
3. **Body** (optional): one blank line after the subject. Explain *what* and *why*, not *how*. Wrap at 72 characters.
4. **Breaking changes**: add `!` before the colon AND/OR a footer `BREAKING CHANGE: <what breaks and how to migrate>`. Bumps MAJOR.
5. **Footers**: one blank line after the body, `Token: value` format. Examples: `Refs: #123`, `Closes: #45`, `Co-authored-by: Name <email>`. Keep any attribution footers the environment requires.

## Workflow

1. Run `git diff --staged` (or `git diff` if nothing is staged) to see the actual change.
2. Run `git log --oneline -20` to match the repo's existing scopes and style.
3. Choose type, then scope, then write the subject.
4. Add a body only when the "why" is not obvious from the subject.
5. Commit with a heredoc so formatting survives:

```bash
git commit -m "$(cat <<'EOF'
feat(auth): add magic-link login

Users without passwords can now sign in through an emailed link.
Links expire after 15 minutes.

Closes: #142
EOF
)"
```

## Examples

```
fix(parser): handle empty input without crashing
```

```
feat(api)!: drop support for v1 endpoints

BREAKING CHANGE: /v1/* routes are removed. Migrate to /v2/*.
```

```
refactor: extract retry logic into shared helper
```

```
revert: feat(auth): add magic-link login

This reverts commit 1a2b3c4.
```

## Bad → good

| Bad | Good |
|-----|------|
| `Fixed bug` | `fix(cart): prevent negative item quantities` |
| `feat: Added new button.` | `feat(ui): add export button to reports page` |
| `update stuff` | `chore(deps): bump lodash to 4.17.21` |
| `feat: add login and fix header and update docs` | Split into 3 commits |

## PR titles

When a repo squash-merges, use the same `<type>(scope): description` format for the PR title.
