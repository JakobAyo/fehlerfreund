---
title: System design
summary: How it is built: background service, invocation, gate-to-mentor pipeline, OpenRouter client, configuration.
---

# System design

How it is built: background service, invocation, gate-to-mentor pipeline, OpenRouter client, configuration.

## What belongs here

- Background service architecture and process model
- How the user invokes the agent (hotkey, CLI, IPC) and how results are shown
- The gate-to-mentor pipeline and the configurable correctness threshold
- OpenRouter client, model routing and the configuration schema
- Differences between the Linux and Windows implementations
- The local database: schema for messages, corrections, mistakes and model usage

## What does not belong here

- Install, start and troubleshooting steps (operations/)
- Prompt wording (prompts/)
- Which model performed best (research/)
- Why an alternative was chosen (decisions/)

<!-- docs-index:start -->

## Contents

- [Check pipeline](check-pipeline.md) `[draft]` — The Python command behind a check: config and key, gate and mentor calls via a small OpenRouter client, versioned prompts, validation, errors and timeouts, and the compare command.
- [Linux desktop integration](linux-desktop-integration.md) `[draft]` — Hotkey, primary selection, on-demand Quickshell UI and Python check command on Hyprland, plus the JSON result contract between them.
- [Usage and cost tracking](usage-and-cost-tracking.md) `[draft]` — SQLite schema for requests, model calls and mistakes, and how the pipeline fills it from OpenRouter's usage data.

<!-- docs-index:end -->
