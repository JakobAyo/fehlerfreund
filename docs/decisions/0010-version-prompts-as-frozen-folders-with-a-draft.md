---
title: Version prompts as frozen folders with a draft
summary: Prompts live in numbered folders frozen on release plus one free draft; every call stores the version label and a content fingerprint whose full text the database keeps.
status: active
updated: 2026-12-10
---

# Version prompts as frozen folders with a draft

## Context

The owner will tune the gate and mentor prompts (system and user prompt) over and over, first with one cheap model, then across models. They judge quality by reading results, so each result must be traceable to the exact prompt that produced it, older versions must be easy to see and compare, and tuning must not need code changes.

## Decision

- Each role has a `draft/` folder, edited freely, and numbered folders `v1/`, `v2/`, … for released versions. A version is `system.md`, `user.md` and `settings.toml`.
- `fehlerfreund prompts release <role>` copies the draft to the next number and records its fingerprint (a hash over the three files) in `versions.lock`. A released version whose files no longer match is refused.
- Every model call stores the version label and the fingerprint. The database keeps the full text of each fingerprint, so draft tweaks are traceable too.
- The config names the version in use per role.

Details: [prompt-versioning](../prompts/prompt-versioning.md).

## Alternatives considered

- Git history only, version = content hash: no copies and real diffs, but old versions sit in commits rather than as files, which makes comparing and switching back awkward for the owner.
- One file with a hand-bumped number: a forgotten bump puts two texts under one number.

## Consequences

- Versions have readable names and sit side by side; `compare --prompts v3,draft` works on names.
- Labels can't lie: a changed release is refused, and a draft is always recorded with its fingerprint.
- Released versions duplicate small text files.
- Prompt changes still go through git and the normal branch flow when committed.
