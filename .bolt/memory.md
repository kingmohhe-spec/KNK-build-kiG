# Project memory

## Product intent & audience

- Business website for a South African company with physical branch locations
- Customers can request quotes and sign up for a newsletter, selecting their branch
- Branches are a core organizational concept across the site

## Brand personality & voice

- Direct, practical, cost-conscious communication
- Plain-language explanations with concrete trade-offs

## Visual design & UX direction

- React + Vite frontend
- Branch selection appears in at least two UI surfaces: quote form dropdown and newsletter sign-up dropdown
- Branch lists are likely hardcoded or semi-static in code, separate from the database rows that store opening hours

## Decisions, constraints & rationale

- Rename-in-place chosen over delete-and-recreate for branch changes — existing data (opening hours rows, historical records) and code references make renaming cheaper
- Branch data lives in both a database (opening hours: ~7 rows per branch, past quote requests, newsletter subscribers) and in code (dropdown lists in quote form and newsletter signup)
- Historical records (past quote requests, newsletter subscribers) are tagged with branch names; relabelling history vs. keeping as-is is an open decision per migration

## Open questions & assumptions

- Whether past records (quote requests, newsletter subscribers) should be relabelled when a branch name changes, or preserved with the old name for historical accuracy
- Assumption: branch names appear as string literals in code rather than being fully driven by a single branch table; changes require touching multiple spots
- Moratiwa is the new branch replacing the closing Kwamhlanga branch