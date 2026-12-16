# ADR-0009: QMD arm through the `qmd` CLI over a staged copy of the corpus

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
After a suggestion credited in commit 81a2f49, the author added tobi/qmd, a local BM25 + embedding + reranker search CLI, as a fourth arm.

## Decision
`qmd/indexer.py` copies `corpus/**/*.md` (minus `_`-prefixed files) into a gitignored `qmd/staging/` because QMD's collection primitives cannot express the skip rule, replaces any existing `wiki-vs-rag` collection, runs `qmd embed` and a warm-up query, and records timings and cache size. `qmd/agent.py` shells out to `qmd query <q> -c wiki-vs-rag -n 5 --json`, tolerates both list and `{results: [...]}` shapes and several field-name variants, normalises paths back to corpus-relative form, and makes one Claude call with the same prompt as RAG. `make qmd-setup` (Bun + `npm install -g @tobilu/qmd`) is kept out of `make all`. Commit 463886e and CLAUDE.md fix how QMD's origin is attributed (Tobi Lütke building it in the open; the phrase "kind of like AI grep" is not his and must not be attributed to him).

## Consequences
**Positive**
- No embedding API; cheapest arm ($0.0052 per query, 922 tokens).
- Schema-tolerant parsing keeps the arm working across QMD versions.

**Negative**
- Adds Bun, a global npm package and local GGUF models to the stack; the QMD cache is shared system state outside the repo.
- QMD returns reranked snippets, not full chunks; the README traces its collapse on branch and cross-branch queries (2.83 and 3.37) to this, and says the experiment does not separate snippet shape from retriever quality.
- Latency reflects an M-series Mac.

## Alternatives considered
- Using QMD's MCP server in an agentic loop: listed as a next experiment.
- Returning full chunks from QMD: listed as a next experiment.

## Evidence
- `qmd/indexer.py`, `qmd/agent.py`, `qmd/index_meta.json`
- `Makefile` (qmd-setup, qmd-index, qmd-nuke, clean)
- Commits 81a2f49, 463886e
- `CLAUDE.md` (QMD pipeline details; Conventions)
