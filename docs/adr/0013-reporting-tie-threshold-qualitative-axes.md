# ADR-0013: Reporting: fixed tie threshold and author-scored qualitative axes

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
Raw per-query scores need to be turned into head-to-head tallies, and the author wanted to show trade-offs the benchmark does not measure.

## Decision
`report/aggregate.py` joins runs and judgments on (id, agent), writes `results.csv` and `summary.json`, counts head-to-head wins per pair with ties defined as |Δquality| < 0.17 ("≈0.5 on any one axis; matches original setting"), computes pairwise token and cost ratios, and draws five PNGs. Two of them (tradeoff radar, qualitative heatmap) combine three measured axes, min-max normalised across arms, with three hard-coded, author-scored 0-1 axes: operational simplicity, human-readable surface and update velocity.

## Consequences
**Positive**
- Every README table can be regenerated from committed runs.
- Readers see the non-measured trade-offs explicitly, labelled as author-scored.

**Negative**
- The qualitative scores are opinions in code (`QUALITATIVE_SCORES`) and visually share a chart with measured data (A-011).
- Some text is stale: the radar subtitle says "across the three agents" and CLAUDE.md says three PNGs, while there are four agents and five PNGs (A-004).

## Alternatives considered
- Statistical tests or bootstrapped intervals: README says none were done.

## Evidence
- `report/aggregate.py`
- `report/summary.json`, `report/results.csv`, `report/*.png`
- `README.md` (Tradeoff shape; Honest caveats)
- Commit cc2a7a1
