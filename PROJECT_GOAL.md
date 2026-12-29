# PublicGraph-USA

**DRAFT: needs John confirmation**

## Goal

Make the provenance of a public-data record reproducible before considering expansion.

## Who it is for

Maintainers and reviewers checking data origin and quality.

## Status now

**Paused · December 28, 2026.** The default branch contains a source registry and recipe implementation. This file preserves the pause.

## Done means

- [ ] A reviewer can trace each field in one permitted fixture to its source and acquisition recipe.
- [ ] Two offline runs yield the same normalized fields and confidence evidence.
- [ ] A missing source assertion or invalid recipe is rejected and reported.

## Steps left, in order

1. Wait for an explicit decision to resume.
2. If resumed, reconcile the registry with the documented recipe format.
3. Replay the fixture twice and review negative cases before considering expansion.

## Blockers and what only John can do

Only the owner can lift the pause and approve scope. No restart is implied.

## Out of scope

Bulk collection, live ingestion, personal profiles and commercial decisions.

## Hard limits

Use permitted synthetic examples only. Never commit private information or credentials.

## Sources used

Prior root goal on main, docs/ARCHITECTURE.md, src/publicgraph/recipes.py, src/publicgraph/runner.py, PR #1 and the December 28 pause direction.
