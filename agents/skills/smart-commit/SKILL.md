---
name: smart-commit
description: Split working-tree changes into small logical commits and generate emoji-prefixed imperative messages per commit. Use when ready to commit and you want reviewable history, not one giant diff.
argument-hint: "[optional scope or context]"
allowed-tools:
  - Read
  - Bash
  - Glob
  - Grep
---

# Smart Commit

Analyze **all** relevant changes (not only what is already staged), group them into **small, easy-to-follow commits**, then stage and commit **one group at a time** with a clear message each.

Context: $ARGUMENTS

## When to split

Prefer **multiple commits** when any of these apply:

- Unrelated concerns (e.g. schema/migration vs API vs UI vs docs).
- Different change types (feat vs fix vs chore) in the same working tree.
- Large diff or many files touching different features.
- Generated or mechanical changes mixed with hand-written logic (split generated vs manual).
- Tests: either **with** the code they cover in the same commit, or a **dedicated** `test:` commit if the test batch is large and standalone—never one blob that mixes unrelated tests.

Keep **one commit** only when the change is truly atomic (single bug, single typo, single small tweak).

## Protocol

**Step 1 -- Gather context.**

- `git status` and `git diff` (unstaged + staged). If something is already staged, note it, but still reason from the **full** diff unless the user asked to commit only staged files.
- `git diff --stat` for a file-level overview.
- `git branch --show-current` for branch name / issue keys.
- `git log --oneline -8` for recent commit style.

**Step 2 -- Propose commit groups.**

Order groups so each commit leaves the repo in a sensible state (dependencies first):

1. Config / env examples / tooling-only (`chore`, `ci`, `deps`).
2. Database schema, migrations, generated Drizzle/meta (often `chore` or `feat` depending on product change).
3. Shared types, schemas, lib/services used by callers.
4. API routes, server actions, auth.
5. UI components and pages.
6. Tests aligned with the code in the same commit when possible.
7. Docs-only last **or** first if they describe setup required before code—use judgment.

Name each group with a **one-line intent** (what a reviewer should understand from that commit alone).

If the user insisted on “only what’s staged,” respect that and split **within** the staged set using `git restore --staged <paths>` to unstage, then re-stage per group.

**Step 3 -- Classify and write one message per group.**

For each group, pick the primary type:

| Emoji | Type | When |
|-------|------|------|
| feat | New feature or capability |
| fix | Bug fix |
| refactor | Code restructuring, no behavior change |
| style | UI, formatting, whitespace |
| perf | Performance improvement |
| test | Adding or updating tests |
| deps | Dependency changes |
| security | Security fix or hardening |
| docs | Documentation only |
| chore | Config, tooling, build |
| ci | CI/CD, deployment |
| arch | Architectural change |
| remove | Deleting code or files |

Format (per commit):

```
<emoji> <scope>: <subject>

- <detail 1>
- <detail 2>
```

Rules:

- Imperative mood ("add", not "added" or "adds").
- Subject line <= 72 characters.
- Scope = affected module or area (optional but preferred).
- Body bullets only when they add clarity.
- Extract issue key from branch name if present (e.g. `ABC-123`).
- Match the style of recent commits in the repo.

**Step 4 -- Commit in order.**

For **each** group in sequence:

1. Stage **only** that group’s paths (`git add` specific files or `git add -p` when a file mixes unrelated edits and splitting is worth it).
2. `git diff --cached` sanity check.
3. Commit with the message for that group.
4. Repeat until the intended working tree is clean (or until only out-of-scope changes remain—say so).

## Output to the user

Before committing, briefly list the planned commits (emoji + subject) in order. If you merge groups because they are inseparable, say why in one line.
