---
name: Submit a new record
type: test_case
schema_version: 1
area: Approval flow
result: Not run
tested_on:
related_notes: [sample-note-alpha]
tags: [dummy]
sources:
  - {source: "Nikhil Patil", method: stated, ref: "Claude Code session, 2026-12-23", verified: false}
first_logged: 2026-12-23
last_updated: 2026-12-23
---

# Submit a new record

TEST: check that a new record goes through submit and approval.

## What is tried

Submit a new note through the AI tools, then approve it as owner.

## Expected

The request shows as waiting for approval; after approval the note is live and searchable.

## What happened


