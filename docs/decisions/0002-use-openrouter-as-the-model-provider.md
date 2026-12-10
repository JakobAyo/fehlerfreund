---
title: Use OpenRouter as the model provider
summary: All model calls go through the OpenRouter API so cheap and expensive models can be swapped and compared by configuration.
status: active
updated: 2026-12-10
---

# Use OpenRouter as the model provider

## Context

Fehlerfreund's running cost and teaching quality both depend on which models it calls. Which model gives good corrections and explanations at a low price is not known in advance; it has to be found by experiment. That requires trying several models, cheap and expensive, from different vendors, without rewriting the client each time.

The pipeline also uses two models with very different requirements: a very cheap gate and a more capable mentor (see [0003](0003-put-a-cheap-gate-model-in-front-of-the-mentor.md)).

## Decision

Model calls go through the OpenRouter API. OpenRouter is the main provider, not necessarily the only one the project will ever support.

The model for each role (gate, mentor) is a configuration value holding an OpenRouter model identifier. Changing a model is a configuration change, not a code change.

## Alternatives considered

- Direct API of a single vendor: rejected, it limits experiments to that vendor's models and makes cross-vendor price and quality comparison impossible.
- Direct APIs of several vendors: rejected, each needs its own key, client code, billing and error handling, which is effort spent on plumbing instead of on the learning tool.
- Local models only: rejected as the main path, because quality of German grammar explanations and hardware needs are uncertain. It stays possible later as an additional provider.

## Consequences

- One API key and one bill cover every model under test.
- Cost per call is reported in one format, which makes the cost versus quality comparisons in `research/` straightforward.
- The service depends on OpenRouter being reachable; an outage there stops all corrections. It also needs network access, so there is no offline mode.
- Every message sent for correction passes through OpenRouter and the underlying model vendor. Private messages leave the machine.
- Model identifiers, prices and availability on OpenRouter change over time, so configured models may need updating.
- The OpenRouter client should be isolated behind a small interface so that a second provider can be added without touching the pipeline.
