---
type: workflow
title: Ticket drafts and reviewed writes
description: How ticket drafts, quality checks, approvals, and Jira writes are separated.
tags: [tickets, approvals, jira, safety]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-27T01:15:18.518Z
sources:
  - id: openwiki-source-9e11e302c6e726279436ae7c
    resource: repo://src/scrum_agent/drafting/draft.py
  - id: openwiki-source-6dfe5a8db0ea22bfc29ce527
    resource: repo://src/scrum_agent/ticketing/approvals.py
  - id: openwiki-source-241eb7219b0d5d2d943bb841
    resource: repo://src/scrum_agent/ticketing/updates.py
  - id: openwiki-source-be1bc0914f78fb324bdde0ab
    resource: repo://src/scrum_agent/web/__init__.py
generated: { by: "copilot", at: "2026-11-27T01:15:18.518Z" }
---

# Ticket drafts and reviewed writes

Drafting and review do not write to Jira. `build_draft` uses versioned Story, Bug, and Task templates. Missing required or team-policy fields become questions. Some Story defaults are labeled proposals and require confirmation before the draft is ready. `review_ticket_fields` reports mandatory gaps separately from advisory suggestions and does not assign a score.

## Create a ticket

The local ticket API requires a database-backed approval service and an approval session. `TicketApprovalService` freezes the create payload with a hash and correlation marker. Approval records the hash, approver, and a 15-minute expiry. Execution checks those values and returns a prior execution instead of creating the ticket again.

The service validates Jira create fields, creates the issue, and reads it back. If a Jira error leaves the create outcome uncertain, it searches for the correlation marker instead of retrying the create. If no matching issue is found, the result is `outcome_unknown`.

## Update a ticket

`TicketUpdateService` reads the current issue and freezes a diff of changed fields. An approval binds the approver to the payload hash and expires after 15 minutes. Execution rereads the issue and rejects the update as `rejected_stale` if a reviewed field changed. It sends only the reviewed fields and verifies their values after the write. A Jira error triggers a read-back to reconcile whether the update landed.

In chat, the model can propose a diff but cannot approve or execute it. The review card's confirmation token is tied to the browser conversation and can be used once. Separate local API endpoints also expose the approval and execution steps. Jira does not provide an atomic precondition for this update path, so an external edit between the last read and the write can still be overwritten.

The [README](../../README.md#reviewed-updates-week-9) lists the API flow. [ADR-0003](../../docs/decisions/0003-ticket-quality-and-confirmed-updates.md) records the proposed design and its constraints.

## Tests and related workflows

`tests/test_ticketing.py` covers exact-payload creation and uncertain outcomes. `tests/test_ticketing_updates.py` covers stale edits, read-back verification, and approval reuse. `tests/test_webapp.py` checks the confirmation token and local API session requirements.

[Scoped search and chat](search-and-chat.md) explains how proposals enter the conversation. [Related-ticket retrieval](related-ticket-search.md) explains optional suggestions attached to drafts.
