---
title: Compare models and prompts with a built-in command
summary: fehlerfreund compare runs one message through several models or prompt versions with the real pipeline code and opens a side-by-side HTML report; promptfoo was rejected.
status: active
updated: 2026-12-10
---

# Compare models and prompts with a built-in command

## Context

The owner wants to see how different models, and different prompt versions, answer the same message, and to judge by reading. Everyday checks cover small tweaks; choosing a model needs a direct comparison.

## Decision

`fehlerfreund compare` takes one message (argument, stdin, or a past check by id), runs it for each listed model and prompt version through the same pipeline code as a check, stores the calls as an experiment, and opens an HTML report with one column per combination: diff, German lessons, cost, tokens, cache hits and latency.

Details: [check-pipeline](../system-design/check-pipeline.md#the-compare-command).

## Alternatives considered

- promptfoo: ready-made model grid and viewer, but it renders the prompts separately (they would drift), adds a Node dependency, shows neither the diff nor the lessons as the owner sees them, cannot re-run a past check, and keeps its results outside the database.
- Judging from everyday use only: each version sees different messages, so models and versions are never compared on the same text.

## Consequences

- One more command and an HTML template to build.
- Experiments are in the same database, marked so the KPIs can leave them out.
- A set of test messages can be added later without redesign.
