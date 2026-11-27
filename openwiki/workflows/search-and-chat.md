---
type: workflow
title: Scoped search and chat
description: How typed filters and ADK tools retrieve Jira data and report sources in the local chat.
tags: [search, chat, jira, adk]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-27T01:15:18.518Z
sources:
  - id: openwiki-source-405a5075d4f73332943fe744
    resource: repo://src/scrum_agent/agent/chat.py
  - id: openwiki-source-46a986f697f36508a0c82e73
    resource: repo://src/scrum_agent/agent/tools.py
  - id: openwiki-source-63008450297bd0641cd401c8
    resource: repo://src/scrum_agent/jira/client.py
  - id: openwiki-source-6e4048e23ded6ddfe57d476a
    resource: repo://src/scrum_agent/search/filters.py
  - id: openwiki-source-c933acbde388ca3a9c5147c7
    resource: repo://src/scrum_agent/search/service.py
  - id: openwiki-source-0a2fb7a927d62a29f191ae67
    resource: repo://tests/test_agent_tools.py
generated: { by: "copilot", at: "2026-11-27T01:15:18.518Z" }
---

# Scoped search and chat

The CLI and chat use `SearchService` and `JiraClient` to read Jira. The [README](../../README.md#search-week-2) lists search commands and the [local chat guide](../../README.md#local-chat-week-3) covers startup.

## Search

`IssueFilters` validates and quotes filter values before compiling a JQL predicate. At least one filter is required. `JiraClient` wraps each predicate in the configured project restriction, follows Jira's page tokens, and checks returned issue keys.

`SearchService.resolve_sprint` accepts an ID, an exact name, or a unique name substring. An ambiguous reference returns candidates rather than selecting one. Status, type, and assignee filters can expand partial names using Jira metadata. If that optional lookup fails, the original exact filter remains in use.

## Run a chat turn

The web endpoint validates the message and passes it to `ChatService.run_turn`. The service runs the ADK agent with tools bound to the scoped search service. Tool failures become structured error payloads. Some report, retrieval, and update-proposal tools depend on optional services.

The service gathers source references from tool responses, not from claims in the model's answer. It records per-turn usage and limits each in-process conversation to 30 turns. An explicit story-draft request can take a direct drafting path. Database-backed ADK sessions can persist, but the web transcript and turn counters remain in process.

The agent can prepare an update proposal when the update service is configured, but it does not execute the write. [Ticket drafts and reviewed writes](ticket-drafts-and-updates.md) describes the confirmation path.

## Tests and related workflows

`tests/test_search_service.py` checks sprint ambiguity, partial-name matching, and scope. `tests/test_agent_tools.py` checks structured results and error payloads. `tests/test_agent_chat.py` checks source handling, session reset, the turn limit, and update proposals.

[Runtime and integration boundaries](../architecture/runtime.md) describes configuration and access checks. [Related-ticket retrieval](related-ticket-search.md) explains semantic search.
