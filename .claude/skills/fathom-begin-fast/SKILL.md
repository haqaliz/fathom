---
name: fathom-begin-fast
description: Use when starting work on a Fathom unit of work (an inline brief — no GitHub issues yet) and you want the fast path straight to an implementation plan. Triggers on "fathom-begin-fast", "ftbf", "ftbf experiment <slug>", "begin fast".
arguments: "type id"
---

# Fathom Begin (Fast Track)

## Overview

Turn one unit of research work into a run, with its result actually recorded. Fast
track: **isolate → gather → dig → design → plan → implement (TDD).** No
design-writeup deliverable (use `fathom-begin` / `ftb` when you need that).

**Two non-negotiables:** test-first, always, via `superpowers:test-driven-development`;
never report a result the code didn't actually produce.

**Invocation:** `ftbf <type> <id>` — e.g. `ftbf experiment first-pass`.

- `type` ∈ `experiment | task | writeup | chore`.
- `id` = a short descriptive slug — this repo has no GitHub issue tracker.
- Owner is `aliz`.

## Task source: inline brief only

This repo has no GitHub remote or issues yet. Always use the inline-brief path.

## Pipeline

### Phase 0 — Isolate in a worktree

**REQUIRED SUB-SKILL:** `fathom-worktrees`. Branch `<type>/<id>/aliz`, worktree dir
`.claude/worktrees/<type>-<id>`, created from local `master` (no remote configured yet).

### Phase 1 — Gather context

Save a raw dump of the brief to `docs/planning/_brief/<id>.md`.

### Phase 2 — Deep dig

- Read `CLAUDE.md`, `VISION.md`, and `docs/ROADMAP.md` first. Fathom is Day-0,
  greenfield research — these three files ARE the current state of the project.
- Honor `CLAUDE.md`'s grounding rule: every claim either cites one of its listed
  sources or is explicitly marked unverified. Never fabricate a statistic.
- Place the work against the Phase 0 / Phase 1 milestone table in `docs/ROADMAP.md`.

### Phase 3 — Experiment-design interview

**REQUIRED SUB-SKILL:** `prd-interview` (reused here for experiment design rather
than a product feature — see its Fathom-specific guardrail section).

### Phase 4 — Generate & self-critique the design doc

**REQUIRED SUB-SKILL:** `prd-generator`.

### ⛔ Review gate — STOP

### Phase 5 — Implementation plan

**REQUIRED SUB-SKILL:** `tech-plan`.

### Phase 6 — Implement (TDD)

**REQUIRED SUB-SKILL:** `superpowers:test-driven-development`.

- `uv run pytest` after each task.
- Commit per task on `<type>/<id>/aliz`.

## Artifact layout

```
docs/planning/
├── _brief/<id>.md
├── {slug}/prd.md
└── {slug}/{aspect}/plan_*.md
```

## Common mistakes

| Mistake | Fix |
|---|---|
| Working in the primary checkout | Create the Phase 0 worktree first |
| Branching from anything but `master` | Fathom's base branch is `master` |
| Treating a missing dependency as fatal | Install it (see `docs/ROADMAP.md` Phase 0), don't skip the experiment |
| Skipping the review gate | The design doc must be confirmed before `tech-plan` |
| Reporting a result the code didn't actually produce | Stop — run it first, or mark it explicitly as a projection |
