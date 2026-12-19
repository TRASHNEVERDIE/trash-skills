---
name: git-workflow
description: Use Git day to day with small commits, safe branches, and calm recovery from mistakes.
---

# Git Workflow

## When to use

- Starting a new feature, fix, or experiment in a version-controlled project.
- Preparing changes to share with teammates or publish.
- Recovering from a wrong commit, a messy branch, or a merge conflict.
- Checking what changed before committing or pushing.

## Core habits

- Commit small, logical units. One commit, one idea, one clear message.
- Check status and diff before every commit. Never commit blind.
- Keep secrets, build output, and large binaries out of the repository.
- Pull before you push, and resolve conflicts on your branch, not on main.

## Workflow

### 1. Start clean

```bash
git status
git switch main
git pull
git switch -c feature/short-description
```

Use branch names that say the intent: `fix/login-redirect`,
`feature/export-csv`, `chore/update-deps`.

### 2. Work in small steps

- Make one coherent change, then review it:

```bash
git diff
git add path/to/file
git diff --staged
```

- Stage files deliberately instead of `git add .` when the tree is messy.
- Write the commit message in imperative mood, with a short summary first:

```text
Fix empty-cart total showing as NaN

Guard the sum when the cart has no items and add a regression test.
```

### 3. Keep the branch current

```bash
git fetch origin
git rebase origin/main   # or merge, following your team's convention
```

Rebase only your own unpublished branch. Once others depend on a branch,
prefer merging so history stays shared and stable.

### 4. Handle conflicts calmly

1. Run `git status` to list conflicted files.
2. Open each file, find the conflict markers, and decide the correct result.
3. Remove all markers, then test the merged code before continuing.
4. Stage the resolved files and continue the merge or rebase.
5. If it goes wrong, `git merge --abort` or `git rebase --abort` returns
   you to the state before you started.

### 5. Share the work

```bash
git push -u origin feature/short-description
```

Open a pull request with: what changed, why, how it was tested, and any
screenshots or notes a reviewer needs.

### 6. Recover from common mistakes

- Last commit message typo, not yet pushed: `git commit --amend`
- Forgot a file in the last commit, not yet pushed: stage it, then amend.
- Committed to the wrong branch, not yet pushed: note the commit hash,
  reset that branch back, then cherry-pick the commit onto the right branch.
- Need to undo a pushed commit: use `git revert <hash>` so history stays
  honest for everyone who already pulled it.
- Lost work: check `git reflog`; it records where branches pointed recently
  and can rescue commits that look deleted.

## Quality checks

- [ ] `git status` is clean or contains only what I intend to keep.
- [ ] Each commit message explains what and, when needed, why.
- [ ] No secrets, tokens, or generated files are in the diff.
- [ ] Tests pass on the branch before I ask for review.
- [ ] The branch is up to date with the target branch.

## Common pitfalls

- Force-pushing a shared branch and overwriting teammates' work.
- Giant commits that mix refactoring, features, and formatting.
- Committing on main directly when the team expects pull requests.
- Ignoring `.gitignore` and committing dependency folders or build output.
- Resolving conflicts by picking one side without reading both.
- Using `git reset --hard` before checking for uncommitted work to save.
- Rebasing a branch others have already pulled.
