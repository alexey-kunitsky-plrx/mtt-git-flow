---
name: git-flow
description: >
  Git branch flow of this repository: how to name a branch, which branch to branch off, where to open a PR,
  how to send a task to QA (stage), how to cut a release `release/{year}.{week}.{n}` with version bump,
  and how to ship a hotfix. Use whenever the user starts a new task, asks to create/rename a branch,
  "send to QA / to stage", "make a release", "ship", "hotfix", "bump version", open a PR,
  or asks anything about branches, merges, rebases or releases in this repo.
---

# Git Flow

```
main ──┬───────────────────────────────┬──────────────▶ (production)
       │                               │ PR release/* → main
       ├─ feature/user-table ──┐       │
       │                       ├─▶ release/2024.42.1 (+ chore: bump version)
       │                       │
stage ◀┘ PR feature/* → stage (QA)
```

## Safety rules for the agent

- Always `git fetch origin` before creating branches or computing a release number.
- PR into `main` is opened **only from `release/*`**. If the user asks to open a PR into `main` from any other
  branch (`feature/*`, `bugfix/*`, `hotfix/*`, `chore/*`, `stage`) — refuse and offer to cut a release instead (section 4).
- Never push to `main`/`stage` directly, never force-push them, never merge `stage` into anything.
- Before `git push`, opening a PR, deleting branches or force-pushing — show the plan and get explicit user confirmation.
- If the working tree is dirty when switching branches — stop and ask the user (stash / commit / carry changes).
- If the current branch name violates the rules — point it out and suggest a correct name.

## 1. Start a task

1. Pick the type:
   - new functionality / task → `feature/`
   - bug → see the table below
   - CI, Backstage, docs, dependencies, agent rules → `chore/`

   | Situation | Branch | Path |
   |-----------|--------|------|
   | Bug found on `stage` while QA tests your feature | none — same `feature/*` | PR to `stage` again |
   | Bug in production, not critical, can wait for a regular release | `bugfix/*` | `stage` (QA) → `release/*` → `main`, like a feature |
   | Critical bug in production after deploy, must be fixed ASAP | `hotfix/*` | straight into a new `release/*` → `main` (section 5) |

   If it is unclear whether the bug is critical — ask the user, do not default to `hotfix/`.
2. Name: `<type>/<what-it-does>` — English, lowercase kebab-case, 2–5 words, reflects the meaning of the task.
   Good: `feature/user-table`, `bugfix/news-card-animation`, `chore/update-eslint`.
   Bad: `feat/x`, `fix/bug`, `feature/ASANA-123`, `feature/UserTable`, `test/...`.
   If the task description is not enough to name the branch — propose 2–3 names and ask.
3. Always branch off a fresh `main`:
   ```bash
   git fetch origin
   git switch -c feature/user-table origin/main
   ```
4. One task — one branch. Do not reuse old branches for new tasks.

## 2. Keep the branch up to date

Need changes from `main` → rebase (never merge `main` into the feature, never merge `stage` anywhere):
```bash
git fetch origin
git rebase origin/main
git push --force-with-lease   # only if nobody else works on this branch — ask the user
```

## 3. Send to QA (stage)

1. Push the branch, open PR `feature/user-table` → `stage`.
2. If `stage` is behind `main` (`git log origin/stage..origin/main` is not empty), first merge `main` into `stage`
   so the PR contains only the task's changes:
   ```bash
   git switch stage && git pull
   git merge origin/main
   git push origin stage
   ```
   This is the only allowed direct push to `stage` — confirm with the user first.
3. Bugs found on stage → keep fixing in the same `feature/*`, open a PR to `stage` again.

PR: title in English (`Feat/User table`, `Bugfix/News card animation`), linked to the Asana task.

## 4. Release

Only QA-approved branches go into a release. Several approved features may go into one release.

1. Compute the release name `release/{ISO year}.{ISO week without leading zero}.{n}`, where `n` is the next
   number within the week (start from `1`):
   ```bash
   git fetch origin --prune
   WEEK="$(date +%G).$(date +%V | sed 's/^0//')"
   LAST=$({ git show origin/main:package.json | sed -n 's/.*"version": "\(.*\)".*/\1/p'; git ls-remote --heads origin 'release/*' | sed 's#.*refs/heads/release/##'; } | grep "^$WEEK\." | cut -d. -f3 | sort -n | tail -1)
   echo "release/$WEEK.$((${LAST:-0} + 1))"
   ```
   Show the result to the user — they may want a different number (e.g. a release prepared in parallel).
2. Create the release branch from `main` and merge the feature(s) into it:
   ```bash
   git switch -c release/2024.42.1 origin/main
   git merge --no-ff origin/feature/user-table
   ```
3. Bump the app version to exactly the release number (without `release/`) — updates `package.json` and `package-lock.json`, does not commit or tag:
   ```bash
   npm version 2024.42.1 --no-git-tag-version
   ```
   Commit: `chore: bump version`.
4. Push, open PR `release/2024.42.1` → `main`, title `Release/2024.42.1`.
5. After merge and deploy — delete the feature and release branches (local and remote, ask first).

## 5. Hotfix

Critical bug in production after deploy:

1. `git switch -c hotfix/user-table-pagination origin/main` — fix there.
2. New release with the next number: `release/2024.42.2` from `main`, merge the hotfix branch into it,
   bump version (`npm version 2024.42.2 --no-git-tag-version`), commit `chore: bump version`.
3. PR `release/2024.42.2` → `main`, merge, deploy, delete `release/2024.42.2` and `hotfix/user-table-pagination`.

## Commits

Conventional Commits, enforced by commitlint: `type(scope): description`
(`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`). English, imperative, lowercase.
Examples: `feat(auth): add login button`, `fix: prevent crash on login page`, `chore: bump version`.
