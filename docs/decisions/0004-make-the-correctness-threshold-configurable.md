---
title: Make the correctness threshold configurable
summary: The gate's skip threshold is a configuration value with a default of 90 percent, not a fixed constant.
status: active
updated: 2026-12-10
---

# Make the correctness threshold configurable

## Context

The gate (see [0003](0003-put-a-cheap-gate-model-in-front-of-the-mentor.md)) skips the mentor when a message is correct enough. Where to draw that line is a trade-off: a low threshold saves more money but lets more mistakes pass untaught, a high threshold teaches more but calls the mentor more often.

The right value is not known yet. It depends on the gate model, on how that model's scores are distributed, and on the user's level, which changes as they learn.

## Decision

The correctness threshold is a configuration value, expressed as a percentage. The default is 90: a message the gate rates at 90 percent correct or higher skips the mentor.

The threshold is read from configuration, not compiled in, so it can be changed without changing code.

## Alternatives considered

- Fixed threshold in code: rejected, tuning it during model experiments would mean a code change each time, and one value will not suit every gate model.
- No threshold, the gate answers only "correct" or "not correct": rejected, it hides how close a message was and leaves nothing to tune when the gate is too strict or too lenient.
- Threshold that adapts automatically to the user's history: rejected for now as premature. It needs stored history and a tuning method; a manual value is enough to start.

## Consequences

- Cost and teaching depth can be traded against each other by editing one value.
- Experiments can run the same messages at several thresholds and compare; results go in `research/`.
- The gate must return a numeric score, not only a verdict, so its output schema has to include one.
- A percentage from a language model is an estimate, not a measurement. What "90 percent correct" means has to be pinned down in the gate's rubric in `prompts/`, and the same number will behave differently across gate models. Changing the gate model means rechecking the threshold.
- Setting the threshold above 100 effectively disables the gate, which gives a simple "always call the mentor" mode.
