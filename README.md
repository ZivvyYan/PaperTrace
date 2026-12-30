# PaperTrace

<p align="center">
  <img src="assets/readme/brand-lockup.svg" alt="PaperTrace logo" width="680" />
</p>

<p align="center"><strong>A local-first provenance workspace for research numbers.</strong><br />Connect every number in a paper to the evidence that produced it.</p>

<p align="center">
  <img src="https://img.shields.io/badge/local--first-12233f?style=flat-square" alt="local first" />
  <img src="https://img.shields.io/badge/offline--ready-1f9d8b?style=flat-square" alt="offline ready" />
  <img src="https://img.shields.io/badge/export-CSV%20%7C%20JSON%20%7C%20XLSX-ff7a67?style=flat-square" alt="export formats" />
</p>

## The workspace

This is a real PaperTrace screen running with the bundled example project. The screenshot shows the manuscript table, source inspector, seed results and the computed value in one view.

<p align="center">
  <img src="assets/screenshots/home.png" alt="PaperTrace manuscript review screen with source inspector" width="100%" />
</p>

Research results are often split across a manuscript, a results folder, a recovery log and several configuration files. PaperTrace keeps those pieces connected while leaving uncertain matches visible.

## Review issues at a glance

<p align="center">
  <img src="assets/screenshots/issues.png" alt="PaperTrace issue list with review reasons" width="100%" />
</p>

Every issue has a reason, a paper location and a next action. The right panel keeps the selected value, candidate source and mismatch details together.

## Follow the evidence

<p align="center">
  <img src="assets/screenshots/lineage.png" alt="PaperTrace evidence lineage graph" width="100%" />
</p>

The lineage view connects seeds, recomputed metrics, paper cells and related claims. Solid edges represent calculated or confirmed links. Dashed edges remain reviewable hypotheses.

## Bring a project in safely

<p align="center">
  <img src="assets/screenshots/import.png" alt="PaperTrace import project dialog" width="49%" />
  <img src="assets/screenshots/source-picker.png" alt="PaperTrace experiment source picker" width="49%" />
</p>

PaperTrace accepts a manuscript, an experiment directory or a saved binding file. The import screen is local-first and does not require LaTeX commands or network uploads.

## Inspect experiment records

<p align="center">
  <img src="assets/screenshots/records.png" alt="PaperTrace experiment records screen" width="100%" />
</p>

The records view makes model, dataset, metric, commit and source path searchable. Selecting a record shows the original line and the paper value it supports.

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

PaperTrace separates confirmed matches, computed values, partial evidence, leads and unresolved records. It does not silently repair a manuscript.

## Review workflow

<img src="assets/readme/workflow.svg" alt="PaperTrace review workflow" width="100%" />

1. Parse the paper and experiment records into normalized metrics.
2. Group candidates by model, dataset, configuration, checkpoint and seed.
3. Match headerless records one-to-one and preserve ties as ambiguity.
4. Recompute formulas and use precision-aware count constraints.
5. Verify configuration hashes and static script references when available.
6. Draw the source-to-claim lineage graph.
7. Export only what the evidence supports and label everything else for review.

## Exports

<img src="assets/readme/exports.svg" alt="PaperTrace export formats" width="100%" />

| Format | Best for |
| --- | --- |
| CSV | Spreadsheets, scripts and databases |
| JSON | Automation and downstream tooling |
| Markdown | Code review and research discussion |
| Excel | Filtering, assigning reviewers and tracking status |
| Offline HTML | Browsing evidence paths and the lineage graph without network access |

## Quick start

```powershell
npm install
node tools/build.mjs
```

Open `PaperTrace.html` in a browser. Add a manuscript folder and an experiment-results folder, then start a scan. The interface works offline and keeps source files on the local machine.

For a read-only server scan, use an SSH alias and a project directory. The scanner copies a local snapshot of the files it needs and does not write to the server.

## Privacy and safety

The release package contains only the application, generic visual assets and documentation. It does not contain papers, experiment outputs, server names, account identifiers or credentials.

Server access is read-only by default. Keep connection details in a local `PaperTrace.local.json` file and never commit secrets. The application skips common caches, model weights and credential-like files during a scan.

## Project layout

```text
core/       parsing, matching, consistency and reports
desktop/    Electron shell and read-only scanner
ui/         offline interface, review table and lineage graph
tools/      standalone build scripts
assets/     product visuals, screenshots and README diagrams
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
