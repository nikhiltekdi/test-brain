# Conventions — Brain Testing Health (sandbox)

## Scope

A throwaway sandbox for testing the brain platform: change requests,
approvals, conflicts, search and the GitHub sync to `nikhiltekdi/test-brain`.
It holds only made-up test content. It does **not** hold personal
information, real health or patient data, client material, or anything
that should be relied on. Anything worth keeping belongs in a real brain.

## Schema version

Current schema version: **1**

- **v1** (2026-12-23): Initial schema — notes, test_cases.

## Entity types

| Folder | What one entry is |
|---|---|
| `notes/` | A free-form test note |
| `test_cases/` | One platform behaviour checked, with its result |

## Slugs

Lowercase, hyphenated, from the name (`approval-partial-merge`).

## Dates

YYYY-MM-DD. `tested_on` is when a test case was last run; `first_logged`
and `last_updated` are bookkeeping only.

## Provenance

`sources` entries are `{source, method, ref, verified}`; in this sandbox
`method` is usually `stated` (who asked for the test, and where).

## Rules

1. **No real data.** No personal information, patient data, credentials or tokens.
2. **Mark tests as tests.** Summaries start with "TEST".
3. **Read before writing.** Never overwrite a file you have not read.
4. **Don't invent vocabulary.** Add terms to `SCHEMA.yml` vocabularies first.
