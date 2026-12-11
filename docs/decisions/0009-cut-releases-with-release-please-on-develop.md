---
title: Cut releases with release-please on develop
summary: release-please keeps a release PR open against develop that writes the changelog, version and tag when merged; a workflow then opens the develop-to-main PR.
status: active
updated: 2026-12-10
---

# Cut releases with release-please on develop

## Context

The owner wants `CHANGELOG.md` and the version tags maintained automatically. Fehlerfreund is used only by its owner, so a release is a record in history, not a published package. Under [0008](0008-use-main-develop-and-feature-branches.md), only `develop` may merge into `main`.

## Decision

- release-please runs on pushes to `develop` and keeps one release PR open against `develop`. Merging it writes the changelog section, bumps the version and creates the `vX.Y.Z` tag and GitHub release.
- A workflow then opens the `develop` → `main` PR, which the owner merges with a merge commit. A gate allows that merge only when `develop` sits exactly on the latest release tag, so `main` never receives unreleased work.
- Versions are semantic, start at `0.1.0` and stay below 1.0 until the owner calls it stable.
- Only `feat`, `fix`, `perf` and breaking changes trigger a release. Other work is released by adding a `Release-As: X.Y.Z` footer to a PR description.
- release-please and the promote workflow use a fine-grained token (`RELEASE_TOKEN`), because PRs opened with the default `GITHUB_TOKEN` do not trigger the required checks.

Details: [ci-and-releases](../operations/ci-and-releases.md).

## Alternatives considered

- Release PR into `main`: needs an exception to the branching rule and a `main` → `develop` back-merge after every release.
- python-semantic-release: releases on every `feat`/`fix` merge, which means many tiny releases and a bot pushing to a protected branch.
- git-cliff with manual tags: choosing the version and tagging would stay manual.

## Consequences

- The owner decides when to release by merging one PR, then merges one more PR to promote the release.
- The tag is created on `develop` a moment before `main` contains it.
- Merging anything into `develop` between a release and its promotion blocks the promotion until another release is cut.
- A personal access token tied to the owner's account must be created and rotated before it expires.
- Publishing packages later can hook onto the release event without changing this flow.
