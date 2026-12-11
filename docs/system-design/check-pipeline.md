---
title: Check pipeline
summary: The Python command behind a check: config and key, gate and mentor calls via a small OpenRouter client, versioned prompts, validation, errors and timeouts, and the compare command.
status: draft
updated: 2026-12-11
---

# Check pipeline

This replaces the stand-in command of the [Linux desktop integration](linux-desktop-integration.md) with the real one. The UI does not change: the command still prints the [result contract](linux-desktop-integration.md#result-contract-schema-version-1).

Decisions behind it: [0010 prompt versions](../decisions/0010-version-prompts-as-frozen-folders-with-a-draft.md), [0011 German lessons](../decisions/0011-write-lessons-in-german.md), [0012 search terms instead of links](../decisions/0012-show-search-terms-instead-of-curated-links.md), [0013 own OpenRouter client](../decisions/0013-call-openrouter-with-a-small-own-client.md), [0014 compare command](../decisions/0014-compare-models-and-prompts-with-a-built-in-command.md). Earlier ones still in force: [0002](../decisions/0002-use-openrouter-as-the-model-provider.md), [0003](../decisions/0003-put-a-cheap-gate-model-in-front-of-the-mentor.md), [0004](../decisions/0004-make-the-correctness-threshold-configurable.md), [0005](../decisions/0005-record-usage-and-cost-in-a-local-sqlite-database.md).

## Intent

The owner learns German from the mistakes in their own messages. The quality of what they learn depends almost entirely on the prompts. The owner expects to tune those prompts over and over, starting with one cheap model and only later trying others. So besides doing a check, the pipeline has to make tuning easy and traceable:

- every result can be traced to the exact prompt text and model that produced it;
- a prompt can be changed without touching code;
- the same message can be run through several models or prompt versions and compared side by side.

The owner judges quality by reading results. There is no automatic scoring.

## Goals

- `fehlerfreund check` produces the contract-v1 result from the gate and, when needed, the mentor, with lessons in German.
- Prompts are files, versioned as frozen numbered folders plus a free `draft` ([prompt versioning](../prompts/prompt-versioning.md)).
- Each check records the message, the response and the token and cost metrics needed to improve token efficiency later: tokens, cache reads and writes, cost, latency.
- `fehlerfreund compare` runs one message through several models or prompt versions and opens a side-by-side report.
- The floating window's footer shows which prompt version and model produced the result.

## Non-goals

- Automatic quality scoring or a test suite of messages. The compare command takes one message, shaped so several can be added later.
- Curated links. Lessons give search terms only ([0012](../decisions/0012-show-search-terms-instead-of-curated-links.md)).
- Choosing the models. That is the owner's experiment; the design only makes it a config change.
- The content of the prompts beyond a first working draft. The owner tunes them.
- Any provider other than OpenRouter.

## Anti-goals

- A result whose prompt version label does not match the text that was actually sent.
- Experiments mixed into the real usage and cost numbers.
- The API key in the repository, in the database, or in logs.
- A check that hangs: the UI kills the command after 60 s, so the command must answer before that.

## Constraints

- The result contract (schema version 1) and the CLI interface in [linux-desktop-integration](linux-desktop-integration.md): `check --json`, `check --json --force --stdin`, `last --json`, JSON Lines with a `read` event, exit code 0 whenever a result was printed, the grace period before the first network call.
- The command is started from a Hyprland hotkey, so it does not get the environment of the owner's shell. Configuration and the key must come from files.
- The repository is public.
- Python on Arch Linux; Windows later, reusing this command.

## Scope

The whole Python command: reading the selection (`wl-paste`, clearing the primary selection, the `read` event, the grace period, as specified in the [desktop design](linux-desktop-integration.md)), `check`, `last`, `compare` and `prompts`. Not the Quickshell UI. No stand-in command exists yet; this design is built directly.

## Installation and where prompts live

The command runs from the owner's checkout of the repository, installed with `uv tool install --editable .`. That puts `fehlerfreund` in `~/.local/bin`, which the Hyprland launcher calls by full path, so no shell environment is needed. Because the install is editable, the package's `prompts/` folder *is* the checkout's `prompts/` folder: editing the draft takes effect on the next check, and `prompts release` writes `vN/` and `versions.lock` into the working tree, ready to commit.

`prompts.dir` in the config overrides that location. `prompts release` refuses to run if the prompts folder is not writable, and warns if it is not inside a git working tree.

## Approaches considered

### How to call the models

| Approach | Trade-off | Outcome |
|---|---|---|
| **Own small OpenRouter client** (HTTP + pydantic validation) | About a hundred lines for retries and validation, but the raw response, cost and cache fields are fully visible, and one code path serves checks and comparisons | **Chosen** ([0013](../decisions/0013-call-openrouter-with-a-small-own-client.md)) |
| LLM framework (pydantic-ai) | Structured output and retries built in, but a layer hides the raw usage and cache fields, plus framework churn | Rejected |
| Own pipeline + promptfoo for comparisons | No compare command to build, but prompts rendered by two tools drift apart; Node dependency; no diff view, no German lessons view, results not in the database | Rejected ([0014](../decisions/0014-compare-models-and-prompts-with-a-built-in-command.md)) |

### How to version prompts

| Approach | Trade-off | Outcome |
|---|---|---|
| Git history only, version = content hash | No copies, real diffs, but old versions are hidden in commits and hard to compare or switch back to | Rejected |
| One file with a hand-bumped number | Readable, but a forgotten bump puts two texts under one number | Rejected |
| **Numbered frozen folders + a free `draft`, with content fingerprints stored in the database** | Readable names, all versions side by side, labels can't lie; a few small duplicated files | **Chosen** ([0010](../decisions/0010-version-prompts-as-frozen-folders-with-a-draft.md)) |

## Components

```
fehlerfreund check ──► config + key ──► read text (desktop design)
                                          │  "read" event, grace period
                                          ▼
                       prompts store ──► gate call ──► score ≥ threshold? ── yes ──► result (skipped)
                       (folder, fingerprint)  │ no, or --force
                                              ▼
                                         mentor call ──► validate ──► diff + segments ──► result (corrected)
                                              │
                       OpenRouter client ◄────┘  (one HTTP call per model call, raw response kept)
                                              │
                                         storage (SQLite): request, model calls, mistakes, prompts
```

| Part | Job |
|---|---|
| CLI | `check`, `last`, `compare`, `prompts list/release/diff`. Prints JSON Lines for the UI, readable text otherwise. |
| Config | Reads `config.toml` and the API key. |
| Prompts store | Loads a prompt version, checks a frozen version against its recorded fingerprint, fills in the message. |
| OpenRouter client | One chat-completions call with timeout and retry. Returns the parsed content plus the raw response and usage. |
| Gate / mentor | Build the request for their role, validate the answer against its output model. |
| Diff | Word-level segments of `original` against `corrected`, and the link from segments to mistakes. |
| Storage | Writes requests, model calls, mistakes and prompt texts ([usage-and-cost-tracking](usage-and-cost-tracking.md)). |
| Compare | Runs the matrix of models × prompt versions, stores it as an experiment, writes the HTML report. |

## Configuration and API key

Config file: `$XDG_CONFIG_HOME/fehlerfreund/config.toml` (default `~/.config/fehlerfreund/config.toml`). Every value has a default, so the file is optional except for the model choice.

```toml
[gate]
model     = "…"          # OpenRouter model id
prompt    = "draft"      # "draft" or a released version like "v3"
threshold = 90           # 0-100; above 100 the mentor always runs, the gate still runs and is recorded (see 0004)
timeout_s = 10

[mentor]
model     = "…"
prompt    = "draft"
timeout_s = 40

[check]
grace_period_ms = 1000   # wait before the first network call, see the desktop design
max_chars       = 2000   # longer text is refused, see "Long messages"

[storage]
store_text = true        # see usage-and-cost-tracking
db_path    = ""          # empty = default location

[prompts]
dir = ""                 # empty = prompts/ in the checkout the command is installed from
```

At the start the owner uses the same cheap model for both roles. `config.toml` holds only *which* model and *which* prompt version; every request parameter that shapes the answer lives in the prompt version's `settings.toml`, so it is covered by the fingerprint.

**API key.** Read from the environment variable `OPENROUTER_API_KEY`. If it is not set, read the same variable from `$XDG_CONFIG_HOME/fehlerfreund/.env`. The command warns on stderr if that file is readable by others than the owner. The key is never put in `config.toml`, never stored in the database, and never logged. The repository's `.gitignore` excludes `.env`.

## Prompts

Layout, the draft and release workflow and the fingerprint rules are in [prompt versioning](../prompts/prompt-versioning.md). What the pipeline needs to know:

- A prompt version is a folder holding `system.md`, `user.md` and `settings.toml`. All three are part of the version, because all three change the answer. `settings.toml` holds every request parameter except the model id: temperature, max tokens, reasoning settings (effort, exclude), provider routing preferences (order, sort, fallbacks), and the structured-output mode. Parameters a model rejects are the owner's to leave out of that version's settings.
- The **system prompt** is sent first and contains no per-message data, so its tokens can be cached by providers that support it. The **user prompt** contains the placeholder `{{message}}`, which is replaced with the text to check. It is plain string replacement, with no template language, so braces in a message cannot break anything.
- The **fingerprint** is the full SHA-256 over the three files; it is stored in full and shown as its first 6 characters. Every model call records the version label (`v3`, `draft`) and the fingerprint. The full text of each fingerprint is stored once in the database.
- A **released** version whose files no longer match its recorded fingerprint is refused with an `internal` error naming the version. A draft is never refused.

### Gate output

```json
{ "score": 62 }
```

`score` is an integer 0-100: how correct the text is. The gate prompt defines the rubric.

### Mentor output

```json
{
  "corrected": "ich habe gestern mit dem Chef gesprochen, weil das Projekt fertig ist.",
  "mistakes": [
    {
      "category": "case",
      "title": "mit + Dativ",
      "original": "mit der Chef",
      "correction": "mit dem Chef",
      "short": "Nach „mit“ steht immer der Dativ: der Chef → dem Chef.",
      "lesson": "„mit“ gehört zu den Präpositionen, die immer den Dativ verlangen: aus, bei, mit, nach, seit, von, zu …",
      "examples": ["Ich fahre mit dem Bus.", "Sie spricht mit ihrer Mutter."],
      "keywords": ["Dativpräpositionen", "mit + Dativ Übungen"]
    }
  ]
}
```

- `title`, `short`, `lesson`, `examples` and `keywords` are in German ([0011](../decisions/0011-write-lessons-in-german.md)).
- `category` is one of a fixed list of English keys, so counts in the database stay usable: `case`, `gender`, `article`, `adjective-ending`, `verb-conjugation`, `tense`, `word-order`, `verb-position`, `preposition`, `word-choice`, `spelling`, `capitalization`, `punctuation`, `other`. The command maps each key to a German label for display (`case` → `Kasus`).
- The model never writes URLs. `links` in the result is always `[]` ([0012](../decisions/0012-show-search-terms-instead-of-curated-links.md)).
- The command adds what the model doesn't: `id` (1, 2, …), `links: []`, `category_label`, the `segments` diff, and the link from segments to mistakes. A segment pair gets a mistake's `id` when the mistake's `original` and `correction` cover that change. A change that no mistake explains keeps no `mistake` field.

The output models are pydantic classes in the code, not part of the prompt folder. A prompt describes the format in words; the code holds the binding definition.

### Structured output

`settings.toml` sets `response_format` to `json_schema` (default), `json_object` or `none`.

- With `json_schema`, the client sends a JSON schema generated from the pydantic model, **cleaned for strict mode**: `additionalProperties: false` on every object, every property listed as required, and no `title`, `default`, `$ref`/`$defs` or numeric bounds (some providers reject them). It also sends `provider.require_parameters: true`, so OpenRouter routes only to providers that accept *every* parameter sent.
- If OpenRouter answers that no provider can handle the request (HTTP 404 "no endpoints"), the client retries once with `json_object` and without `require_parameters`, and records the mode actually used in `model_calls.response_format`. If that also fails, the call fails with `model`.
- `require_parameters` applies to all parameters, so a `temperature` the model doesn't accept also triggers this fallback. The recorded mode makes that visible; the fix is to drop the parameter from that version's settings.
- **Whatever the mode, the answer is always validated against the pydantic model.**

### Prompt caching

The static system prompt goes first. Providers that cache automatically (OpenAI, DeepSeek, Grok, Gemini 2.5 implicit caching) need nothing more. Anthropic models, and Gemini's explicit caching, need a `cache_control` breakpoint on the system message: the client adds it for those model families, otherwise their hit rate is always 0 %. Anthropic charges extra for cache writes and has higher minimum lengths (1,024 to 2,048+ tokens), which `cache_write_tokens` makes visible.

## The check, step by step

1. Load config and key. A missing key returns `error.kind = "auth"` without reading the selection.
2. Read the text, emit the `read` event, wait the grace period (desktop design). Text longer than `check.max_chars` is refused before any network call (see [Long messages](#long-messages)).
3. Create the `requests` row with `outcome = 'failed'` and commit it.
4. **Gate.** Call the gate model.
   - Success: record the score.
   - **Transient failure** (timeout, network error, 408, 429, 5xx, cut-off or invalid answer) after its retry: go on to the mentor as if the score were below the threshold, so the owner still gets a check. The result has `gate.score: null` and `gate.error` set, and the footer shows "Gate fehlgeschlagen", so a broken gate doesn't silently turn into "always pay for the mentor".
   - **Configuration or account failure** (401, 402, 403, 400 unknown model, changed released prompt): stop with that error. These would fail the mentor too, or point to something the owner must fix.
5. If `score ≥ threshold` and not `--force`: return `outcome: "skipped"`.
6. **Mentor.** Call the mentor model, validate, compute segments, return `outcome: "corrected"`. If the mentor returns no mistakes and `corrected` equals `original`, the result is still `corrected` with an empty mistake list; the UI shows "looks good".
7. Finish the request row (outcome, score, corrected text, totals) and insert the mistakes in one transaction.

**Writes happen as calls finish.** Each model call attempt is written and committed as soon as it returns, because it has cost money whether or not the check completes. On SIGTERM or SIGINT (cancel in the UI, or the UI's 60 s kill) the command sets `outcome = 'cancelled'` on the request row and exits; an in-flight call is recorded with `status = 'cancelled'` and no cost, since OpenRouter's cost for it is unknown. Its `generation_id` is kept when known, so the cost can be looked up later.

### Time budget

The budget is **50 s from process start**, under the UI's 60 s cutoff. Every call's timeout is `min(its configured timeout, time left in the budget)`. A retry is made only if at least 5 s would remain for it. With the defaults (grace 1 s, gate 10 s, mentor 40 s) a check where everything goes right takes at most 51 s of timeouts, so the mentor's timeout is simply cut to what is left; a gate retry eats into the mentor's time rather than overrunning the budget.

### Retries and attempts

Per role, at most **three** HTTP calls: the first, one retry for a transient failure *or* an invalid answer, and one structured-output fallback. `model_calls.attempt` numbers them 1, 2, 3 in order; each is its own row.

### Long messages

Text longer than `check.max_chars` (default **2,000 characters**, configurable) is refused right after reading, before any network call: `status: "error"`, `error.kind = "input"`, message „Text zu lang (3.400 Zeichen, max. 2.000). Markiere einen kürzeren Abschnitt.“ The text is not checked in parts or cut off, so the owner never mistakes a partial check for a full one. Long texts are checked a section at a time. The refusal is recorded as a `failed` request with no model calls.

## Errors

| Situation (OpenRouter response) | Behaviour | `error.kind` |
|---|---|---|
| Timeout, network error, 408, 429, 500, 502 | Retry once (within budget). Gate: then fall through to the mentor. Mentor: then fail. | `timeout` / `network` |
| 503 (no provider meets the routing requirements) | No retry; retrying within seconds rarely helps. Gate: fall through. Mentor: fail. | `model` |
| 404 "no endpoints" with structured output | Structured-output fallback (above), then fail. | `model` |
| 400 (unknown model id, bad parameter) | No retry. Message names the model, the role and the parameter if given. | `model` |
| 401 | No retry. „OpenRouter hat den API-Schlüssel abgelehnt.“ | `auth` |
| 402 | No retry. „Dein OpenRouter-Guthaben ist aufgebraucht.“ | `auth` |
| 403 (input flagged by moderation) | No retry. „Der Anbieter hat den Text abgelehnt (Moderation).“ | `model` |
| HTTP 200 with `finish_reason: "error"`, or empty content | Retry once like a transient failure. | `model` |
| HTTP 200 with `finish_reason: "length"` (answer cut off) | No retry: the same request would be cut off again. Message suggests raising `max_tokens` in the prompt settings. | `model` |
| Answer is not valid JSON or fails validation | Retry once. The raw answer is stored. | `model` |
| Released prompt version changed on disk | No call. „Prompt mentor v3 wurde nach dem Release geändert. Stelle ihn wieder her oder veröffentliche eine neue Version.“ | `internal` |
| Text longer than `check.max_chars` | No call. „Text zu lang (… Zeichen, max. 2.000). Markiere einen kürzeren Abschnitt.“ | `input` |
| Anything unexpected | Logged with a traceback to the log file. | `internal` |

All `error.message` values are German sentences the UI can show as they are. A refused key or no credit also aborts `compare`.

## Storage

The schema in [usage-and-cost-tracking](usage-and-cost-tracking.md) is updated by this design (it has not been implemented yet, so it changes in place):

- each model call stores the **raw response**, the prompt **version label and fingerprint**, and **cache read and cache write tokens**;
- a **`prompts`** table holds the full text of every fingerprint once;
- each mistake stores the full lesson as JSON, beside the columns used for counting;
- each request has a **`kind`** (`check` or `experiment`) and, for experiments, a **run id**, so the KPIs can leave experiments out;
- `outcome` gains **`cancelled`**, and the request stores the error kind and message, so `last` can rebuild a failed result;
- a forced re-check stores **`repeat_of`**, the id of the check it repeats.

The raw response and the prompt texts contain the message, so they follow `storage.store_text`: when it is off, raw responses are not stored, and prompts are stored without the message (they never contain it anyway, since `{{message}}` is filled in after fingerprinting).

**Usage fields.** OpenRouter returns `usage` with `cost` on every response. Cached tokens are in `usage.prompt_tokens_details.cached_tokens`, cache writes in `usage.prompt_tokens_details.cache_write_tokens`, reasoning tokens in `usage.completion_tokens_details.reasoning_tokens`. If a field is missing for a model, the column stays `NULL`. The owner does not use BYOK (own provider keys); if that changes, `cost` holds only OpenRouter's fee and the real cost is in `usage.cost_details.upstream_inference_cost`.

**Cache hit rate** for a set of calls = cached prompt tokens ÷ all prompt tokens. Caching only applies when the static system prompt is long enough for the provider's minimum (often around 1,000 tokens), so a short gate prompt may show no cache hits at all. That is expected and visible in the data.

## The compare command

```
fehlerfreund compare [TEXT | --stdin | --request ID]
                     [--role mentor|gate]          # default: mentor
                     [--models a,b,c]              # default: the configured model for that role
                     [--prompts v3,v4,draft]       # default: the configured version for that role
                     [--no-open]
```

- The message comes from the argument, stdin, or a past check by id (needs stored text).
- It runs every combination of the listed models and prompt versions for the chosen role. With `--role mentor` only the mentor runs, always (no gate), so every column has lessons to read. With `--role gate` only the gate runs and the report shows scores.
- Calls run in parallel, at most four at a time. A failing cell shows its error; the others continue.
- Everything is stored with `kind = 'experiment'` under one run id.
- The report is an HTML file in `$XDG_DATA_HOME/fehlerfreund/reports/<run-id>.html`, opened in the default browser. One column per model and prompt version, each with: the label (`deepseek-… · mentor v4`), the red/green diff, the mistakes with category, title and German lesson, examples and search terms, and the metrics (cost, prompt / completion / cached tokens, latency, errors). A short table with the same metrics is also printed in the terminal.
- With `--request ID`, the report also shows the original result from that check as the first column, for comparison.

## Contract and UI additions

These are additive, so the contract stays schema version 1. No UI exists yet, so the error shapes are fixed now:

- **Error and empty-selection results:** `outcome`, `corrected`, `gate` and `mentor` are `null`; `segments` and `mistakes` are `[]`; `original` holds the text if one was read, else `null`. `outcome` is `skipped` or `corrected` only when `status` is `ok`.
- `gate` gains `"error"`: `null`, or the error object when the gate failed and the mentor ran anyway (`score` is then `null`).
- `source` is `primary`, `clipboard` or `stdin`.
- `check --force --stdin` takes `--source primary|clipboard` and `--repeat-of <request_id>`. The UI has both from the earlier result and passes them, so the forced check keeps the original source and is linked to the check it repeats. Without them, `source` is `stdin`.
- `last` rebuilds the newest request with `kind = 'check'`, whatever its outcome; a failed or cancelled check is rebuilt as an error result from the stored error kind and message.

- `gate` and `mentor` in the result gain `"prompt": {"version": "v3", "fingerprint": "3f2a1c"}`.
- Each mistake gains `category_label` (German, for display).
- The footer of the floating window shows the prompt versions and models: `gate 62 % · gate v2 · mentor draft·3f2a1c (deepseek-…) · 0.31 ¢ · 4.2 s`. A released version shows its label only, and the draft shows the label plus its fingerprint, because the draft changes.

## Effects on other documents

- [linux-desktop-integration](linux-desktop-integration.md): curated links dropped, contract additions, footer content.
- [check-and-correction-view](../product/check-and-correction-view.md): no links, search terms only; footer shows prompt versions and models; the lesson text is in German.
- [usage-and-cost-tracking](usage-and-cost-tracking.md): schema changes above.
- [cost-and-usage-kpis](../operations/cost-and-usage-kpis.md): queries leave out experiments; cache hit rate is added.

## Left to the builder

- Package layout, module names, and the HTTP library (`httpx` suggested).
- Which model families get a `cache_control` breakpoint, and keeping that list current.
- The first draft of the gate and mentor prompts (German lessons, the fixed categories, the output format). The owner tunes them from there.
- The word-diff algorithm, as long as the segment rules of the contract hold.
- The log file location (suggested: `$XDG_STATE_HOME/fehlerfreund/fehlerfreund.log`) and rotation.
- Styling of the compare report.
- OpenRouter attribution headers (`HTTP-Referer`, `X-Title`), if wanted.
