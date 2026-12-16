# ADR-0011: Absolute 1-5 LLM judge instead of pairwise A/B

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The original judge compared two answers at a time. With more than two arms, pairwise judging grows as N squared.

## Decision
Since cc2a7a1, `eval/judge.py` scores each (query, agent) answer on its own with `claude-opus-4-7`: relevance, completeness and groundedness, each 1-5, against the ground-truth source text (cut at 6,000 chars). The judge's docstring says absolute scoring "eliminates A/B ordering bias and scales to >2 agents". A judge reply that is not valid JSON is printed and skipped; `report/aggregate.py` handles missing scores. Head-to-head tallies are derived later from absolute scores (ADR-0013).

## Consequences
**Positive**
- One judge call per answer (120 for 4 arms x 30 queries; $5.26).
- Adding an arm adds 30 calls, not a new set of pairings.

**Negative**
- Claude judging Claude; the README lists intra-family bias as a caveat.
- CLAUDE.md still describes randomised A/B ordering with `random.Random(7)` and `a_agent`/`b_agent` de-blinding, which no longer exists in the code (A-003); it also says one parse failure per query is tolerated, while the code skips any number without retry (A-010).
- Why Opus was picked as judge is not written down (A-007).

## Alternatives considered
- Pairwise A/B judging: used in f57a329, replaced in cc2a7a1.
- A second judge from another model family or a human subset: README says not included.

## Evidence
- `eval/judge.py`
- Commit cc2a7a1 message
- `runs/judge_meta.json` (120 scored, 0 parse failures)
- `CLAUDE.md` (Key design rules) — stale text
