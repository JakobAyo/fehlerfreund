---
title: Usage and cost tracking
summary: SQLite schema for requests, model calls and mistakes, and how the pipeline fills it from OpenRouter's usage data.
status: draft
updated: 2026-12-10
---

# Usage and cost tracking

Why this exists and why SQLite: [decision 0005](../decisions/0005-record-usage-and-cost-in-a-local-sqlite-database.md). What to measure with it: [cost and usage KPIs](../operations/cost-and-usage-kpis.md).

## Location

| Platform | Path |
|---|---|
| Linux | `$XDG_DATA_HOME/fehlerfreund/fehlerfreund.db` (default `~/.local/share/fehlerfreund/fehlerfreund.db`) |
| Windows | `%LOCALAPPDATA%\fehlerfreund\fehlerfreund.db` |

The path can be overridden in configuration. The database runs in WAL mode so the analysis tools can read while the service writes.

## Schema

Three tables. One request per message the user sends; one or two model calls per request; zero or more mistakes per corrected request.

```sql
CREATE TABLE schema_version (version INTEGER NOT NULL);

CREATE TABLE requests (
    id               INTEGER PRIMARY KEY,
    created_at       TEXT    NOT NULL,          -- UTC, ISO 8601
    source           TEXT,                      -- cli, hotkey, email, ...
    message_text     TEXT,                      -- NULL when text storage is off
    message_chars    INTEGER NOT NULL,
    message_words    INTEGER NOT NULL,
    gate_score       REAL,                      -- 0-100, NULL if gate not run
    threshold        REAL,                      -- threshold in force
    forced_mentor    INTEGER NOT NULL DEFAULT 0,-- 1 if the user bypassed the gate
    outcome          TEXT    NOT NULL,          -- skipped, corrected, failed
    corrected_text   TEXT,
    mistake_count    INTEGER,
    total_cost_usd   REAL    NOT NULL DEFAULT 0,
    total_latency_ms INTEGER,
    app_version      TEXT
);

CREATE TABLE model_calls (
    id                INTEGER PRIMARY KEY,
    request_id        INTEGER NOT NULL REFERENCES requests(id),
    role              TEXT    NOT NULL,         -- gate, mentor
    model             TEXT    NOT NULL,         -- OpenRouter model id as requested
    provider          TEXT,                     -- upstream provider OpenRouter routed to
    generation_id     TEXT,                     -- OpenRouter id, for later lookup
    prompt_version    TEXT,
    prompt_tokens     INTEGER,
    completion_tokens INTEGER,
    reasoning_tokens  INTEGER,
    cached_tokens     INTEGER,
    cost_usd          REAL,
    latency_ms        INTEGER,
    status            TEXT    NOT NULL,         -- ok, error, timeout
    error             TEXT,
    started_at        TEXT    NOT NULL
);

CREATE TABLE mistakes (
    id          INTEGER PRIMARY KEY,
    request_id  INTEGER NOT NULL REFERENCES requests(id),
    category    TEXT,                           -- e.g. case, gender, word-order, verb-position, spelling
    original    TEXT,
    correction  TEXT,
    explanation TEXT
);

CREATE INDEX idx_requests_created ON requests(created_at);
CREATE INDEX idx_calls_request    ON model_calls(request_id);
CREATE INDEX idx_calls_model      ON model_calls(model, started_at);
CREATE INDEX idx_mistakes_cat     ON mistakes(category);
```

Mistake categories come from a fixed list in the mentor's output schema (`prompts/`). Free-text categories would make the counts unusable.

## How the pipeline fills it

1. On receiving a message, the pipeline creates the `requests` row with outcome `failed`, so a crash still leaves a trace.
2. After each model call it inserts a `model_calls` row. Tokens and cost come from the `usage` object in OpenRouter's response; the `generation_id` is the response `id`.
3. When the request finishes it updates `outcome`, `gate_score`, `corrected_text`, `mistake_count` and the totals, and inserts the `mistakes` rows, in one transaction.

A failed database write is logged and never blocks the reply to the user.

**To verify during implementation:** whether OpenRouter includes `cost` in `usage` by default or only when the request asks for usage accounting, and which token detail fields (reasoning, cached) are returned for which models. If cost is missing from the response, fetch it afterwards from OpenRouter's generation endpoint using `generation_id` and fill the row in.

## Privacy setting

`storage.store_text` (default `true`). When `false`, `message_text`, `corrected_text`, `mistakes.original`, `mistakes.correction` and `mistakes.explanation` stay `NULL`; all counts, categories, tokens and costs are still recorded.
