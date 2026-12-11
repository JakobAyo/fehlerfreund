---
title: CI gates and releases
summary: GitHub Actions plan for when code exists: merge gates on develop and main, main/develop/feature branching, and release-please writing the changelog and tags.
status: draft
updated: 2026-12-10
---

# CI gates and releases

Decisions behind it: [0008 main/develop branching](../decisions/0008-use-main-develop-and-feature-branches.md), [0009 release-please on develop](../decisions/0009-cut-releases-with-release-please-on-develop.md).

## Intent

This is a plan for the CI to build **once the code exists**, not for the current docs-only repository. It has two jobs:

1. **Gates.** No change reaches `develop` or `main` unless the checks pass.
2. **Releases without manual work.** `CHANGELOG.md`, the version number and the git tag are produced automatically from the merged pull requests.

Fehlerfreund is used by one person, the owner, on their own machine. A release is a bookmark in history and a readable changelog, not something others install. Nothing is published to PyPI, the AUR or any other package index.

## Goals

- Every PR into `develop` and into `main` runs the same checks, and a failing check blocks the merge.
- The changelog and the version tag are written by a bot. The owner only decides *when* to release, by merging one PR.
- The branching rule is enforced by GitHub, not by memory: features go into `develop`, and only `develop` goes into `main`.
- CI never calls OpenRouter and never needs the API key.

## Non-goals

- Publishing packages (PyPI, AUR, Windows installer). It can be added later, triggered by the release, without changing this design.
- A Windows runner. It is added when the Windows UI exists.
- Testing model quality in CI. That is research, run by hand (see `docs/research/`).
- Hotfix or long-lived release branches. Every fix goes through `develop`.
- A version matrix of Python versions. One version, the one Arch ships, is enough for a single user.

## Anti-goals

- CI that costs money or leaks secrets on a public repository (live model calls, API key in workflows that run on PRs).
- Flaky gates. A check that sometimes fails for no reason gets bypassed and stops being a gate.
- A bot pushing directly to `main` or `develop`.

## Constraints

- **The repository is public** on GitHub (`JakobAyo/fehlerfreund`). Actions minutes are free; secrets must never be exposed to PR workflows.
- **What the code will be** (from [linux-desktop-integration](../system-design/linux-desktop-integration.md)): a Python command (gate and mentor pipeline, OpenRouter client, SQLite, the JSON result contract), a standalone Quickshell config in QML, and a launcher shell script.
- **Docs are validated today** only by the owner's local docs-architect scripts in `~/.claude/skills/docs-architect/scripts/`, which CI cannot reach.
- **The owner works alone.** GitHub does not let you approve your own PR, so required reviews are off. The checks are the gate.
- **PRs and pushes made with the default `GITHUB_TOKEN` do not trigger other workflows.** A release PR or a `develop` → `main` PR opened with it would never get its required checks and could never be merged. The bots need their own token (see "Token").

## Approaches considered

### Release tooling

| Approach | Trade-off | Outcome |
|---|---|---|
| **release-please (release PR)** | Bot keeps a release PR open; merging it writes the changelog and tags. One extra merge per release, but the owner controls when. | **Chosen** |
| python-semantic-release | Every `feat:`/`fix:` merge is released at once. Many tiny releases; the bot must push to a protected branch. | Rejected |
| git-cliff, owner tags by hand | Simplest setup, but choosing the version and tagging stay manual. | Rejected |

### Where the release PR targets, given main/develop branching

| Approach | Trade-off | Outcome |
|---|---|---|
| **Release PR into `develop`**, then `develop` → `main` | The "only `develop` into `main`" rule holds strictly; no back-merge. The tag exists a moment before `main` contains it. | **Chosen** |
| Release PR into `main`, then back-merge `main` → `develop` | Three merges per release and an exception to the branching rule for the release-please branch. | Rejected |

## Branching and merging

```
feature/*  ──squash──►  develop  ──merge commit──►  main
                          ▲
release-please PR ──squash┘
```

| Into | Allowed source | Merge method | Why |
|---|---|---|---|
| `develop` | any branch except `main` | **squash only** | The PR title becomes the single commit message, so only the title must follow Conventional Commits. Commits inside a branch can be written freely. |
| `main` | `develop` only | **merge commit only** | Keeps each `feat:`/`fix:` commit from `develop` visible. A squash would merge many changelog entries into one. |

