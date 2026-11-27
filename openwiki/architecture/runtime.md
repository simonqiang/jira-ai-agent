---
type: architecture
title: Runtime and integration boundaries
description: How the local CLI, web app, Jira, model providers, and PostgreSQL fit together.
tags: [architecture, runtime, configuration, security]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-27T01:15:18.518Z
sources:
  - id: openwiki-source-405a5075d4f73332943fe744
    resource: repo://src/scrum_agent/agent/chat.py
  - id: openwiki-source-914902e4449249faf24a9cac
    resource: repo://src/scrum_agent/app.py
  - id: openwiki-source-830cde46238a8d93b315add6
    resource: repo://src/scrum_agent/auth/scope.py
  - id: openwiki-source-27e16901800f813db511ebb0
    resource: repo://src/scrum_agent/config.py
  - id: openwiki-source-63008450297bd0641cd401c8
    resource: repo://src/scrum_agent/jira/client.py
  - id: openwiki-source-be1bc0914f78fb324bdde0ab
    resource: repo://src/scrum_agent/web/__init__.py
generated: { by: "copilot", at: "2026-11-27T01:15:18.518Z" }
---

# Runtime and integration boundaries

The pilot runs on one user's computer. `scrum-agent` and `python -m scrum_agent` enter through `app.py`. The `serve` command builds a `ChatService` and a FastAPI application, then starts Uvicorn on the configured loopback address. The web app renders Jinja templates and starts a report worker when report jobs are available.

## Dependencies and state

`Settings` reads `SCRUM_AGENT_` environment variables and `.env`. Jira site, user, token, project, board, and a known issue are required. Chat additionally requires model settings. PostgreSQL and embedding settings are optional for commands that do not use them. See the [README configuration guide](../../README.md#configuration) and [pilot runbook](../../docs/superpowers/runbooks/week-12-personal-pilot.md) for setup and operations.

`JiraClient` calls Jira Cloud over HTTP and uses the configured authentication mode. Central modes require a cloud ID. The client maps network, authorization, permission, and rate-limit failures to Jira errors without exposing response bodies.

When a database URL is configured, `serve` enables durable report jobs and PostgreSQL-backed ADK sessions. It also constructs retrieval when an embedding model is configured. Without a database, ADK sessions are in memory. The rendered browser transcript remains in process in either case. Chat and embeddings can send issue content to their configured external model providers.

## Scope and local access

`PilotScope` binds the client to one site, project, and board. It rejects issue keys outside the project and board IDs outside the configured board. Sprint membership is checked through the configured board's sprint listing. Jira permissions still determine what the user can read or write.

The web host setting accepts only loopback hosts. The application rejects non-GET requests whose Host or Origin fails the loopback check. Browser sessions use strict same-site cookies. This is a local single-user boundary, not a multi-user authentication system.

## Follow a workflow

- [Scoped search and chat](../workflows/search-and-chat.md) explains how live Jira reads reach a conversation.
- [Collection and sprint reports](../workflows/collection-and-reports.md) explains stored evidence and report jobs.
- [Ticket drafts and reviewed writes](../workflows/ticket-drafts-and-updates.md) explains the human approval boundary.

The relevant checks include `tests/test_config.py`, `tests/test_auth_scope.py`, `tests/test_jira_client.py`, and `tests/test_webapp.py`.
