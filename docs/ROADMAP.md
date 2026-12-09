# Roadmap

Status: Day 0 (2026-12-09): scaffolded, no experiments run yet.

| Phase | Milestone | Done when |
|---|---|---|
| 0 | Environment | `uv sync` and `pytest` pass; MonPoly (or an LTL checker) runs on a toy trace |
| 0 | Corpus chosen | A live agent corpus (new or Belay-style) is identified, with a documented path and size |
| 0 | Schema defined | ~12-field schema (per arXiv 2610.09793) written down, each field individually droppable |
| 0 | Rule set frozen | Fixed MFOTL/LTL rules committed and not edited after this point |
| 1 | Ablation runs | Each one-field-dropped replay produces verdicts for the whole corpus |
| 1 | Recall / FP curves | Detection recall and benign FP rate plotted vs. fields kept |
| 1 | Adaptive attacker | Provenance-spoofing line injection run per schema variant; robustness reported |
| 1 | Replay vs inline | Replay verdicts compared with inline enforcement on the same live runs |
