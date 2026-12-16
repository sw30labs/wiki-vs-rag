# ADR-0002: Make-driven phased pipeline with derived artefacts committed to git

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The experiment has slow and paid steps (embedding, query synthesis, 120 agent runs, 120 judge calls). The README puts a full run at about $9.76.

## Decision
Drive everything from a `Makefile` whose targets are guarded by their output files (`rag/index/index_meta.json`, `wiki/sitemap/sitemap_meta.json`, `qmd/index_meta.json`, `eval/queries.jsonl`, `runs/runs.jsonl`, `runs/judgments.jsonl`, `report/summary.json`), so `make <phase>` is idempotent. Commit all derived artefacts (FAISS index, chunks, sitemap, queries, runs, judgments, CSV, charts). CLAUDE.md states the reason: outputs are checked in "so partial reruns work". Each module also runs standalone with positional arguments. Each derived artefact lives under the module that produced it, and `make clean` knows those locations; `make reset` also deletes the query set; `make qmd-nuke` deletes `~/.cache/qmd`.

## Consequences
**Positive**
- Every number in the README can be recomputed from committed `runs/*.jsonl` with `report/aggregate.py` without spending money.
- Reviewers can read raw per-query records.

**Negative**
- Binary and large derived files live in git (`rag/index/index.faiss` is 3.4 MB; `runs/runs.jsonl` 218 KB).
- Make's file guards do not notice changed inputs (e.g. editing an agent does not invalidate `runs/runs.jsonl`); a rerun needs `make clean` or deleting the output by hand.
- `qmd-setup` is deliberately not part of `make all` (it installs a global npm package). Because `qmd/index_meta.json` is committed, Make will not rebuild the QMD collection on a new machine, and `make eval` then fails in `qmd/agent.py` ("`qmd` not on PATH") unless `make qmd-setup` was run and the collection built by hand (from reading the code, not run).

## Alternatives considered
- Ad-hoc scripts or a notebook: no evidence considered.
- Gitignoring derived outputs: rejected in effect; only `qmd/staging/`, `report/.cache/` and `_private/` are ignored.

## Evidence
- `Makefile`
- `CLAUDE.md` (Commands; Conventions)
- `.gitignore`
- Commit cc2a7a1 (removed `runs/judge.log` and `runs/run.log`)
