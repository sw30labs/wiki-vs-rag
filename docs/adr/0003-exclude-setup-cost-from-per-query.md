# ADR-0003: Measure per-query cost only; log one-time setup cost separately

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The brief, as the README describes it, is a steady-state comparison of day-to-day agent cost. Building an index, a sitemap or a QMD collection happens once.

## Decision
Indexers (`rag/indexer.py`, `wiki/sitemap.py`, `qmd/indexer.py`) run once and write their cost and timing to `*_meta.json`; per-query agents measure only the query-time calls. QMD's per-query `cost_usd` is Sonnet-only because retrieval is on-device; its model download and local compute are reported separately (setup footprint) and `qmd/indexer.py` runs a warm-up query during setup so model downloads do not land in the first measured query. CLAUDE.md calls this separation "load-bearing" and says not to fold setup cost into per-query numbers.

## Consequences
**Positive**
- Per-query figures compare like with like across arms.
- Setup cost is still reported (RAG index $0.0009, sitemap $0, QMD $0 plus local footprint).

**Negative**
- Arms with heavy setup (QMD's local models, RAG's embedding stack) look cheaper per query than their total cost of ownership; the README's "What the numbers don't measure" section covers this only qualitatively (ADR-0013).
- The committed `qmd/index_meta.json` has no `warmup_wall_seconds` field and records `gguf_models_bytes` 328,576,992 (about 0.33 GB) while README and Makefile say about 2 GB (A-005).

## Alternatives considered
- Amortising setup cost over the 30 queries: not evidenced.

## Evidence
- `CLAUDE.md` (Key design rules)
- `README.md` (Scope boundaries; Cost of running this experiment)
- `rag/indexer.py`, `wiki/sitemap.py`, `qmd/indexer.py`
- `qmd/index_meta.json`, `rag/index/index_meta.json`, `wiki/sitemap/sitemap_meta.json`
