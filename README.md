# conventional-commits-skill

A [Claude Code](https://claude.com/claude-code) skill that makes Claude write commit messages following the [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) spec.

```
feat(auth): add magic-link login
```

## Install

```bash
git clone https://github.com/maenard/conventional-commits-skill.git
mkdir -p ~/.claude/skills
cp -r conventional-commits-skill/conventional-commits ~/.claude/skills/
```

For a single project, copy it into `<project>/.claude/skills/` instead.

## Use

The skill runs automatically whenever Claude writes, suggests, or reviews a commit message. You can also call it directly with `/conventional-commits`.

## What it covers

- The standard types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
- Subject rules: imperative mood, lowercase, no trailing period, 72 characters max
- Scopes matched to the repo's existing `git log`
- Breaking changes (`!` and `BREAKING CHANGE:` footer) and footers like `Closes: #123`
- Splitting commits that mix unrelated changes
