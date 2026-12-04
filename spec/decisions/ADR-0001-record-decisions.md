# ADR-0001: Record specification and architecture decisions in this repository

- **Status:** Accepted
- **Date:** 2026-12-04

## Context
The requirements for SmartFuture Enterprise Apps will evolve as they are finalised. We need
a history of what changed, when, and why.

## Decision
- The specification is kept as Markdown in this repository under `spec/`.
- All changes go through pull requests; nothing is committed directly to `main`.
- Significant decisions are recorded as ADRs in `spec/decisions/`, numbered sequentially,
  with status Proposed, Accepted, Superseded or Rejected.

## Consequences
- Git history and merged PRs form the audit trail for requirement changes.
- Reviewers need GitHub access; non-technical stakeholders can review PRs in the GitHub web UI.
