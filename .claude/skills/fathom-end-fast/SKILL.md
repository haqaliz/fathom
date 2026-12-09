---
name: fathom-end-fast
description: Use when finishing local work on a Fathom unit of work and you want to clean up without generating a completion note. Triggers on "fathom-end-fast", "ftef", "ftef experiment <slug>", "end fast".
arguments: "type id"
---

# Fathom End (Fast Track)

## Overview

Closes out local state after work is done: **master → remove worktree → delete
branch.** No remote yet, so no push or PR step — add one back if/when this repo
gets a GitHub remote. No report (use `fathom-end` / `fte` for that).

**Invocation:** `ftef <type> <id>`.

Fathom's base branch is **`master`**.

## Pipeline

### Phase 0 — Safety check

- Worktree clean: `git -C <worktree> status --porcelain` empty.
- If the branch isn't merged anywhere (no remote, so "merged" means you've decided
  the work is captured), don't force-delete without explicit confirmation.

### Phase 1 — Back to main

```bash
PRIMARY=$(git worktree list | head -1 | awk '{print $1}')
git -C "$PRIMARY" checkout master
```

### Phase 2 — Remove worktree, delete branch

```bash
git -C "$PRIMARY" worktree remove ".claude/worktrees/<type>-<id>"
git -C "$PRIMARY" branch -d "<type>/<id>/aliz"
```

### Phase 3 — Release (NOT APPLICABLE)

Fathom is a personal research repo, not a shipped product — there is no release
machinery and none is planned. This phase stays empty unless the project's output
becomes a paper or writeup worth publishing externally; write the rules then, not now.

## Common mistakes

| Mistake | Fix |
|---|---|
| Checking out / pulling against a remote | None configured yet — purely local |
| Forcing branch delete | Only after explicit user OK |
| Looking for release steps | Deferred indefinitely — this isn't a shipped product |
