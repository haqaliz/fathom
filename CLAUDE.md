# Fathom — agent orientation

Day 0 research scaffold (2026-12-09). No experiments run yet. Standalone repo; do not import Belay code (reading its trace corpora is fine).

## Research question

For a fixed temporal-logic rule set (MFOTL/LTL) used to verify agent traces, how do detection recall and benign false-positive rate change as a function of which fields the trace schema records (approvals, timestamps, provenance, tool-call lineage)? Is there a minimal trace schema that makes common agent-safety properties decidable on replay?

## Constraints

- Rule set is frozen before ablation; only the schema varies.
- Replay verdicts must be compared with inline/online enforcement on the same live runs.
- Adaptive attacker (trace-line injection / provenance spoofing) is part of the evaluation, not an extra.
- Belay is a read-only data source at most.

## Tech direction

Plain Python >=3.11 via uv, `src/` layout, pytest. No exotic dependencies; add one only when an experiment needs it (MonPoly is an external binary, not a Python dep).

## Layout

- `src/fathom/` — package (placeholder)
- `tests/` — pytest
- `docs/ROADMAP.md` — phases and "done when"
- `VISION.md` — the bet, non-goals

## Quick facts for grounding (do not fabricate beyond these)

- arXiv 2610.09793: field-ablation trace schema (~12 fields); MonPoly MFOTL replayed on AgentDojo/STAC/R-Judge; 5 generic rules catch ~70% of attacks, fire on 29.3% of benign runs; one inserted line defeats naive provenance checks on 94-99% of flagged runs, fixed by binding provenance to the originating lookup.
- arXiv 2608.14590: survey; RG10 = no benchmark jointly measures coverage, overhead and safe completion; RG9 = the verifier itself is an attack surface.
- Existing agent benchmarks rarely record approvals and never record timestamps.
- Also cited, details not summarised here: arXiv 2607.02599, 2610.19818, 2609.18128.

These claims come from search-summary-level research, not full-paper reads — re-verify before citing in anything public.

If you need a stat that isn't here, say it's unverified.
