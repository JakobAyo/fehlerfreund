---
title: Cost and usage KPIs
summary: The KPIs worth tracking (spend, gate savings, cost per mistake, latency, errors) and SQL queries to compute them from the local database.
status: draft
updated: 2026-12-10
---

# Cost and usage KPIs

All figures come from the local database described in [usage and cost tracking](../system-design/usage-and-cost-tracking.md). Open it with:

```bash
sqlite3 ~/.local/share/fehlerfreund/fehlerfreund.db
```

## KPIs

| KPI | Question it answers | Definition |
|---|---|---|
| Spend per day / month | What does this cost me? | Sum of `model_calls.cost_usd` per period |
| Spend per model and role | Where does the money go? | Sum of cost grouped by `model`, `role` |
| Cost per message | What does one check cost on average? | Mean `requests.total_cost_usd` |
| Cost per corrected message | What does a full mentor review cost? | Mean total cost where `outcome = 'corrected'` |
| Gate skip rate | How often does the gate save a mentor call? | Share of requests with `outcome = 'skipped'` |
| Gate savings | How much money did the gate save? | Skipped requests × average mentor cost − total gate cost |
| Cost per mistake taught | What do I pay per thing I learn? | Mentor cost ÷ number of `mistakes` rows |
| Mistakes per 100 words | Is my German improving? | `SUM(mistake_count) * 100 / SUM(message_words)` per week |
| Top mistake categories | What should I study next? | Count of `mistakes` by `category` |
| Tokens per call | Are prompts getting bloated? | Mean prompt and completion tokens by role and `prompt_version` |
| Cache hit rate | Is the static system prompt being cached? | `SUM(cached_tokens) / SUM(prompt_tokens)` by model and prompt fingerprint |
| Latency p50 / p95 | How long do I wait? | Percentiles of `total_latency_ms` by outcome |
| Error rate | How reliable is each model? | Share of `model_calls` with `status != 'ok'` by model |
| Gate false-pass rate | Is the gate hiding mistakes? | Of requests with `forced_mentor = 1` and a gate score at or above threshold, share where the mentor still found mistakes |

The false-pass rate only has data when messages the gate would have passed are sent through the mentor anyway, either forced by the user or sampled during a `research/` experiment.

## Queries

All KPIs describe real use, so leave out runs of `fehlerfreund compare`: filter on `requests.kind = 'check'` (for `model_calls`, join to `requests`). Add that filter to each query below that reads `requests`.

Cache hit rate by model and prompt version, real checks only:

```sql
SELECT c.model, c.role, c.prompt_version, c.prompt_fingerprint,
       COUNT(*) AS calls,
       ROUND(SUM(COALESCE(c.cached_tokens, 0)) * 100.0 / NULLIF(SUM(c.prompt_tokens), 0), 1) AS cache_hit_pct
FROM model_calls c JOIN requests r ON r.id = c.request_id
WHERE r.kind = 'check' AND c.status = 'ok'
GROUP BY c.model, c.role, c.prompt_fingerprint
ORDER BY calls DESC;
```

Spend per month, by model and role:

```sql
SELECT substr(started_at, 1, 7) AS month, role, model,
       COUNT(*) AS calls, ROUND(SUM(cost_usd), 4) AS usd
FROM model_calls
GROUP BY month, role, model
ORDER BY month DESC, usd DESC;
```

Gate skip rate and savings over the last 30 days:

```sql
WITH r AS (
  SELECT * FROM requests WHERE created_at >= datetime('now', '-30 days')
),
mentor AS (
  SELECT AVG(cost_usd) AS avg_cost FROM model_calls
  WHERE role = 'mentor' AND status = 'ok'
    AND request_id IN (SELECT id FROM r)
),
gate AS (
  SELECT SUM(cost_usd) AS total FROM model_calls
  WHERE role = 'gate' AND request_id IN (SELECT id FROM r)
)
SELECT COUNT(*)                                             AS requests,
       ROUND(AVG(outcome = 'skipped') * 100, 1)             AS skip_rate_pct,
       ROUND(SUM(outcome = 'skipped') * mentor.avg_cost - gate.total, 4) AS net_saved_usd
FROM r, mentor, gate;
```

Cost per mistake taught, by mentor model:

```sql
SELECT c.model,
       ROUND(SUM(c.cost_usd), 4)                          AS usd,
       SUM(r.mistake_count)                               AS mistakes,
       ROUND(SUM(c.cost_usd) / NULLIF(SUM(r.mistake_count), 0), 5) AS usd_per_mistake
FROM model_calls c JOIN requests r ON r.id = c.request_id
WHERE c.role = 'mentor' AND c.status = 'ok'
GROUP BY c.model
ORDER BY usd_per_mistake;
```

Mistakes per 100 words, by week:

```sql
SELECT strftime('%Y-W%W', created_at) AS week,
       ROUND(SUM(COALESCE(mistake_count, 0)) * 100.0 / SUM(message_words), 2) AS mistakes_per_100_words
FROM requests
WHERE outcome IN ('skipped', 'corrected')
GROUP BY week ORDER BY week;
```

Top mistake categories in the last 90 days:

```sql
SELECT m.category, COUNT(*) AS n
FROM mistakes m JOIN requests r ON r.id = m.request_id
WHERE r.created_at >= datetime('now', '-90 days')
GROUP BY m.category ORDER BY n DESC LIMIT 10;
```

## Later

- A `fehlerfreund stats` command that prints the main KPIs for the current month.
- A monthly budget setting that warns, or switches the mentor to a cheaper model, when spend passes it.
