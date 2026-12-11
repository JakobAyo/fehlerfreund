---
title: Call OpenRouter with a small own client
summary: The pipeline calls OpenRouter's chat endpoint directly and validates answers with pydantic, instead of using an LLM framework, so raw responses, cost and cache fields stay fully visible.
status: active
updated: 2026-12-10
---

# Call OpenRouter with a small own client

## Context

What the owner tunes and measures is the raw prompt and the raw response: token counts, cache reads and writes, cost, provider. Every call goes to one endpoint ([0002](0002-use-openrouter-as-the-model-provider.md)).

## Decision

A small client makes one HTTP call per model call to OpenRouter's chat-completions endpoint, with its own timeout and retry, keeps the raw response, and validates the answer against pydantic output models. Checks and the compare command use the same code.

Details: [check-pipeline](../system-design/check-pipeline.md).

## Alternatives considered

- pydantic-ai (or a similar framework): structured output and retries built in, but it puts a layer between the code and OpenRouter's usage and cache fields, and adds framework churn.

## Consequences

- About a hundred lines of retry and validation code to own and test.
- Nothing hides what was sent and received; the database gets the raw response.
