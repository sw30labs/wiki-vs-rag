# ADR-0006: Add an agentic RAG arm to separate retrieval substrate from turn budget

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The first result compared single-shot RAG with a multi-turn wiki agent. Commit cc2a7a1 says that headline "confounded the two" axes.

## Decision
`rag_agentic/agent.py` reuses the RAG FAISS index (no extra setup cost) inside a tool loop of at most 8 turns with `retrieve(query, k)` (k capped at 10) and `read_full_page(path)` (with the same path-traversal guard as the wiki agent). On hitting the cap it makes one final no-tools call that counts toward usage and sets `hit_turn_cap`. The README reframes the finding: "the real axis is single-shot vs. agentic, not wiki vs. RAG".

## Consequences
**Positive**
- The benchmark can now say agentic RAG matches wiki navigation quality (4.77 vs 4.69) at about 45% of its cost.
- No new index to build or maintain.

**Negative**
- Higher latency (13.7 s average, the slowest arm).
- Embedding calls happen per `retrieve` and are added to cost.

## Alternatives considered
- An agentic QMD arm: listed in the README as a next experiment, not built.

## Evidence
- `rag_agentic/agent.py`
- Commit cc2a7a1
- `README.md` (Headline numbers; What to do with this)
- `report/summary.json` (overall)
