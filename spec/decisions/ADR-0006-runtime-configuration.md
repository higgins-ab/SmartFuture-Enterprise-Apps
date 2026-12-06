# ADR-0006: Business policies and structure are run-time configuration

- **Status:** Proposed
- **Date:** 2026-12-07

## Context
Many requirements depend on choices that differ between companies or will change over time:
how many companies and locations exist, whether discount limits apply, approval thresholds,
optional features. Building these into code would mean a new release for each change and
would make adding a company or warehouse a development task.

## Decision (proposed)
- Structure (legal entities, countries, stock locations, bank accounts) and business
  policies (limits, thresholds, approvals, defaults, optional features) are **settings**,
  maintained at run time in a separate **Configuration console** ([component](../components/08-configuration.md)).
- Settings are typed, validated, scoped (group → country → entity → location, plus role),
  effective-dated, audited, and sensitive ones need a second approver.
- Components read settings through a settings API and never hard-code a value that is in the
  settings registry.
- **Legal requirements are not settings.** Behaviour required by law in a jurisdiction is
  fixed for entities in that jurisdiction and shown as such in the console.
- When a requirement says "configurable", the registry entry is the place to record its
  scope and default.

## Alternatives considered
- **Hard-code now, make configurable later:** quicker to start, but each company or policy
  change needs a release, and the retrofit touches every component.
- **Everything configurable, including legal rules:** maximum flexibility but makes it
  possible to issue non-compliant invoices. Rejected.

## Consequences
- A settings service, console, validation rules and an audit trail must be built.
- Testing must cover the main combinations of feature switches.
- Open questions about policy values (e.g. discount limits, approval thresholds) no longer
  block the design: they become default values to agree before go-live.
