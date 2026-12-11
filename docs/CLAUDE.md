---
title: Fehlerfreund documentation
summary: Index of the documentation tree. Start here to find which folder holds what.
---

# Fehlerfreund documentation

Fehlerfreund is a background LLM agent (Linux first, Windows second) that takes a German message the user is writing, returns the corrected version, lists each mistake and explains the grammar behind it. It follows the 80/20 principle: learning German from one's own mistakes in real messages. A cheap gate model scores the message first and skips the mentor model when the text is already above a configurable correctness threshold; all models are called through OpenRouter so cheap and expensive models can be compared.

## How to use this index

- Each folder below covers exactly one concern. Read the folder's `CLAUDE.md` first; it states what belongs there and lists every file with a one-line summary.
- Open a file only when its summary matches what you need. Do not read the whole tree.
- Every decision that shaped this project is recorded in `decisions/` as a numbered record. Check there before changing an established approach.

## Conventions

- Folder and file names are kebab-case. Decision records are `NNNN-short-title.md`.
- Every document starts with frontmatter: `title`, `summary`, `status` (draft, active, deprecated, superseded), `updated` (YYYY-MM-DD).
- The index sections between the `docs-index` markers are generated. Edit the text outside them; regenerate the rest with `build_index.py`.

<!-- docs-index:start -->

## Index

### [decisions/](decisions/CLAUDE.md)

Numbered decision records (ADRs). Why the project is the way it is, one decision per file.

- [Adopt a concern-based documentation structure](decisions/0001-adopt-documentation-structure.md) — Documentation is split into one folder per concern, each indexed by a CLAUDE.md, with decisions recorded as numbered records.
- [Use OpenRouter as the model provider](decisions/0002-use-openrouter-as-the-model-provider.md) — All model calls go through the OpenRouter API so cheap and expensive models can be swapped and compared by configuration.
- [Put a cheap gate model in front of the mentor](decisions/0003-put-a-cheap-gate-model-in-front-of-the-mentor.md) — A very cheap model scores each message first and the mentor model is called only when the score is below the threshold.
- [Make the correctness threshold configurable](decisions/0004-make-the-correctness-threshold-configurable.md) — The gate's skip threshold is a configuration value with a default of 90 percent, not a fixed constant.
- [Record usage and cost in a local SQLite database](decisions/0005-record-usage-and-cost-in-a-local-sqlite-database.md) — Every request and every model call is stored locally in SQLite with model, tokens, cost and latency, so spend and quality can be analysed later.
- [Check text only on an explicit hotkey](decisions/0006-check-text-only-on-an-explicit-hotkey.md) — Fehlerfreund reads text only when the user selects it and presses a hotkey; it never captures keystrokes, watches typing or writes into other windows.
- [Build the Linux UI as a standalone Quickshell config](decisions/0007-build-the-linux-ui-as-a-standalone-quickshell-config.md) — The toast and window are a standalone, on-demand Quickshell config calling the Python command, not a DMS plugin, to avoid depending on DMS.
- [Use main, develop and feature branches](decisions/0008-use-main-develop-and-feature-branches.md) — Feature branches squash-merge into develop and only develop merges into main, with a merge commit, so main always holds the latest release.
- [Cut releases with release-please on develop](decisions/0009-cut-releases-with-release-please-on-develop.md) — release-please keeps a release PR open against develop that writes the changelog, version and tag when merged; a workflow then opens the develop-to-main PR.
- [Version prompts as frozen folders with a draft](decisions/0010-version-prompts-as-frozen-folders-with-a-draft.md) — Prompts live in numbered folders frozen on release plus one free draft; every call stores the version label and a content fingerprint whose full text the database keeps.
- [Write lessons in German](decisions/0011-write-lessons-in-german.md) — Mistake titles, rules, lessons, examples and search terms are written in German, so the lessons are themselves German practice.
- [Show search terms instead of curated links](decisions/0012-show-search-terms-instead-of-curated-links.md) — Lessons offer German search terms to look up, not links; the curated link list is dropped and the result's links field stays empty.
- [Call OpenRouter with a small own client](decisions/0013-call-openrouter-with-a-small-own-client.md) — The pipeline calls OpenRouter's chat endpoint directly and validates answers with pydantic, instead of using an LLM framework, so raw responses, cost and cache fields stay fully visible.
- [Compare models and prompts with a built-in command](decisions/0014-compare-models-and-prompts-with-a-built-in-command.md) — fehlerfreund compare runs one message through several models or prompt versions with the real pipeline code and opens a side-by-side HTML report; promptfoo was rejected.

### [operations/](operations/CLAUDE.md)

How it is installed and run: systemd and Windows service setup, secrets, logs, cost monitoring.

- [CI gates and releases](operations/ci-and-releases.md) `[draft]` — GitHub Actions plan for when code exists: merge gates on develop and main, main/develop/feature branching, and release-please writing the changelog and tags.
- [Cost and usage KPIs](operations/cost-and-usage-kpis.md) `[draft]` — The KPIs worth tracking (spend, gate savings, cost per mistake, latency, errors) and SQL queries to compute them from the local database.

### [product/](product/CLAUDE.md)

What Fehlerfreund should do: correction output, teaching approach, requirements and roadmap.

- [Check flow and correction view](product/check-and-correction-view.md) `[draft]` — What the user does and sees: select text, press a hotkey, get a toast, open a floating window with red/green corrections and a mini-lesson per mistake.

### [prompts/](prompts/CLAUDE.md)

What each model is told: gate and mentor prompts, scoring rubric, output schemas.

- [Prompt versioning](prompts/prompt-versioning.md) `[draft]` — How gate and mentor prompts are stored, tuned in a draft, released as frozen numbered versions, fingerprinted, compared and traced in the database.

### [research/](research/CLAUDE.md)

What was tried and learned: model experiments, cost versus quality, gate accuracy.

- (empty)

### [system-design/](system-design/CLAUDE.md)

How it is built: background service, invocation, gate-to-mentor pipeline, OpenRouter client, configuration.

- [Check pipeline](system-design/check-pipeline.md) `[draft]` — The Python command behind a check: config and key, gate and mentor calls via a small OpenRouter client, versioned prompts, validation, errors and timeouts, and the compare command.
- [Linux desktop integration](system-design/linux-desktop-integration.md) `[draft]` — Hotkey, primary selection, on-demand Quickshell UI and Python check command on Hyprland, plus the JSON result contract between them.
- [Usage and cost tracking](system-design/usage-and-cost-tracking.md) `[draft]` — SQLite schema for requests, model calls and mistakes, and how the pipeline fills it from OpenRouter's usage data.

<!-- docs-index:end -->
