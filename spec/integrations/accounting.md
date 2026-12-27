# Integration: accounting system (Odoo first)

| | |
|---|---|
| **Status** | Draft — see [ADR-0005](../decisions/ADR-0005-accounting-connector.md); Odoo plan details depend on OQ-025 |
| **Prefix** | INT |

## 1. Goal
The accounting package (Odoo at launch) keeps SmartFuture's books: general ledger, tax
reporting, fixed asset depreciation and financial statements. This system sends it the
accounting results of day-to-day work, so nobody re-keys them. The design must let
SmartFuture **replace Odoo with another package** by writing a new connector, with no change to
the business components.

```mermaid
flowchart LR
  subgraph This system
    INV[Invoicing] --> AD[(Accounting documents<br/>own format, kept permanently)]
    REC[Reconciliation] --> AD
    STK[Inventory] --> AD
    AD --> CON{{Accounting connector interface}}
  end
  CON --> ODOO[Odoo connector] --> O[(Odoo)]
  CON -.-> OTHER[Future package connector] -.-> X[(Other package)]
  CON --> FILE[File export<br/>CSV] --> F[(Files)]
```

## 2. Accounting documents (this system's own format)
| Document | Produced by | Content (summary) |
|---|---|---|
| Posted invoice | Invoicing | entity, number, client (number, names, tax registration), dates, currency, lines with account category and tax category, tax per rate, totals |
| Posted credit note | Invoicing | as invoice, plus the original invoice number |
| Payment received | Reconciliation | entity, bank account, date, amount, currency, invoices settled and amounts, fees written off |
| Payment reversed | Reconciliation | the reversed payment and reason |
| Bank statement line | Reconciliation | entity, bank account, booking date, amount, currency, counterparty, reference |
| Stock value entry | Inventory | entity, date, movement type, product category, quantity, value at average cost |
| Fixed asset record | Inventory | rental unit: serial number, product, entity, cost, date first rented, status, date retired/written off (STK-049) |

Codes in documents are **this system's own** (client number, product category, tax category,
movement type, bank account code). Mapping to a package's accounts, taxes and journals is done
only in the connector's configuration.

## 3. Requirements

### 3.1 Package-neutral (apply to every connector)
| ID | Requirement | Priority | Status |
|---|---|---|---|
| INT-009 | Business components shall produce accounting documents in this system's own versioned format (section 2) and shall not call any accounting package directly or store package-specific identifiers. | Must | Draft |
| INT-010 | Accounting documents shall be stored permanently in this system, with their delivery status per connector. | Must | Draft |
| INT-011 | Each legal entity shall be configured with one active accounting connector and target (e.g. an Odoo company); nothing is sent for an entity without one. | Must | Draft |
| INT-012 | Administrators shall maintain, per entity and connector, mappings from this system's codes (tax categories, product categories, movement types, bank accounts) to the package's accounts, taxes and journals. Unmapped codes block sending and are reported. | Must | Draft |
| INT-013 | Invoices and credit notes shall be sent with their original number, dates, currency, lines, tax per rate and totals; the package must not renumber them. | Must | Draft |
| INT-014 | Payments received and reversed shall be sent so the package can mark the related invoices paid or unpaid. | Must | Draft |
| INT-015 | Bank statement lines shall be sent so the package's bank balance agrees with the bank. | Should | Draft |
| INT-016 | Stock value entries shall be sent summarised per entity, per day or per period (configurable). | Should | Draft |
| INT-017 | Fixed asset records for rental units shall be sent for depreciation in the package. | Should | Draft |
| INT-018 | Sending shall be idempotent (safe to retry), using this system's document ID as the reference in the package. | Must | Draft |
| INT-019 | Failed sends shall be queued, retried, and shown on an integration dashboard with the error; Finance can retry or mark resolved. | Must | Draft |
| INT-020 | A daily check shall compare totals per entity (invoiced, received, stock value) between this system and the package and flag differences. | Should | Draft |
| INT-021 | Once sent, corrections shall be made in this system (credit note, payment reversal, stock adjustment) and sent again, never edited directly in the package. | Must | Draft |
| INT-022 | The only data read from the package shall be set-up lists (accounts, taxes, journals) for building mappings. No business rule shall depend on data read back from the package. | Must | Draft |
| INT-023 | Adding a new accounting package shall require only a new connector and its mappings, with no change to Invoicing, Reconciliation or Inventory. | Must | Draft |
| INT-024 | When switching package, the system shall be able to re-send or export the full history of accounting documents for a chosen period. | Should | Draft |
| INT-025 | A generic file export (CSV journal entries and documents) shall be available for any entity as a fallback or for packages without a connector. | Should | Draft |

### 3.2 Odoo connector (first connector)
| ID | Requirement | Priority | Status |
|---|---|---|---|
| INT-026 | The Odoo connector shall target **Odoo 20, Enterprise edition, on Odoo Online** (Odoo's own cloud service), using the external API that version supports (newer Odoo versions introduce a JSON-2 API and phase out the older XML-RPC/JSON-RPC endpoints: confirm which to use), with a dedicated integration user and API key per Odoo database, stored in a secrets manager. | Must | Draft |
| INT-027 | The connector shall map each legal entity to one Odoo company, posted invoices/credit notes to Odoo customer invoices/credit notes, payments to Odoo payments reconciled to those invoices, bank lines to the Odoo bank journal, stock value entries to journal entries, and fixed asset records to Odoo's asset register where the edition includes it (otherwise via file export). | Must | Draft |
| INT-029 | The Odoo connector shall run entirely outside Odoo (Odoo Online does not allow installing custom code modules); no custom Odoo module shall be required. | Must | Draft |
| INT-030 | Because Odoo Online upgrades its databases on Odoo's schedule, the connector shall be tested against each new Odoo version in a test database before the production upgrade, and shall alert administrators on unexpected API errors. | Must | Draft |
| INT-031 | The Odoo database shall be hosted in Odoo's **Singapore** region. Personal data sent to it shall be limited to what posting needs (INT-028), and transfer outside Japan shall meet APPI rules (NFR-015, OQ-035). | Must | Draft |
| INT-028 | The connector shall create or update Odoo partners from client data in documents, as needed for posting only; client master data stays in this system. | Must | Draft |

## 4. Points to confirm
- **Odoo set-up (OQ-025):** Odoo 20 Enterprise on Odoo Online. Still to confirm with Odoo:
  that SmartFuture's subscription plan includes external API access (Odoo's version 18
  documentation limits it to **Custom** plans; confirm for version 20), that the asset register is available for rental units, any API
  rate limits, how test databases are provided before upgrades, and which API version to use.
  This system does not depend on any Odoo app beyond accounting.
- **Data location (OQ-035):** Odoo Online has no Japan region. The Singapore region is chosen.
  Odoo's privacy policy (read 2026-12-27) lists backups in France, the Netherlands and Canada
  for that region, and says backup locations cannot be chosen.
- **Japanese chart of accounts and consumption tax set-up** in Odoo, with SmartFuture's
  accountant.
