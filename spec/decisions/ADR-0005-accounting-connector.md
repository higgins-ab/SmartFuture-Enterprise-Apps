# ADR-0005: Accounting system behind a replaceable connector (Odoo first)

- **Status:** Proposed
- **Date:** 2026-12-07

## Context
SmartFuture intends to use Odoo for accounting (answer to OQ-007), but may move to a
different accounting package in future. The system must not depend on features specific to
Odoo, and changing package must not require changes to the business components.

## Decision (proposed)
1. **Build all business functions in this system.** Clients, catalogue, stock and
   valuation, customer assets, rentals, service, invoicing and reconciliation are built
   here. Odoo's own Invoicing, Inventory, Rental, Field Service and CRM apps are **not**
   used (answer to OQ-023).
2. **The accounting package only keeps the books**: general ledger, tax reporting, fixed
   asset depreciation and financial statements. Every package does these, so none of them is
   tied to Odoo.
3. **This system defines its own accounting interface.** Business components produce
   *accounting documents* in this system's own format: posted invoice, posted credit note,
   payment received, bank statement line, stock value entry, fixed asset record. They never
   call Odoo directly and never use Odoo identifiers.
4. **A connector per package** translates those documents into the package's API. The
   **Odoo connector** is the first. Moving to another package means writing a new connector
   and setting up its mappings; nothing else changes.
5. **This system keeps a complete record** of every accounting document it has produced, so
   history can be re-sent to a new package or exported to files.
6. Information only goes **from this system to the accounting package**. The one exception is
   reading set-up lists (accounts, tax codes, journals) to build the mappings. No business
   rule depends on data read back from the package.

The same principle applies to every external system: see `architecture.md` §2.

## Alternatives considered
- **Use Odoo apps for more of the system:** less to build, but SmartFuture would be locked
  into Odoo's data model and upgrades, and changing package would mean rebuilding those
  functions. Rejected.
- **Integrate directly with Odoo's data model:** quicker at first, but every component would
  have to change if the package changes. Rejected.
- **File export only:** package-neutral, but manual. A generic file export is kept as a
  fallback (INT-025).

## Consequences
- More is built in-house than with an Odoo-centred approach.
- A clear, versioned accounting document format must be specified and maintained.
- Changing accounting package is a contained project: a new connector, mappings, and a
  reconciliation of opening balances.
