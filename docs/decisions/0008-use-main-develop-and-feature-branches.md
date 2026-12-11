---
title: Use main, develop and feature branches
summary: Feature branches squash-merge into develop and only develop merges into main, with a merge commit, so main always holds the latest release.
status: active
updated: 2026-12-10
---

# Use main, develop and feature branches

## Context

CI gates and automatic releases are planned for when the code exists (see [ci-and-releases](../operations/ci-and-releases.md)). They need a fixed branching model. Fehlerfreund is developed and used by one person.

## Decision

- Work happens on feature branches, which are squash-merged into `develop`. The PR title must follow Conventional Commits, because it becomes the commit message the changelog is built from.
- Only `develop` is merged into `main`, always with a merge commit and never squashed, so individual changelog entries stay visible.
- Both branches are protected by rulesets: a PR is required, the `ci-ok` check must pass, there are no force pushes, and nobody can bypass. A CI job rejects PRs into `main` from any branch other than `develop`.
- `develop` is the repository's default branch.

## Alternatives considered

- Trunk-based (features straight into `main`): simpler for one person, but the owner wants a separate integration branch and a `main` that only moves on release.
- Full git-flow with release and hotfix branches: too much ceremony for a single-user tool.

## Consequences

- `main` always equals the latest release. `develop` holds integrated but unreleased work.
- Each release needs a `develop` → `main` merge. A workflow opens that PR automatically.
- Urgent fixes take the same path as everything else.
- Only PR titles, not every commit, have to follow Conventional Commits.
