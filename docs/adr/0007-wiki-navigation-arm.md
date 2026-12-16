# ADR-0007: Wiki navigation arm: sitemap in the system prompt plus two read tools

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The wiki pattern being tested is "let the model see the map and open pages" instead of vector search.

## Decision
`wiki/agent.py` puts the whole precomputed sitemap (5,364 tokens) into the system prompt and exposes `read_page(path)` and `list_children(prefix)` in a loop capped at 8 turns, with a final no-tools turn if the cap is hit. `_read_page` rejects paths outside the corpus. Because the sitemap is in the system prompt it is billed on every turn; CLAUDE.md names this as the dominant cost driver and prompt caching as the natural optimisation.

## Consequences
**Positive**
- Traces are readable (which pages were opened), which the README counts as the wiki arm's advantage.
- Nothing to build beyond a sitemap parser.

**Negative**
- Most tokens per query (19,120 average) and highest cost ($0.064 per query).
- Prompt caching is not used, so the cost figure is an upper bound for this pattern.

## Alternatives considered
- Prompt caching: mentioned as a natural optimisation, not implemented.
- Hybrid routing (wiki picks a subtree, RAG retrieves inside it): listed as a next experiment.

## Evidence
- `wiki/agent.py`
- `wiki/sitemap/sitemap_meta.json`
- `CLAUDE.md` (Wiki pipeline details)
- `report/summary.json`
