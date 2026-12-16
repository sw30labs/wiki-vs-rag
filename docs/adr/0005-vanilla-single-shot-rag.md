# ADR-0005: Vanilla single-shot RAG: header-aware chunks, OpenAI embeddings, exact FAISS top-5

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The RAG arm is the baseline the other arms are compared with.

## Decision
`rag/chunker.py` splits markdown on H1-H3 headers and falls back to an 800-token window with 150-token overlap (tiktoken `cl100k_base`), keeping a header chain for citations; files whose name starts with `_` are skipped (the same rule is applied by the sitemap, `list_children` and the QMD staging step). `rag/indexer.py` embeds with OpenAI `text-embedding-3-small` in batches of 96 into a FAISS `IndexFlatIP` over L2-normalised vectors (cosine). `rag/agent.py` embeds the query, takes the top 5 chunks and makes one Claude call that must cite source paths. All paths are stored relative to `corpus/`.

## Consequences
**Positive**
- Simple, easy-to-explain baseline; exact search is fine at 553 chunks.
- Citations by corpus-relative path let the judge and report work on paths uniformly.

**Negative**
- No reranker, hybrid BM25 or query expansion; the README says most of agentic RAG's remaining loss on hard queries "likely lives here" and that this is untested.
- Two embedding providers (OpenAI for vectors, Anthropic for answers) means two API keys.

## Alternatives considered
- Reranking or hybrid retrieval on the RAG side: named in the README as untested knobs, not adopted.
- Why this embedding model and index type were picked is not stated (A-012).

## Evidence
- `rag/chunker.py`, `rag/indexer.py`, `rag/agent.py`
- `rag/index/index_meta.json` (553 chunks, 89 files, dim 1536)
- `README.md` (Honest caveats: Implementation-specific)
