# Fathom

Fathom measures how much of an agent's behaviour a temporal-logic monitor can actually verify, as a function of which fields the trace schema records (approvals, timestamps, provenance, tool-call lineage). It holds a fixed MFOTL/LTL rule set constant and ablates the schema, field by field.

The bet: there is a minimal trace schema that makes common agent-safety properties decidable on replay, and most existing agent benchmarks sit below it.

Status: Day 0 (2026-12-09) — scaffolded, no experiments run yet.
