# ADR-0004: Identical answer model and settings across all arms

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
For retrieval to be the only variable, the answering step must be the same everywhere.

## Decision
All four arms answer with `claude-sonnet-4-6`, temperature 0, `max_tokens=700`. The two single-shot arms (`rag/agent.py`, `qmd/agent.py`) share a verbatim SYSTEM prompt and constants; `qmd/agent.py` says "VERBATIM from rag/agent.py — do not drift". The agentic arms (`wiki/agent.py`, `rag_agentic/agent.py`) share the model constants but have their own tool-use prompts. Constants live at the top of each agent file rather than in a shared module.

## Consequences
**Positive**
- Quality and cost differences are attributable to retrieval and turn budget.
- Each agent file is self-contained and readable on its own.

**Negative**
- Keeping copies in sync is manual; nothing checks it.
- Results are tied to one model family; the README lists "Single model family" as a caveat.

## Alternatives considered
- A shared config module: not evidenced.

## Evidence
- `rag/agent.py`, `qmd/agent.py` (module docstring and SYSTEM)
- `rag_agentic/agent.py`, `wiki/agent.py`
- `CLAUDE.md` (Key design rules)
- Commit 81a2f49 message ("same SYSTEM prompt, same Sonnet constants, only retrieval differs")
