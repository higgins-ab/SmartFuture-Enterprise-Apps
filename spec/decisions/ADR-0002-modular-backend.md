# ADR-0002: Build the backend as a modular monolith, split into services later if needed

- **Status:** Accepted (2026-12-27)
- **Date:** 2026-12-04

## Context
The brief describes separate backend services for each area (clients, catalogue, assets,
invoicing, reconciliation). The system is small-scale (tens of users) and likely maintained
by a small team. Fully separate deployable microservices add operational cost: multiple
deployments, network calls, distributed transactions, and monitoring.

## Decision
- Implement each area as a **separate module** with its own API, its own data (own schema
  or table set), and events between modules, exactly as described in `architecture.md`.
- **Deploy them together** as one backend application with one database, initially.
- The bank integration and AI matching run as background jobs within the same deployment. The
  AI model they call runs separately on the Mac mini ([ADR-0009](ADR-0009-local-ai.md)).
- Keep module boundaries strict (no cross-module table access) so any module can later be
  extracted into its own service if scale or team structure requires it.

## Alternatives considered
- **Separate microservices from day one:** clean isolation, but higher cost and complexity
  than the scale justifies.
- **Single unstructured application:** simplest at first but hard to split or reason about later.

## Consequences
- Lower hosting and operational cost; simpler local development and testing.
- Discipline needed to keep module boundaries; enforce with code structure and tests.
