---
title: Operations
summary: How it is installed and run: systemd and Windows service setup, secrets, logs, cost monitoring.
---

# Operations

How it is installed and run: systemd and Windows service setup, secrets, logs, cost monitoring.

## What belongs here

- systemd user service installation and management
- Windows service installation and management
- OpenRouter API key and secrets handling
- Logs, cost monitoring and troubleshooting

## What does not belong here

- Why the service is designed this way (system-design/)
- The configuration schema itself (system-design/)
- The database schema (system-design/)

<!-- docs-index:start -->

## Contents

- [CI gates and releases](ci-and-releases.md) `[draft]` — GitHub Actions plan for when code exists: merge gates on develop and main, main/develop/feature branching, and release-please writing the changelog and tags.
- [Cost and usage KPIs](cost-and-usage-kpis.md) `[draft]` — The KPIs worth tracking (spend, gate savings, cost per mistake, latency, errors) and SQL queries to compute them from the local database.

<!-- docs-index:end -->
