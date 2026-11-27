---
type: workflow
title: Collection and sprint reports
description: How Jira collection feeds durable report jobs and evidence-backed sprint metrics.
tags: [collection, reports, history, postgres]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-27T01:15:18.518Z
sources:
  - id: openwiki-source-9bd179b6388d6cf8b9eb750c
    resource: repo://src/scrum_agent/reports/history.py
  - id: openwiki-source-5cb5fac24d9954a9112bc172
    resource: repo://src/scrum_agent/reports/jobs.py
  - id: openwiki-source-2371b5b43fd7c3d1be9218ff
    resource: repo://src/scrum_agent/reports/metrics.py
  - id: openwiki-source-3d8701c353e11c93c6e2cc67
    resource: repo://src/scrum_agent/sync/collector.py
generated: { by: "copilot", at: "2026-11-27T01:15:18.518Z" }
---

# Collection and sprint reports

The collector stores Jira snapshots, changelog events, and board configuration in PostgreSQL. Reports use those stored inputs rather than model-generated numbers. The [README](../../README.md#local-collection-week-4) and [pilot runbook](../../docs/superpowers/runbooks/week-12-personal-pilot.md) cover the operating commands.

## Collect changes

`CollectorService.run` starts a run record, reads board configuration, and searches for changed issue keys. Incremental collection searches from the last successful run with a one-hour overlap. A full collection starts from the cold-start query. Search results are hints: the collector fetches each issue and its full changelog before storing it.

The collector records a new board configuration only when its hash changes. It upserts snapshots and deduplicates events by issue, changelog entry, and item. A missing or inaccessible issue is tombstoned. An authentication failure aborts the run. Only a successful run advances the checkpoint. Rate-limit retries are bounded.

`freshness_report` warns about stale collection and token expiry. It raises an alarm when collection has never succeeded, the last success is older than 24 hours, or the configured token expiry is past.

## Build a report

`ReportJobs.submit` resolves a sprint and persists a job keyed by board, sprint, and cutoff hour. Duplicate requests reuse the job. A local worker claims jobs, stores completed reports, and records execution errors. The CLI can also run the worker inline.

The job reads live snapshots and the latest stored board configuration, falling back to a live configuration read before the first collection. A scoped live Jira search supplies the accessible keys for current report details and totals. Missing estimates remain unknown, and done status comes from the board's configured status IDs.

For closed sprints, `build_historical_metrics` reconstructs commitment and changes from stored events. Missing boundary evidence or ambiguous event ordering makes the historical result unavailable or partial. The historical builder currently receives all live snapshot rows, rather than the accessible-key-filtered rows used for current details. See [ADR-0002](../../docs/decisions/0002-metric-policy.md) for the intended metric policy.

## Tests and related workflows

`tests/test_collector.py` covers overlap, replay, tombstones, authentication failure, and rate limits. `tests/test_reports.py` covers job reuse, recovery, authorization filtering in current totals, and historical evidence.

[Related-ticket retrieval](related-ticket-search.md) uses the same collected snapshots. [Runtime and integration boundaries](../architecture/runtime.md) describes the database and Jira dependencies.
