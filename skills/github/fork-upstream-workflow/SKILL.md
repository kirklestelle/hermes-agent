---
name: fork-upstream-workflow
description: "Use when maintaining a personal fork of an upstream GitHub repo and you need clean diffs, safe updates, and a repeatable branch/PR workflow for local customizations."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [GitHub, fork, upstream, branches, updates, diffing, workflow]
    related_skills: [github-repo-management, github-pr-workflow, hermes-agent]
---

# Fork + Upstream Workflow

## Overview

Use this workflow when you want to customize an actively changing upstream repository without losing track of your changes during updates.

The key idea is simple:
- `upstream` = the official repo you pull updates from
- `origin` = your personal fork that you can push to
- `main` = a clean integration branch that tracks upstream closely
- feature branches = where your actual local changes live

This gives you a stable, reviewable diff surface. Instead of comparing a stash against a moving target, you compare committed branches against `upstream/main` or a draft PR on your fork.

## When to Use

Use this skill when:
- you keep local modifications in a repo that updates often
- `git stash` and `hermes update` conflicts are getting hard to reason about
- you want a clean answer to "what changed upstream vs what changed locally?"
- you want GitHub's PR UI as a durable diff/review surface
- you need a safer workflow than editing directly on `main`

Do not use this as your main workflow when:
- the repo is truly one-off and you do not care about preserving history
- you only need a temporary 5-minute experiment and are happy to throw it away

## Mental Model

Think of the remotes and branches like this:

```text
upstream/main   = official source of truth
origin/main     = your fork's copy of upstream/main
origin/feature  = your branch with local work
```

Healthy workflow:
1. sync `main` from `upstream/main`
2. create a feature branch from `main`
3. commit local changes on that branch
4. push the branch to your fork
5. open a draft PR if you want a permanent diff/review page
6. rebase or merge from `upstream/main` when upstream changes

## Setup for an Existing Checkout

These steps assume you already cloned the upstream repo and currently have only one remote.

### Step 1: Confirm your current remote

```bash
git remote -v
git branch --show-current
```

If `origin` currently points at the official repo, that is normal for a plain clone.

### Step 2: Create your fork on GitHub

You have two safe options:

Option A: fork in the GitHub web UI.

Option B: fork with GitHub CLI without relying on automatic remote rewriting:

```bash
OWNER_REPO=$(git remote get-url origin | sed -E 's|.*github\.com[:/]||; s|\.git$||')
gh api -X POST "repos/$OWNER_REPO/forks"
```

GitHub may take a few seconds to create the fork.

### Step 3: Point your local checkout at both remotes

Replace `YOUR_GITHUB_USER` and `REPO_NAME` as needed.

```bash
git remote rename origin upstream
git remote add origin https://github.com/YOUR_GITHUB_USER/REPO_NAME.git
git fetch origin upstream
```

For Hermes Agent specifically, that usually becomes:

```bash
git remote rename origin upstream
git remote add origin https://github.com/YOUR_GITHUB_USER/hermes-agent.git
git fetch origin upstream
```

### Step 4: Make local `main` track your fork

```bash
git checkout main
git branch --set-upstream-to=origin/main main
```

If your fork's `main` does not exist yet, push it once:

```bash
git push -u origin main
```

### Step 5: Verify the shape

```bash
git remote -v
git branch -vv
```

Expected result:
- `upstream` points to the official repo
- `origin` points to your fork
- local `main` tracks `origin/main`

## Daily Workflow

### Keep `main` clean

Do not make feature edits directly on `main`.

Instead:

```bash
git checkout main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

That keeps your fork's `main` aligned with upstream.

### Start a feature branch

```bash
git checkout -b kirk/vision-model-disclosure main
```

### Commit early

```bash
git add model_tools.py tools/vision_tools.py
git commit -m "feat: disclose vision model during processing"
```

### Push the branch

```bash
git push -u origin kirk/vision-model-disclosure
```

### Optional but recommended: open a draft PR

```bash
gh pr create --repo YOUR_GITHUB_USER/REPO_NAME --base main --head kirk/vision-model-disclosure --draft --fill
```

A draft PR gives you:
- a permanent diff page
- file-by-file review UI
- commit history attached to the change
- a stable place to compare upstream updates later

## Standard Diff Checks

Once your work is committed on a branch, these become the standard checks.

### What did I change relative to upstream?

```bash
git fetch upstream
git diff upstream/main...HEAD
git diff --stat upstream/main...HEAD
```

### Which commits are mine?

```bash
git log --oneline upstream/main..HEAD
```

### Which files overlap with upstream churn?

```bash
git diff --name-only upstream/main...HEAD
```

### What changed after I rebased or rewrote commits?

```bash
git range-diff upstream/main...OLD_BRANCH upstream/main...NEW_BRANCH
```

### GitHub UI diff

If the branch is pushed to your fork, the draft PR becomes the easiest human-readable diff surface.

## Updating Safely When Upstream Moves

If your work is already committed on a feature branch:

```bash
git checkout main
git fetch upstream
git merge --ff-only upstream/main
git push origin main

git checkout your-feature-branch
git rebase main
```

If you prefer merge commits instead of rebases:

```bash
git checkout your-feature-branch
git merge main
```

Rebase usually gives the cleanest diff for personal customization branches.

## If Your Changes Are Still in a Stash

A stash is better than losing work, but it is a poor long-term review surface.

Convert it into a branch as soon as possible:

```bash
git stash list
git stash branch rescue/local-customizations stash@{0}
```

That creates a real branch, restores the stashed changes there, and makes them commitable.

After that:
1. clean up the branch
2. commit the work
3. push it to your fork
4. compare it against `upstream/main`

## Suggested Hermes-Agent Workflow

For a Hermes checkout with local customizations, the recommended pattern is:

1. keep `main` close to upstream
2. put every local tweak on a named branch
3. open a draft PR on your fork for each durable tweak
4. before `hermes update`, make sure your working tree is clean
5. after upstream updates, rebase your customization branch on top of fresh `main`
6. never rely on a long-lived stash as the only record of local work

If you regularly run `hermes update` inside a development checkout, committed branches are dramatically easier to recover and review than updater-created stashes.

## Common Pitfalls

1. Editing directly on `main`
   - This makes updates and conflict review much harder.

2. Using a stash as the only copy of important work
   - Stashes are fine for short interruptions, not for durable local customizations.

3. Forgetting which remote is writable
   - `origin` should usually be your fork. `upstream` should usually be the official repo.

4. Letting `main` drift away from upstream
   - A dirty or custom `main` defeats the point of the workflow.

5. Waiting too long to commit
   - Uncommitted work is harder to diff, push, review, and recover.

## Verification Checklist

- [ ] `git remote -v` shows both `origin` and `upstream`
- [ ] `origin` points to your fork
- [ ] `upstream` points to the official repo
- [ ] local `main` is clean and tracks `origin/main`
- [ ] active feature work lives on a non-`main` branch
- [ ] local changes are committed, not only stashed
- [ ] `git diff upstream/main...HEAD` cleanly shows your customization delta
- [ ] optional draft PR exists for long-lived work
