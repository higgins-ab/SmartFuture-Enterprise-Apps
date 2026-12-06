# Integration: Odoo (accounting system)

| | |
|---|---|
| **Status** | Draft — see [ADR-0005](../decisions/ADR-0005-odoo-accounting.md); depends on OQ-023, OQ-025 |
| **Prefix** | INT |

## 1. Goal
Odoo is SmartFuture's accounting system: general ledger, tax reporting, fixed assets and
depreciation, and financial statements. SmartFuture Enterprise Apps is the system where
day-to-day operational work happens (clients, stock, rentals, service, invoicing,
reconciliation) and sends the accounting results to Odoo, so nobody re-keys them.

## 2. Division of responsibility (proposed)
| Area | Source of truth | Sent to Odoo as |
|---|---|---|
| Legal entities | This system (mirrors Odoo setup) | Mapped 1:1 to Odoo **companies** (Odoo is multi-company) |
| Clients | This system | Odoo partners (contacts), with the client number as external reference |
| Invoices and credit notes | This system (issues the qualified invoice) | Posted customer invoices / credit notes with the **same number**, lines, tax and totals |
| Payments and matches | This system (reconciliation) | Customer payments, reconciled against the invoices in Odoo |
| Bank transactions | Mizuho, via this system | Bank statement lines in Odoo, so Odoo's bank balance agrees with the bank |
| Stock valuation | This system (average cost, STK-040–048) | Journal entries for stock received, cost of goods sold, adjustments and write-offs |
| Rental fleet depreciation | **Odoo** | Rental units sent as fixed assets (STK-049); Odoo calculates depreciation |
| Chart of accounts, tax codes, journals | **Odoo** | Read by this system to set up the mappings below |

## 3. Requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| INT-009 | The integration shall use Odoo's external API with a dedicated integration user and API key per Odoo database, stored in a secrets manager. | Must | Draft |
| INT-010 | Each legal entity shall be mapped to exactly one Odoo company; nothing is posted for an entity without a mapping. | Must | Draft |
| INT-011 | Administrators shall maintain mappings from this system's tax categories, product categories, stock movement types and bank accounts to Odoo accounts, taxes and journals, per entity. | Must | Draft |
| INT-012 | Issued invoices and credit notes shall be posted to Odoo automatically, keeping the original invoice number, dates, currency, lines, tax amounts per rate and totals; Odoo must not renumber them. | Must | Draft |
| INT-013 | Approved matches shall be posted to Odoo as payments and reconciled with the corresponding invoices; a reversed match shall reverse the Odoo payment. | Must | Draft |
| INT-014 | Imported bank transactions shall be posted to the matching Odoo bank journal as statement lines. | Should | Draft |
| INT-015 | Stock movements with a value shall be summarised into journal entries (per entity, per day or per period, configurable). | Should | Draft |
| INT-016 | Rental fleet units shall be created and updated in Odoo's asset register using the data in STK-049, if the Odoo edition in use includes assets (OQ-025). | Should | Draft |
| INT-017 | Clients shall be created/updated in Odoo as partners when first invoiced, linked by client number. | Must | Draft |
| INT-018 | Every posting shall be idempotent (safe to retry) using this system's record ID as the Odoo external reference. | Must | Draft |
| INT-019 | Failed postings shall be queued, retried, and shown on an integration dashboard with the error; Finance can retry or mark resolved. | Must | Draft |
| INT-020 | A daily check shall compare totals per entity (invoiced, received, stock value) between this system and Odoo and flag differences. | Should | Draft |
| INT-021 | Once a record has been posted to Odoo, corrections shall be made in this system (credit note, match reversal, stock adjustment) and posted again, never edited directly in Odoo. | Must | Draft |

## 4. Points to confirm
- **Overlap with Odoo apps (OQ-023).** Odoo also has Invoicing, Inventory (including average
  cost valuation), Rental, Field Service and CRM apps. Using some of them could replace parts
  of this system. Decide the boundary before building.
- **Edition and hosting (OQ-025).** Odoo Online, Odoo.sh or self-hosted, and Community or
  Enterprise, affect which apps (for example, assets) and API access are available, and the
  cost. Confirm with Odoo or the implementation partner.
- **Japanese localisation.** Confirm the Japanese chart of accounts and consumption tax setup
  in Odoo with SmartFuture's accountant.
