# ADR-0012: Hardcoded prices, provider-reported usage as cost truth, and a $10 run budget

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
Cost per query is a headline metric, so every arm must compute it the same way.

## Decision
Prices are constants at the top of each file that computes cost (Sonnet $3/$15 per 1M in/out, Opus $15/$75, embeddings $0.02, QMD retrieval $0). Anthropic's `usage.input_tokens`/`output_tokens` are the ground truth for cost; tiktoken is used only to measure corpus and sitemap size. `eval/run.py` stops after a query once accumulated spend exceeds `BUDGET_USD = 10.0`. CLAUDE.md says to update all price sites together.

## Consequences
**Positive**
- Costs are reproducible from logged token counts.
- A runaway eval run is capped.

**Negative**
- Price changes need edits in several files; nothing enforces consistency.
- The budget covers only `eval/run.py`; synthesis (~$1.35) and judging (~$5.26) are outside it, and the check runs after all four arms of a query, so spend can overshoot (A-008).
- README says `make all` costs about $8 while its own cost table totals about $9.76 (A-009).

## Alternatives considered
- A shared pricing module or a live pricing API: not evidenced.

## Evidence
- `rag/agent.py`, `rag_agentic/agent.py`, `wiki/agent.py`, `qmd/agent.py`, `eval/synthesize.py`, `eval/judge.py`, `rag/indexer.py` (constants)
- `eval/run.py` (BUDGET_USD)
- `CLAUDE.md` (Key design rules)
- `README.md` (Cost of running this experiment; Reproduction)
