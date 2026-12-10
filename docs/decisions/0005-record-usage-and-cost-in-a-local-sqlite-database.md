---
title: Record usage and cost in a local SQLite database
summary: Every request and every model call is stored locally in SQLite with model, tokens, cost and latency, so spend and quality can be analysed later.
status: active
updated: 2026-12-10
---

# Record usage and cost in a local SQLite database

## Context

The project's core experiment is finding models that teach well at a low price (see [0002](0002-use-openrouter-as-the-model-provider.md)), and the gate exists to save money (see [0003](0003-put-a-cheap-gate-model-in-front-of-the-mentor.md)). Neither can be judged without numbers: which model was called, how many tokens it used, what it cost, how long it took, and whether the gate skipped the mentor.

The OpenRouter dashboard shows spend per model, but it has no idea which call was a gate and which a mentor, what threshold was active, or which message the call belonged to. Those links exist only inside Fehlerfreund.

Fehlerfreund also needs somewhere to keep the user's messages and corrections, for example to review recurring mistakes. Usage data belongs next to them, so one store serves both.

## Decision

Fehlerfreund keeps a local SQLite database, one file per user, in the user's data directory (`$XDG_DATA_HOME/fehlerfreund/` on Linux, `%LOCALAPPDATA%\fehlerfreund\` on Windows).

For each message it stores one **request** row: the message, the outcome (skipped by gate, corrected, failed), the gate score and the threshold in force. Each request has one **model call** row per call it made, holding role, model, tokens, cost in USD, latency and status. Mistakes found by the mentor are stored per request.

Cost is taken from what OpenRouter reports for each call, not computed from a local price list. Recording happens inside the pipeline. If it fails, the error is logged and the user still gets their correction.

The schema is in [usage-and-cost-tracking](../system-design/usage-and-cost-tracking.md). The KPIs and queries are in [cost-and-usage-kpis](../operations/cost-and-usage-kpis.md).

## Alternatives considered

- Rely on the OpenRouter dashboard only: rejected, it cannot separate gate from mentor or tie spend to messages, thresholds or prompt versions.
- Append-only JSON Lines log: rejected, fine to write but awkward to query; every analysis would need a script to load and join it.
- Separate server database (PostgreSQL) or a hosted analytics tool: rejected, a single-user background service should not need another server, and messages should stay on the machine.
- Local price table to compute cost: rejected, prices change and OpenRouter may route to providers with different prices; the cost OpenRouter reports for the call is the real charge.

## Consequences

- Any question about spend, gate savings or model comparison becomes one SQL query, runnable with the `sqlite3` CLI, Python, or a tool such as Datasette or DuckDB.
- The `research/` experiments can read the same tables as daily use, tagged by model and prompt version.
- The database holds the full text of the user's messages, which may include private emails. It stays local and is never sent anywhere, but it should be covered by the user's backups and excluded from anything synced or shared. A setting to store only metadata (no text) is worth adding.
- The database file grows without limit; a retention or archive policy can follow once size matters.
- The schema will change; it needs a version number and simple migrations from the first release.
