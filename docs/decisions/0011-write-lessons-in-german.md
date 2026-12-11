---
title: Write lessons in German
summary: Mistake titles, rules, lessons, examples and search terms are written in German, so the lessons are themselves German practice.
status: active
updated: 2026-12-10
---

# Write lessons in German

## Context

The mentor explains each mistake with a title, a short rule, a longer lesson, examples and search terms. The language was left open by the desktop design, whose sample used English.

## Decision

All lesson text is in German. Category keys stay English internally for counting, and are shown with German labels.

## Alternatives considered

- English explanations: easier for a beginner, but the owner wants German, so reading the lesson is practice too.

## Consequences

- Prompts ask for German output; error messages shown in the UI are German as well.
- If a lesson is too hard to follow, that is a prompt tweak, not a design change.
