---
title: Put a cheap gate model in front of the mentor
summary: A very cheap model scores each message first and the mentor model is called only when the score is below the threshold.
status: active
updated: 2026-12-10
---

# Put a cheap gate model in front of the mentor

## Context

The mentor call (corrected message, mistake list, grammar explanations) is the expensive and slow part of Fehlerfreund. Many messages will be correct or nearly correct, and that share grows as the user's German improves. Running the full mentor on those messages costs money and time and produces little to learn from.

The project follows the 80/20 principle: effort should go to the mistakes that teach the most, not to every message.

## Decision

Every message goes through two stages:

1. **Gate.** A very cheap model estimates how correct the message is.
2. **Mentor.** Called only when the gate's estimate is below the correctness threshold (see [0004](0004-make-the-correctness-threshold-configurable.md)). It returns the corrected message, the list of mistakes and the grammar explanation for each.

When the estimate is at or above the threshold, the mentor is skipped and the user gets a short reply that the message is correct.

The gate and the mentor are separate roles with separately configured models (see [0002](0002-use-openrouter-as-the-model-provider.md)).

## Alternatives considered

- Always call the mentor: rejected, it pays the full price for messages that need no teaching and makes the common case slow.
- One model that decides and corrects in a single call: rejected, the call still has to use a model good enough to teach, so nothing is saved on correct messages.
- Rule-based check (spell checker, grammar library) as the gate: rejected for now, such tools miss the case, word order and idiom mistakes a learner makes most. It could be revisited if the gate model proves unreliable.

## Consequences

- Correct messages cost a fraction of a mentor call and return quickly.
- Messages that need correction pay for two calls and wait for both.
- The gate can be wrong in two ways. A false pass tells the user a message is correct when it is not, and the mistake is never taught; this is the more harmful error for a learning tool. A false fail only costs one unnecessary mentor call.
- Gate accuracy therefore has to be measured, per model and per threshold. That work belongs in `research/`.
- What "correct" means for the gate (the scoring rubric) has to be defined in `prompts/`.
- A way to force the mentor for a single message, bypassing the gate, is worth having for cases where the user wants the full review regardless.