Branch names for features are free; `feat/…`, `fix/…`, `docs/…` are suggested, not enforced.

`main` collects one merge commit per promotion that `develop` does not have. That is harmless: `main` never has file changes of its own, so the next `develop` → `main` merge cannot conflict. It does mean GitHub always considers `develop` "behind" `main`, so `main` must **not** require branches to be up to date before merging. Otherwise every promotion after the first would be blocked, and updating `develop` from `main` is exactly the back-merge this design avoids.

Repository setting: **default commit message for squash merging = "Pull request title and description"**. Without it, a single-commit PR uses the commit's message instead of the PR title, and footers such as `Release-As:` in the description would be lost.

## Gates

Every PR into `develop` or `main` runs the jobs below. One final job, **`ci-ok`**, depends on all of them and is the only required status check. That way jobs can be added, renamed or skipped by path without editing branch protection, and a skipped job never leaves a required check pending forever.

| Job | Runs on | What it checks |
|---|---|---|
| `pr-title` | PRs into `develop` | Title follows Conventional Commits (`feat:`, `fix:`, `perf:`, `docs:`, `chore:`, `refactor:`, `test:`, `ci:`; `!` for breaking). |
| `source-branch` | PRs into `main` | The source branch is `develop` **of this repository** (head repo equals base repo, so a fork's branch named `develop` is rejected). Fails otherwise. |
| `release-tagged` | PRs into `main` | The PR's head commit is exactly the commit of the latest `vX.Y.Z` tag. It runs again whenever `develop` moves, so drift after a release fails the check. |
| `python-lint` | Python changed | `ruff check` and `ruff format --check`. |
| `python-types` | Python changed | Type checker over the package. |
| `python-tests` | Python changed | `pytest`. Includes the contract tests below. |
| `qml-lint` | QML changed | `qmllint` over the Quickshell config. |
| `shell-lint` | Shell changed | `shellcheck` over the launcher and any scripts. |
| `docs` | `docs/` changed | Frontmatter is valid and every `CLAUDE.md` index is in sync. |
| `ci-ok` | always (`if: always()`) | Checks each dependency's result explicitly and passes only if every job above succeeded or was skipped. Without `if: always()` it would itself be skipped when a job fails, and GitHub counts a skipped required check as passing. |

The `docs` job can be switched on before any code exists, since the docs are already there.

### Tests without OpenRouter

- **Contract tests.** The JSON printed by `fehlerfreund check --json` is the interface the UI depends on ([result contract, schema version 1](../system-design/linux-desktop-integration.md#result-contract-schema-version-1)). Tests validate the output against a JSON Schema for version 1 and check the segment rules: `same` + `del` texts rebuild `original`, `same` + `ins` texts rebuild `corrected`. A change that breaks the schema fails CI until the schema version is bumped, and that change is a breaking change (`feat!:`).
- **Recorded model responses.** The OpenRouter client is tested against stored responses (fixtures in the repo), never the live API. This covers gate-skips-mentor, gate-calls-mentor, `--force`, malformed model output, HTTP errors, and that usage and cost land in SQLite correctly.
- **No secrets in CI.** No workflow that runs on a PR has access to the API key. Live checks of model quality stay in hand-run research.

## Release flow

1. Feature PRs are squash-merged into `develop` with Conventional Commit titles.
2. After each push to `develop`, the **release-please** workflow updates one open PR against `develop`, titled like `chore(develop): release 0.4.0`. It contains the new `CHANGELOG.md` section and the version bump.
3. When the owner wants a release, they merge that PR (squash). release-please then creates the tag `v0.4.0` and a GitHub release with the same notes.
4. A **promote** workflow, triggered when release-please reports a release was created, opens a PR from `develop` to `main` titled `release: v0.4.0`. It runs the gates like any other PR.
5. The owner merges it with a merge commit. `main` now equals the released state.

`main` therefore always holds the latest release. `develop` holds the latest integrated work.

### Drift between release and promotion

The promotion PR merges the branch `develop`, not the tag. If anything is merged into `develop` after the release PR and before the promotion PR, `develop` no longer sits on the tag and the `release-tagged` gate fails (owner's choice: strict). To recover, cut another release: merge the new release PR, or, if the drift contains only hidden types (`docs`, `chore`, …), force one with a `Release-As:` footer. The promote PR's check then passes again on the new tag. A `develop` → `main` PR opened by hand without a release fails the same way.

### Versioning

- Semantic versioning, starting at `0.1.0` and staying below `1.0.0` until the owner calls it stable.
- While below 1.0: `fix:` bumps the patch, `feat:` bumps the patch too, and breaking changes bump the minor (release-please's `bump-patch-for-minor-pre-major` and `bump-minor-pre-major`). This keeps 0.x numbers moving slowly.
- Only `feat`, `fix`, `perf` and breaking changes appear in the changelog and trigger a release PR. `docs`, `chore`, `ci`, `test` and `refactor` are hidden and, on their own, produce no release.
- To release anyway (for example after a run of refactors), put a `Release-As: X.Y.Z` footer in the PR description of a PR into `develop`. release-please then opens a release PR for that version.
- The first release is `0.1.0`, forced the same way with `Release-As: 0.1.0`.
- Until the Python package exists, release-please uses release type `simple` with the version in `version.txt`. When `pyproject.toml` lands, it switches to release type `python`, so the version lives in `pyproject.toml` and `fehlerfreund --version` reports it. release-please updates it in the release PR.

### Token

release-please and the promote workflow open PRs that must trigger the gate workflows. They authenticate with a **fine-grained personal access token**, limited to this repository with *Contents: read/write*, *Pull requests: read/write* and *Issues: read/write* (release-please manages its `autorelease: pending` / `autorelease: tagged` labels through the Issues API). It is stored as the repository secret `RELEASE_TOKEN` and is used only in workflows triggered by pushes to `develop`, never in PR workflows. (A GitHub App would avoid a token tied to the owner's account, but is more setup than a one-person repo needs.)

## Branch protection

Set with repository rulesets, one for each branch:

| Rule | `develop` | `main` |
|---|---|---|
| Require a pull request | yes, 0 approvals | yes, 0 approvals |
| Required status check | `ci-ok` | `ci-ok` |
| Require branch up to date before merge | yes | **no** (see "Branching and merging") |
| Allowed merge methods | squash | merge commit |
| Block force pushes and deletion | yes | yes |
| Bypass | nobody | nobody |

The repository default branch is `develop`, so new PRs target it by default.

## Rollout

The CI grows with the code instead of being built all at once:

1. **When `main` and `develop` are first pushed:** rulesets, the `docs`, `pr-title`, `source-branch` and `ci-ok` jobs, and release-please with the promote workflow. The first release, `0.1.0`, is cut with a `Release-As: 0.1.0` footer, since docs-only changes don't trigger a release on their own.
2. **When the Python package lands:** `python-lint`, `python-types`, `python-tests`, and the version in `pyproject.toml`.
3. **When the Quickshell config and launcher land:** `qml-lint`, `shell-lint`.
4. **When the Windows UI lands:** a Windows runner for the Python jobs.

## Left to the builder

- Workflow file layout under `.github/workflows/`, job names other than `ci-ok`, and how path filtering is done.
- **Python tooling** (owner's choice not yet made; suggested): `uv` to install and run, `ruff`, `pyright` or `mypy`, `pytest`. Pin versions in `pyproject.toml`.
- **The docs checker in CI:** copy `validate_docs.py`, `build_index.py` and `docs_common.py` into the repository (for example `scripts/docs/`), or run equivalent checks. The local hook in `.claude/settings.json` can keep using the copies in `~/.claude/skills/`.
- **QML linting:** `qmllint` needs the Quickshell type information to avoid false errors on `import Quickshell`. That probably means running the job in an `archlinux` container with `quickshell` installed. If it can't be made reliable, the job stays off rather than flaky.
- The PR-title check: an existing action (for example `amannn/action-semantic-pull-request`) or a small script.
- Pinning third-party actions by commit SHA versus by tag.
- Dependabot for GitHub Actions and Python dependencies, if wanted.
