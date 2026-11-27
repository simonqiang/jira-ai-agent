---
type: workflow
title: Related-ticket retrieval
description: How indexed Jira snapshots become permission-checked related-ticket suggestions.
tags: [retrieval, embeddings, jira, permissions]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-27T01:15:18.518Z
sources:
  - id: openwiki-source-46a986f697f36508a0c82e73
    resource: repo://src/scrum_agent/agent/tools.py
  - id: openwiki-source-63008450297bd0641cd401c8
    resource: repo://src/scrum_agent/jira/client.py
  - id: openwiki-source-d9235357142a2f70f998f072
    resource: repo://src/scrum_agent/retrieval/chunking.py
  - id: openwiki-source-fce3e13076861a53fa428c45
    resource: repo://src/scrum_agent/retrieval/service.py
  - id: openwiki-source-99b4caaf9b12b2e2b6685db1
    resource: repo://src/scrum_agent/storage/repository.py
  - id: openwiki-source-eb1ea4dcdc5fa6292c57c6d2
    resource: repo://tests/test_eval_week11.py
generated: { by: "copilot", at: "2026-11-27T01:15:18.518Z" }
---

# Related-ticket retrieval

Related-ticket search uses collected snapshots, PostgreSQL, and an OpenAI-compatible embedding endpoint. The [README](../../README.md#related-ticket-search-week-10) documents configuration and commands. The configured provider receives the text sent for embedding.

## Index snapshots

`RetrievalService.reindex` reads live snapshots. `build_chunks` creates a summary chunk and description blocks based on Atlassian Document Format, retaining the nearest heading. Long blocks are split. The index records source revision and embedding model, so unchanged issue revisions with the same model can be skipped. Orphaned chunks are pruned.

## Search and revalidate

`RetrievalService.search` embeds a nonblank query and combines vector and full-text results. It drops candidates below the similarity floor and rechecks remaining issue keys through a scoped live Jira search. A candidate missing from Jira is marked `revoked_or_deleted`; a revision mismatch is marked `stale`. The service deletes chunks for both cases and does not return their text as hits.

The chat tool can return related tickets. Drafting can attach up to three suggestions, but suggestion text is separate from the draft. A similar ticket is not proof of duplication. The service reports duplicate keys based on Jira issue links. `SCRUM_AGENT_SUGGESTIONS_ENABLED=false` disables suggestions without disabling drafting.

## Tests and related workflows

`tests/test_retrieval.py` covers chunking, reindexing, no-match behavior, and stale or revoked sources. `tests/test_eval_week11.py` checks the labeled retrieval cases and that suggestion text does not enter drafts.

[Collection and sprint reports](collection-and-reports.md) describes the snapshot source. [Ticket drafts and reviewed writes](ticket-drafts-and-updates.md) describes how drafts are prepared.
