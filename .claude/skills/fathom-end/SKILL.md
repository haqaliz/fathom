---
name: fathom-end
description: Use when finishing local work on a Fathom unit of work and you also want a completion note in Projects Brain. Triggers on "fathom-end", "fte", "fte experiment <slug>", "end full".
arguments: "type id"
---

# Fathom End (Full Track)

## Overview

Same cleanup as `fathom-end-fast`, plus a completion note via `fathom-report`.

**Invocation:** `fte <type> <id>`.

## Pipeline

**REQUIRED SUB-SKILL:** `fathom-end-fast`. Run Phase 0 → Phase 2. Base branch `master`.

### Phase 3 — Completion note

**REQUIRED SUB-SKILL:** `fathom-report`.

| `fte` arg | `fathom-report` arg |
|---|---|
| `experiment` | `experiment` |
| `task` / `chore` | `task` |
| `writeup` | `writeup` |

## Common mistakes

| Mistake | Fix |
|---|---|
| Running the report before cleanup | Phases 0–2 first |
| Cleaning up against anything but `master` | Fathom's base branch is `master` |
