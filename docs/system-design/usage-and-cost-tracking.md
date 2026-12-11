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

One request per check (or per cell of a compare run); one model call per attempt; zero or more mistakes per corrected request. Prompt texts are stored once per fingerprint. Requests made by `fehlerfreund compare` have `kind = 'experiment'` and belong to an `experiment_runs` row, so the KPIs can leave them out. How the pipeline uses these tables: [check-pipeline](check-pipeline.md).

```sql
CREATE TABLE schema_version (version INTEGER NOT NULL);

CREATE TABLE experiment_runs (
    id          INTEGER PRIMARY KEY,
    created_at  TEXT    NOT NULL,               -- UTC, ISO 8601
    role        TEXT    NOT NULL,               -- gate, mentor
    args_json   TEXT    NOT NULL,               -- models, prompt versions, message source
    report_path TEXT
);

CREATE TABLE requests (
    id               INTEGER PRIMARY KEY,
    created_at       TEXT    NOT NULL,          -- UTC, ISO 8601
    kind             TEXT    NOT NULL DEFAULT 'check', -- check, experiment
    run_id           INTEGER REFERENCES experiment_runs(id), -- set for experiments
    source           TEXT,                      -- primary, clipboard, stdin, request, cli
    message_text     TEXT,                      -- NULL when text storage is off
    message_chars    INTEGER NOT NULL,
    message_words    INTEGER NOT NULL,
    gate_score       REAL,                      -- 0-100, NULL if gate not run or failed
    threshold        REAL,                      -- threshold in force
    forced_mentor    INTEGER NOT NULL DEFAULT 0,-- 1 if the user bypassed the gate
    outcome          TEXT    NOT NULL,          -- skipped, corrected, failed, cancelled
    corrected_text   TEXT,
    mistake_count    INTEGER,
    total_cost_usd   REAL    NOT NULL DEFAULT 0,
    total_latency_ms INTEGER,
    error_kind       TEXT,                      -- network, auth, model, timeout, input, internal
    error_message    TEXT,                      -- German sentence as shown in the UI
    repeat_of        INTEGER REFERENCES requests(id), -- set for "check anyway"
    app_version      TEXT
);

CREATE TABLE prompts (
    fingerprint  TEXT PRIMARY KEY,              -- full SHA-256 over the version's files (shown as 6 chars)
    role         TEXT NOT NULL,                 -- gate, mentor
    first_label  TEXT NOT NULL,                 -- label when first seen: draft, v3
    system_text  TEXT NOT NULL,
    user_text    TEXT NOT NULL,                 -- still holds the {{message}} placeholder
    settings     TEXT NOT NULL,                 -- settings.toml as written
    first_seen   TEXT NOT NULL
);

CREATE TABLE model_calls (
    id                 INTEGER PRIMARY KEY,
    request_id         INTEGER NOT NULL REFERENCES requests(id),
    role               TEXT    NOT NULL,        -- gate, mentor
    attempt            INTEGER NOT NULL DEFAULT 1, -- 1-3 within the role, see check-pipeline
    model              TEXT    NOT NULL,        -- OpenRouter model id as requested
    provider           TEXT,                    -- upstream provider OpenRouter routed to
    generation_id      TEXT,                    -- OpenRouter id, for later lookup
    prompt_version     TEXT,                    -- draft, v3
    prompt_fingerprint TEXT REFERENCES prompts(fingerprint),
    response_format    TEXT,                    -- json_schema, json_object, none
    prompt_tokens      INTEGER,
    completion_tokens  INTEGER,
    reasoning_tokens   INTEGER,
    cached_tokens      INTEGER,                 -- prompt tokens read from cache
    cache_write_tokens INTEGER,                 -- prompt tokens written to cache
    cost_usd           REAL,
    latency_ms         INTEGER,
    status             TEXT    NOT NULL,        -- ok, error, timeout, invalid, truncated, cancelled
    error              TEXT,
    raw_response       TEXT,                    -- full JSON body; NULL when text storage is off
    started_at         TEXT    NOT NULL
);

CREATE TABLE mistakes (
    id          INTEGER PRIMARY KEY,
    request_id  INTEGER NOT NULL REFERENCES requests(id),
    position    INTEGER NOT NULL,               -- 1, 2, ... as in the result
    category    TEXT    NOT NULL,               -- fixed key, see check-pipeline
    title       TEXT,
    original    TEXT,
    correction  TEXT,
    lesson_json TEXT                            -- the full mistake object (short, lesson, examples, keywords)
);

CREATE INDEX idx_requests_created ON requests(created_at);
CREATE INDEX idx_requests_kind    ON requests(kind, created_at);
CREATE INDEX idx_calls_request    ON model_calls(request_id);
CREATE INDEX idx_calls_model      ON model_calls(model, started_at);
CREATE INDEX idx_calls_prompt     ON model_calls(prompt_fingerprint);
CREATE INDEX idx_mistakes_cat     ON mistakes(category);
```

Mistake categories come from the fixed list in [check-pipeline](check-pipeline.md#mentor-output). Free-text categories would make the counts unusable.

## How the pipeline fills it

1. On receiving a message, the pipeline creates and commits the `requests` row with outcome `failed`, so a crash still leaves a trace.
2. After each model call attempt it inserts and commits a `model_calls` row at once, because the call has cost money even if the check is later cancelled or killed. Tokens, cache reads and writes, and cost come from the `usage` object in OpenRouter's response; the `generation_id` is the response `id`. The first time a prompt fingerprint is used, its text goes into `prompts`.
3. When the request finishes it updates `outcome`, `gate_score`, `corrected_text`, `mistake_count`, the error fields and the totals, and inserts the `mistakes` rows, in one transaction. On SIGTERM or SIGINT it sets `outcome = 'cancelled'` instead.

A failed database write is logged and never blocks the reply to the user.

**Usage fields:** where OpenRouter puts cost, cached, cache-write and reasoning tokens is listed in [check-pipeline](check-pipeline.md#storage). If `cost` is ever missing from a response, fetch it afterwards from OpenRouter's generation endpoint using `generation_id` and fill the row in.

## Privacy setting

`storage.store_text` (default `true`). When `false`, `message_text`, `corrected_text`, `model_calls.raw_response`, `mistakes.title`, `mistakes.original`, `mistakes.correction` and `mistakes.lesson_json` stay `NULL`; all counts, categories, tokens, costs and prompt texts are still recorded. Prompt texts never contain the message. `fehlerfreund last` and `compare --request` need stored text.
