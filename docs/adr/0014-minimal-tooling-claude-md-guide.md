# ADR-0014: Minimal project tooling, with CLAUDE.md as the maintainer guide

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
This is a one-off experiment repo written with an AI coding assistant (all commits carry a Claude co-author trailer).

## Decision
There is no test suite, linter, type checker, virtualenv or lockfile; `requirements.txt` lists seven packages with `>=` floors only. Keys come from a gitignored `.env` (`.env.example` has empty `OPENAI_API_KEY` and `ANTHROPIC_API_KEY`). `CLAUDE.md` records the commands, architecture, design rules and conventions (including the QMD attribution rule added in 463886e) for future AI-assisted edits. `_private/` is gitignored and out of scope.

## Consequences
**Positive**
- Low overhead for an experiment.
- Design rules are written down, which made this retrospective possible.

**Negative**
- Unpinned dependencies make reruns drift; four open VulnOps PRs (#1 pin requirements, #2-#4 CVE bumps) are waiting on that decision (A-013).
- CLAUDE.md has drifted from the code in places (A-003, A-004, A-010) and nothing catches it.

## Alternatives considered
- Pinning via the VulnOps PRs: open, not merged.

## Evidence
- `CLAUDE.md`, `requirements.txt`, `.env.example`, `.gitignore`
- Commits f57a329, cc2a7a1, 81a2f49, 463886e (Co-Authored-By trailers)
- Open PRs #1-#4 on sw30labs/wiki-vs-rag (vulnops/* branches)
