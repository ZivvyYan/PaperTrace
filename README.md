# PaperTrace

> A local-first provenance workspace for research numbers.

PaperTrace connects the numbers in a paper with the experiment records that produced them. It reads LaTeX tables, prose claims, CSV, JSON, JSONL and configuration files, then builds an evidence graph and a reviewable issue list.

The goal is simple. Every number should have a path back to its source, every calculation should be reproducible, and every uncertain match should remain visibly uncertain.

## Why PaperTrace

Research results are often split across a manuscript, a results folder, a recovery log and several configuration files. A paper may contain the final percentage while the experiment directory contains only a partial count, a different checkpoint or an unrecorded dataset variant.

PaperTrace makes those boundaries explicit.

```text
paper.tex ───────┐
                 ├─ parse ─┐
results/ ────────┤         ├─ match ── verify ── export
configs/ ────────┘         │
run logs ───────────────────┘

                 evidence graph
        source → configuration → run → metric → paper claim
```

## What it checks

- Table values and prose claims
- Model, dataset, resolution, checkpoint and seed identity
- Configuration files with SHA-256 digests
- Headerless vectors and repeated runs
- Macro averages, gains, percentage points and pooled counts
- Rounded percentages and feasible integer count ranges
- Recovery histories and abnormal samples
- Role allocation tables with duplicate outcomes
- Missing links that need an additional record or a human decision

PaperTrace does not silently repair a manuscript. It separates confirmed matches, computed values, partial evidence, leads and unresolved records.

## Exports

| Format | Best for |
| --- | --- |
| CSV | Spreadsheets, scripts and databases |
| JSON | Automation and downstream tooling |
| Markdown | Code review and research discussion |
| Excel | Filtering, assigning reviewers and tracking status |
| Offline HTML | Browsing evidence paths and the lineage graph without network access |

The Excel workbook contains a review list, detailed evidence rows and an open-sources sheet. Formula cells make the recomputed value and gap visible when a reviewer enters a numerator and denominator.

## Quick start

```powershell
npm install
node tools/build.mjs
```

Open `PaperTrace.html` in a browser. Add a manuscript folder and an experiment-results folder, then start a scan. The interface works offline and keeps the source files on the local machine.

For a read-only server scan, use an SSH alias and a project directory. The scanner copies a local snapshot of the files it needs and does not write to the server.

## Evidence model

PaperTrace uses structural evidence before numerical similarity.

1. Parse the paper and experiment records into normalized metrics.
2. Group candidates by model, dataset, configuration, checkpoint and seed.
3. Match headerless records one-to-one and preserve ties as ambiguity.
4. Recompute formulas and use precision-aware count constraints.
5. Verify configuration hashes and static script references when available.
6. Draw the source-to-claim lineage graph.
7. Export only what the evidence supports and label everything else for review.

This design makes the tool useful when the data is incomplete. A missing experiment setting becomes a visible gap instead of an invented match.

## Privacy and safety

PaperTrace is local-first. The release package contains only the application and generic documentation. It does not contain papers, experiment outputs, server names, account identifiers or credentials.

Server access is read-only by default. Keep connection details in a local `PaperTrace.local.json` file and never commit secrets. The application skips common caches, model weights and credential-like files during a scan.

## Project layout

```text
core/       parsing, matching, consistency and reports
desktop/    Electron shell and read-only scanner
ui/         offline interface, review table and lineage graph
tools/      standalone build scripts
tests/      core, UI and desktop regression tests
```

## Development checks

```powershell
node --test tests/*.test.mjs
node tests/ui.mjs
node tests/lineage-ui.mjs
node tools/build.mjs
```

## Current limits

When the manuscript contains only a rounded aggregate and the experiment directory has no matching configuration or sample ledger, PaperTrace can report candidates and feasible ranges only. It will not claim that the paper is wrong from a rounded value alone.

The Windows build is currently unsigned. Windows may show an unknown-publisher warning on first launch.

## License

This repository is prepared for local research use. Add the project license before a public release.
