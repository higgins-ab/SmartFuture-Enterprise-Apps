# CLAUDE.md — how to maintain this repository

This repository holds the **specification** for SmartFuture Enterprise Apps. There is no
application code yet. All spec content lives under `spec/`.

## Workflow
- Never commit to `main` directly. Every change goes on a branch and through a pull request.
- One logical change per PR (e.g. "Agree invoicing numbering rules"), so the PR history
  reads as a decision log.
- When a requirement changes, update every file that references it in the same PR
  (component file, `spec/data-model.md`, `spec/architecture.md`, interfaces).
- When an open question is answered, move it to the "Answered" table in `spec/open-questions.md`, apply the
  answer to the relevant files, and mention the question ID in the PR description.
- Significant design choices get an ADR in `spec/decisions/` (copy the format of ADR-0001).

## Requirement conventions
- Requirement IDs are `<PREFIX>-<NNN>` and are **never reused or renumbered**. Retired
  requirements stay in the table with status `Withdrawn`.
- Prefixes: `CLI` clients, `CAT` catalogue, `AST` customer assets, `STK` warehouse stock/inventory, `INV` invoicing,
  `REC` reconciliation, `PLT` platform/cross-cutting, `CFG` configuration, `MOB` mobile apps, `POR` client portal, `SCH` scheduling, `NFR` non-functional, `INT` integrations.
- Each requirement row has: ID, requirement (one testable "shall" statement), priority
  (MoSCoW: Must / Should / Could / Won't), status.
- Status values: `Draft` → `Proposed` → `Agreed`. Use `Withdrawn` for removed items.
- Write requirements as observable behaviour, not implementation.
- Insert a new requirement next to related ones if useful, but give it the next free number
  for its prefix (no `a`/`b` suffixes).

## Business context to respect
- Japan-first (JPY, consumption tax, qualified invoices, APPI), but never hard-code country,
  currency, tax rate, time zone or locale: see `spec/decisions/ADR-0003-multi-currency-multi-location.md`.
- Multi-entity: every new transactional record or requirement must say which legal entity
  owns it, or that it is group-wide: see `spec/decisions/ADR-0004-multi-entity.md`.
- Bilingual: anything users or clients read must be available in English and Japanese.
- The books are kept in the accounting package (Odoo at launch); do not add general-ledger
  features here. Never write a requirement that depends on Odoo-specific features: external
  products (accounting, bank, AI, email, identity) are reached only through connectors
  defined by this system (`spec/decisions/ADR-0005-accounting-connector.md`, `spec/architecture.md` §2).

## Configuration
- Before adding a limit, threshold, approval rule, default or optional feature, add it to the
  settings registry in `spec/components/08-configuration.md` (scope, type, default) and refer
  to it from the requirement. Legal requirements are never settings.
- When the user says something "should be configurable", treat it as a registry entry.

## Style
- Markdown only; diagrams in Mermaid fenced blocks so GitHub renders them.
- New component files start from `spec/templates/component-template.md`.
- Unknowns are written as `OQ-NNN` entries in `spec/open-questions.md`, never guessed.
