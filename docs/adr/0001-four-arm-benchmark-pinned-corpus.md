# ADR-0001: Four-arm retrieval benchmark over a commit-pinned wiki corpus

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The repo exists to answer one question with reproducible numbers: what does a day-to-day question cost, and how good is the answer, when an agent reaches the sw30labs organisation wiki through different retrieval patterns. The README calls itself "the reproducible source for those numbers".

## Decision
Benchmark four agent patterns against one corpus, one query set and one judge: single-shot RAG (`rag/`), agentic RAG (`rag_agentic/`), wiki navigation (`wiki/`) and QMD local hybrid retrieval (`qmd/`). The corpus is `github.com/sw30labs/.github.wiki`, recorded in the tree as a gitlink `corpus` pinned at commit `c130a3b` (89 markdown files, about 45K tokens per `rag/index/index_meta.json` and `qmd/index_meta.json`). The repo started with two arms (wiki vs RAG, f57a329), added agentic RAG (cc2a7a1) and then QMD (81a2f49).

## Consequences
**Positive**
- Every arm sees exactly the same corpus snapshot, so differences come from retrieval shape, not content drift.
- Adding an arm is a new module plus one block in `eval/run.py`; the history shows this happened twice.

**Negative**
- The tree has a `corpus` gitlink but no `.gitmodules` file, so a fresh `git clone` (as the README's Reproduction section says) cannot populate `corpus/` with `git submodule update`. A reproducer has to clone the wiki at `c130a3b` by hand (A-001).
- Results are specific to a small, well-structured corpus; the README's "Honest caveats" section says so.

## Alternatives considered
- Two arms only (wiki vs RAG): the initial design; the README of cc2a7a1 says that headline confounded retrieval substrate with turn budget, which led to ADR-0006.
- Copying the wiki content into the repo instead of a gitlink: no evidence it was considered (why a gitlink was chosen is inferred, A-002).

## Evidence
- `README.md` (TL;DR, corpus bullet, Reproduction, Repo layout)
- `CLAUDE.md` (What this repo is)
- `git ls-tree HEAD corpus` -> `160000 commit c130a3bde883cb79b918c379862954d3bf00a31f`; no `.gitmodules` in the tree
- Commits f57a329, cc2a7a1, 81a2f49
