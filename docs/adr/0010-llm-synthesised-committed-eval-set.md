# ADR-0010: LLM-synthesised eval set with ground-truth paths, committed to the repo

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The benchmark needs realistic questions with known answers at three difficulty levels.

## Decision
`eval/synthesize.py` asks `claude-opus-4-7` for 10 narrow, 10 branch and 10 cross-branch queries, giving it the full sitemap plus two sampled pages per top-level folder (seed 42, pages cut at 4,000 chars). Each query carries ground-truth `sources` used later by the judge. The 30 queries are committed in `eval/queries.jsonl` because regeneration is non-deterministic (CLAUDE.md says temp 0.4; the code passes no temperature since cc2a7a1 dropped it for Opus 4.7).

## Consequences
**Positive**
- Fixed, inspectable query set; reruns compare the same questions.
- Synthesis cost was $1.35 once (`eval/synth_meta.json`).

**Negative**
- The synthesiser saw the sitemap, and its own output defines ground truth; the README calls this "a leak" that plausibly favours the wiki arm.
- n = 10 per category, single run, single seed; no confidence intervals (README caveat).
- README's q17 example states a different ground truth and question wording than `eval/queries.jsonl` q17 (A-006).

## Alternatives considered
- A sitemap-blind synthesiser: proposed in the README as follow-up.
- Human-written queries: not evidenced.

## Evidence
- `eval/synthesize.py`, `eval/queries.jsonl`, `eval/synth_meta.json`
- `README.md` (Honest caveats; q17 example)
- Commit cc2a7a1 (temperature dropped)
