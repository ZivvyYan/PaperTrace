# PaperTrace

<p align="center">
  <img src="assets/readme/hero.svg" alt="PaperTrace research provenance workspace" width="100%" />
</p>

<p align="center"><strong>A local-first provenance workspace for research numbers.</strong><br />Connect every number in a paper to the evidence that produced it.</p>

<p align="center">
  <img src="https://img.shields.io/badge/local--first-12233f?style=flat-square" alt="local first" />
  <img src="https://img.shields.io/badge/offline--ready-1f9d8b?style=flat-square" alt="offline ready" />
  <img src="https://img.shields.io/badge/export-CSV%20%7C%20JSON%20%7C%20XLSX-ff7a67?style=flat-square" alt="export formats" />
</p>

PaperTrace reads LaTeX tables, prose claims, CSV, JSON, JSONL and configuration files. It builds an evidence graph and turns uncertain matches into a reviewable issue list.

The product principle is simple. Every number should have a path back to its source, every calculation should be reproducible, and every uncertain match should remain visibly uncertain.

## Product view

<p align="center">
  <img src="assets/readme/dashboard.svg" alt="PaperTrace dashboard preview" width="100%" />
</p>

The workspace keeps the important questions visible at a glance. Reviewers can see evidence coverage, open items and the reason each row needs attention.

## Why PaperTrace

Research results are often split across a manuscript, a results folder, a recovery log and several configuration files. A paper may contain the final percentage while the experiment directory contains only a partial count, a different checkpoint or an unrecorded dataset variant.

PaperTrace makes those boundaries explicit. It never silently repairs a manuscript.

## Evidence lineage

<p align="center">
  <img src="assets/readme/lineage.svg" alt="PaperTrace evidence lineage graph" width="100%" />
</p>

Each value can be followed from its source file through a run and metric to the claim in the manuscript. Hashes, configuration references and formulas remain part of the same chain.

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

PaperTrace separates confirmed matches, computed values, partial evidence, leads and unresolved records.

## Review workflow

<p align="center">
  <img src="assets/readme/workflow.svg" alt="PaperTrace review workflow" width="100%" />
</p>

1. Parse the paper and experiment records into normalized metrics.
2. Group candidates by model, dataset, configuration, checkpoint and seed.
3. Match headerless records one-to-one and preserve ties as ambiguity.
4. Recompute formulas and use precision-aware count constraints.
5. Verify configuration hashes and static script references when available.
6. Draw the source-to-claim lineage graph.
7. Export only what the evidence supports and label everything else for review.

## Exports

<p align="center">
  <img src="assets/readme/exports.svg" alt="PaperTrace export formats" width="100%" />
</p>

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

## Privacy and safety

PaperTrace is local-first. The release package contains only the application, visual assets and generic documentation. It does not contain papers, experiment outputs, server names, account identifiers or credentials.

Server access is read-only by default. Keep connection details in a local `PaperTrace.local.json` file and never commit secrets. The application skips common caches, model weights and credential-like files during a scan.

## Project layout

```text
core/       parsing, matching, consistency and reports
desktop/    Electron shell and read-only scanner
ui/         offline interface, review table and lineage graph
tools/      standalone build scripts
assets/     product visuals and README diagrams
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
