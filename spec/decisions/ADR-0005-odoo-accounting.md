# ADR-0005: Use Odoo as the accounting system; this system posts to it

- **Status:** Proposed
- **Date:** 2026-12-07

## Context
SmartFuture intends to use Odoo for accounting (answer to OQ-007). This system already
issues invoices, reconciles payments and values stock, so the two must not both do the same
job, and figures must agree.

## Decision (proposed)
- **Odoo** holds the general ledger, tax reporting, fixed assets and depreciation, and
  financial statements, plus the chart of accounts, taxes and journals.
- **SmartFuture Enterprise Apps** is the source of truth for clients, catalogue, stock,
  customer assets, rentals, service, invoices and reconciliation.
- Data flows **one way, from this system to Odoo**, apart from reading Odoo's accounting setup
  for mappings. Details: [integrations/odoo.md](../integrations/odoo.md).
- Each legal entity maps to one Odoo company.

## Alternatives considered
- **Use Odoo apps for more of the system** (Invoicing, Inventory, Rental, CRM), building only
  what Odoo lacks. Fewer things to build and one database, but less control over the
  Japan-specific invoicing, AI reconciliation and Mizuho integration, and the result depends on
  Odoo's data model and upgrades. Not rejected: to be assessed in OQ-023.
- **File export/import into Odoo:** simpler, but manual and error-prone.

## Consequences
- An integration component with mappings, a retry queue and a daily totals check is needed.
- Invoices must keep the same number in both systems.
