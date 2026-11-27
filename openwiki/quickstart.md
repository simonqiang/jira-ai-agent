---
type: guide
title: Navigate the repository documentation
description: Entry points for setup, operations, architecture, and the main application workflows.
tags: [quickstart, navigation, documentation]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-27T15:39:40.143Z
sources:
  - id: openwiki-source-10da2daeff37c9c4c9204237
    resource: repo://docs/superpowers/runbooks/week-12-personal-pilot.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-914902e4449249faf24a9cac
    resource: repo://src/scrum_agent/app.py
  - id: openwiki-source-5cb5fac24d9954a9112bc172
    resource: repo://src/scrum_agent/reports/jobs.py
  - id: openwiki-source-241eb7219b0d5d2d943bb841
    resource: repo://src/scrum_agent/ticketing/updates.py
generated: { by: "copilot", at: "2026-11-27T01:15:18.518Z" }
---

# Navigate the repository documentation

The Scrum Master Jira assistant is a local personal pilot. It searches Jira, prepares ticket drafts and reviewed changes, and builds sprint reports from collected data.

## Set up and operate the pilot

Start with the [README quickstart](../README.md#quickstart) for installation, configuration, commands, and tests. The [Jira setup guide](../docs/guides/jira-user-and-project-setup.md) covers token scopes and project permissions. The [personal-pilot runbook](../docs/superpowers/runbooks/week-12-personal-pilot.md) covers readiness and operational checks.

## Understand the implementation

- [Runtime and integration boundaries](architecture/runtime.md) explains the CLI, web app, configuration, Jira, and PostgreSQL.
- [Scoped search and chat](workflows/search-and-chat.md) follows typed searches and ADK tool calls.
- [Collection and sprint reports](workflows/collection-and-reports.md) covers stored Jira history and report jobs.
- [Related-ticket retrieval](workflows/related-ticket-search.md) explains indexing and live permission checks.
- [Ticket drafts and reviewed writes](workflows/ticket-drafts-and-updates.md) explains draft readiness and confirmation.

The [decision records](../docs/decisions/) capture pilot authentication, sprint metric policy, and the proposed ticket-quality design. They are decision context; use the workflow pages and source code for current implementation behavior.
