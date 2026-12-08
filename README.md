# mtt-git-flow

Agent skill that teaches coding agents (Claude Code, Codex, Cursor, OpenCode and others) the team's git flow:
branch naming, where to branch off, QA via `stage`, releases `release/{year}.{week}.{n}` with version bump, hotfixes.

## Install

Run from your project root:

```bash
npx skills add alexey-kunitsky-plrx/mtt-git-flow
```

Or via SSH (requires an SSH key added to GitHub):

```bash
npx skills add git@github.com:alexey-kunitsky-plrx/mtt-git-flow.git
```

Add `-g` to install it for all projects.

## Flow in short

- `feature/*`, `bugfix/*`, `hotfix/*`, `chore/*` — always from fresh `origin/main`.
- `feature/*` / `bugfix/*` → PR to `stage` for QA.
- `main` receives changes only via PR from `release/*`.
- Release: `release/*` from `main`, merge QA-approved branches, bump version, PR to `main`.
- Critical production bug → `hotfix/*` → new `release/*`.

Full instructions: [`skills/git-flow/SKILL.md`](skills/git-flow/SKILL.md).
