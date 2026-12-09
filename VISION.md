# Vision

**The bet:** a small, identifiable set of trace fields (approvals, timestamps, provenance, tool-call lineage) is what separates temporal monitors that catch agent attacks without drowning in false positives from monitors that cannot be evaluated fairly at all.

## Why now

- Agent benchmarks rarely record approvals and never record timestamps, so temporal monitors cannot be fairly evaluated on them. A recent survey names the gap: no benchmark jointly measures coverage, overhead and safe completion (RG10), and the verifier itself is an attack surface (RG9) (arXiv 2608.14590).
- Prior work replaying MonPoly MFOTL on AgentDojo/STAC/R-Judge found 5 generic rules catch ~70% of attacks but fire on 29.3% of benign runs; one inserted trace line defeats naive provenance checks on 94-99% of flagged runs, fixed by binding provenance to the originating lookup (arXiv 2610.09793).

Search-summary-level; re-verify before citing publicly.

## Why tractable

`~/dev/at/belay` already does agent-trace replay and verification (C1-C9 capability ladder, `invariant-test-mutation-shape` detector, "corrupt successes" eval work). Fathom's experiment is designed to run on Belay-style trace corpora, but stays a standalone repo: read-only dependency at most, no code coupling.

## Non-goals

- Not a new monitor or logic; rules are fixed, the schema varies.
- Not a general agent benchmark.
- Not a product. No packaging, licensing or community files until there are results.

## Mantra

Fix the rules, vary the record.
