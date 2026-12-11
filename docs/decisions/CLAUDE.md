---
title: Decisions
summary: Numbered decision records (ADRs). Why the project is the way it is, one decision per file.
---

# Decisions

Every non-trivial choice that shaped this project gets one record here. Records are append-only. A changed decision gets a new record that supersedes the old one; the old record stays, with its status set to `superseded`.

## What belongs here

- Architecture and technology choices, and the alternatives that were rejected.
- Process and convention decisions (branching model, review rules, release cadence).
- Anything a future reader might otherwise undo because they do not know why it was done.

## What does not belong here

- Descriptions of how the system works today. Those go in the concern folder they belong to, and the record links to them.
- Task lists, meeting notes, or status updates.

## How to add a record

Use the helper, which picks the next number and writes valid frontmatter:

```bash
python3 ~/.claude/skills/docs-architect/scripts/new_doc.py --docs-root docs --adr --title "Use PostgreSQL for primary storage"
```

Or copy this template into `NNNN-short-title.md` by hand:

```markdown
---
title: Short imperative title
summary: One line stating the decision and its main reason.
status: active
updated: YYYY-MM-DD
---

# Short imperative title

## Context

What situation or problem forced a choice. Constraints that mattered.

## Decision

What was decided, stated plainly.

## Alternatives considered

- Option A: why it was rejected.
- Option B: why it was rejected.

## Consequences

What becomes easier, what becomes harder, what must be revisited later.
```

Status meanings for records: `draft` = proposed and not yet agreed, `active` = accepted and in force, `deprecated` = no longer applies and nothing replaced it, `superseded` = replaced by a newer record (name it in the body).

<!-- docs-index:start -->

## Contents

- [Adopt a concern-based documentation structure](0001-adopt-documentation-structure.md) — Documentation is split into one folder per concern, each indexed by a CLAUDE.md, with decisions recorded as numbered records.
- [Use OpenRouter as the model provider](0002-use-openrouter-as-the-model-provider.md) — All model calls go through the OpenRouter API so cheap and expensive models can be swapped and compared by configuration.
- [Put a cheap gate model in front of the mentor](0003-put-a-cheap-gate-model-in-front-of-the-mentor.md) — A very cheap model scores each message first and the mentor model is called only when the score is below the threshold.
- [Make the correctness threshold configurable](0004-make-the-correctness-threshold-configurable.md) — The gate's skip threshold is a configuration value with a default of 90 percent, not a fixed constant.
- [Record usage and cost in a local SQLite database](0005-record-usage-and-cost-in-a-local-sqlite-database.md) — Every request and every model call is stored locally in SQLite with model, tokens, cost and latency, so spend and quality can be analysed later.
- [Check text only on an explicit hotkey](0006-check-text-only-on-an-explicit-hotkey.md) — Fehlerfreund reads text only when the user selects it and presses a hotkey; it never captures keystrokes, watches typing or writes into other windows.
- [Build the Linux UI as a standalone Quickshell config](0007-build-the-linux-ui-as-a-standalone-quickshell-config.md) — The toast and window are a standalone, on-demand Quickshell config calling the Python command, not a DMS plugin, to avoid depending on DMS.
- [Use main, develop and feature branches](0008-use-main-develop-and-feature-branches.md) — Feature branches squash-merge into develop and only develop merges into main, with a merge commit, so main always holds the latest release.
- [Cut releases with release-please on develop](0009-cut-releases-with-release-please-on-develop.md) — release-please keeps a release PR open against develop that writes the changelog, version and tag when merged; a workflow then opens the develop-to-main PR.
- [Version prompts as frozen folders with a draft](0010-version-prompts-as-frozen-folders-with-a-draft.md) — Prompts live in numbered folders frozen on release plus one free draft; every call stores the version label and a content fingerprint whose full text the database keeps.
- [Write lessons in German](0011-write-lessons-in-german.md) — Mistake titles, rules, lessons, examples and search terms are written in German, so the lessons are themselves German practice.
- [Show search terms instead of curated links](0012-show-search-terms-instead-of-curated-links.md) — Lessons offer German search terms to look up, not links; the curated link list is dropped and the result's links field stays empty.
- [Call OpenRouter with a small own client](0013-call-openrouter-with-a-small-own-client.md) — The pipeline calls OpenRouter's chat endpoint directly and validates answers with pydantic, instead of using an LLM framework, so raw responses, cost and cache fields stay fully visible.
- [Compare models and prompts with a built-in command](0014-compare-models-and-prompts-with-a-built-in-command.md) — fehlerfreund compare runs one message through several models or prompt versions with the real pipeline code and opens a side-by-side HTML report; promptfoo was rejected.

<!-- docs-index:end -->
