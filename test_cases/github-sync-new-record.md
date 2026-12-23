---
name: New record appears in GitHub
type: test_case
schema_version: 1
area: GitHub sync
result: Not run
tested_on:
related_notes: [sample-note-beta]
tags: [dummy]
sources:
  - {source: "Nikhil Patil", method: stated, ref: "Claude Code session, 2026-12-23", verified: false}
first_logged: 2026-12-23
last_updated: 2026-12-23
---

# New record appears in GitHub

TEST: check that an approved record is written to the GitHub repo.

## What is tried

Approve a new note, then look for it in `nikhiltekdi/test-brain` on `main`.

## Expected

The file appears in the repo with the same content shortly after approval.

## What happened


