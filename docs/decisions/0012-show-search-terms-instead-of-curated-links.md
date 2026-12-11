---
title: Show search terms instead of curated links
summary: Lessons offer German search terms to look up, not links; the curated link list is dropped and the result's links field stays empty.
status: active
updated: 2026-12-10
---

# Show search terms instead of curated links

## Context

The desktop design planned links from a curated list of grammar pages, because a model must not invent URLs. Building and keying that list is real work.

## Decision

No links. Each mistake carries German search terms; clicking one opens a web search. The result keeps its `links` field, always empty, so the result contract and the UI stay unchanged.

## Alternatives considered

- Curated link list chosen by the mentor: more direct, but a list to build and maintain, and the owner says search terms are enough.
- Links written by the model: rejected outright; models invent URLs.

## Consequences

- No link list to maintain, nothing that can rot.
- A curated list can still be added later by filling `links`, without changing the UI.
