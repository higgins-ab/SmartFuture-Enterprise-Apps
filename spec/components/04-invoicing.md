# Invoicing

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | INV |

## 1. Purpose
Creates, issues and tracks invoices and credit notes for sales, rentals and service work,
and turns each issued invoice into an **expected payment** for Reconciliation. It is not a
general ledger: the books are kept in the accounting package (Odoo at launch), reached only through the accounting connector ([ADR-0005](../decisions/ADR-0005-accounting-connector.md)).

## 2. Users and use cases
| Role | Can do |
|---|---|
| Finance staff | Create, review, issue, cancel and credit invoices; run rental billing; chase overdue |
| Sales / account staff | View invoices and payment status for their clients |

## 3. Functional requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| INV-001 | The system shall create draft invoices from unbilled sales, rental periods and billable service records, grouped per client. | Must | Draft |
| INV-002 | The system shall let finance staff create manual invoices with free-text or catalogue lines. | Must | Draft |
| INV-003 | Invoice lines shall take list prices from the catalogue price lists as at the supply date (CAT-017); changes are made as discounts (CAT-018) or, by authorised users, as a price override with a reason, which is audited. | Must | Draft |
| INV-024 | Invoices shall show list price, discount and net amount per line where a discount applies, and invoice-level discounts as separate lines; consumption tax shall be calculated on the amounts after discount. | Must | Draft |
| INV-026 | When *invoice approval before issue* is switched on for an entity (CFG registry), invoices above the configured amount shall need approval by a second authorised user before issue. | Should | Draft |
| INV-025 | An invoice containing a discount above the issuing user's limit (CAT-019) shall not be issued until approved, or until the discount is reduced to within the limit if approval is switched off; the approver and time are recorded. | Must | Draft |
| INV-004 | The system shall calculate tax from each line's tax category and the client's tax status. For Japan, consumption tax shall be calculated on the total per tax rate per invoice, with rounding applied once per rate (rounding method configurable: round down / half up / up). | Must | Draft |
| INV-018 | Japanese invoices shall meet the qualified invoice (適格請求書) requirements: SmartFuture's registration number (T + 13 digits), transaction dates, line descriptions with reduced-rate items marked, subtotal per tax rate, applicable tax rates, consumption tax amount per rate, and the recipient's name. | Must | Draft |
| INV-019 | Credit notes issued against Japanese invoices shall meet the qualified return invoice (適格返還請求書) requirements. | Must | Draft |
| INV-005 | On issue, the invoice shall receive a sequential, gap-free number from the issuing entity's number series and become read-only. | Must | Draft |
| INV-021 | Each invoice and credit note shall be issued by exactly one legal entity, using that entity's legal name, address, tax registration, letterhead, bank details and tax rules. | Must | Draft |
| INV-022 | Invoices between two group entities (intercompany) shall be supported later (OQ-020); until then the system shall prevent invoicing a client record that represents another group entity. | Could | Draft |
| INV-006 | The system shall generate an invoice PDF in the issuing entity's layout, in **Japanese or English** (per client account setting, default Japanese; bilingual layout optional), including bank transfer details and a unique **payment reference** short enough to fit in a Japanese bank transfer's remitter field. | Must | Draft |
| INV-027 | When the *bank transfer fee paid by* setting is Client (the default, CFG registry), invoices shall state that the client bears the bank transfer fee (振込手数料), in the invoice's language. | Must | Draft |
| INV-020 | Each invoice shall be in a single currency, defaulting to the client's billing currency; amounts shall be shown with that currency's symbol and decimal rules (JPY: no decimals). | Must | Draft |
| INV-007 | The system shall email the invoice PDF to the client's invoice recipients, with the email text in the invoice's language, and record when it was sent. | Should | Draft |
| INV-023 | Each client account shall have a document language (Japanese or English) used for invoices, credit notes, statements and reminders. | Must | Draft |
| INV-008 | Issued invoices can only be corrected by a credit note (full or partial), never edited or deleted. | Must | Draft |
| INV-009 | Issuing an invoice shall create an expected payment (amount, currency, due date from payment terms, payment reference). With the default terms, the due date is the last day of the month after the invoice date's month (e.g. an invoice dated 10 January is due 28 or 29 February). | Must | Draft |
| INV-010 | Invoice status shall follow: Draft → Issued → Part-paid → Paid, or Cancelled / Credited; updated from Reconciliation matches. | Must | Draft |
| INV-011 | The system shall run rental billing in batch for a chosen period, producing draft invoices for review before issue. | Must | Draft |
| INV-012 | The system shall show an aged debtors view (current, 1–30, 31–60, 61–90, 90+ days overdue), per entity and currency, with a group total in the group reporting currency. | Should | Draft |
| INV-013 | The system shall produce payment reminder emails for overdue invoices, triggered manually or on a schedule. | Could | Draft |
| INV-014 | The system shall produce an accounting document for every issued invoice and credit note, for sending to the accounting package through the accounting connector (see [accounting integration](../integrations/accounting.md)). | Must | Draft |
| INV-015 | The system shall support client statements listing invoices, credits and payments over a period. | Could | Draft |
| INV-016 | The system shall support monthly consolidated invoicing per client (one invoice per closing date covering all items in the period), a common practice in Japan. | Should | Draft |
| INV-017 | Issued invoices and credit notes shall be stored as electronic records meeting Japan's Electronic Books Maintenance Act (電子帳簿保存法) requirements for searchability and tamper-evidence. | Must | Draft |

## 4. UI
- **Invoice list:** filter by status, client, date, overdue.
- **Billing run:** select period → preview drafts → issue selected.
- **Invoice editor / viewer** with PDF preview, send, credit.
- **Aged debtors** dashboard.

## 5. Interfaces
**Provides:** invoice API; expected payments API (open items for a client / all).
**Publishes:** InvoiceIssued, InvoiceCancelled, CreditNoteIssued, InvoiceStatusChanged.
**Consumes:** AssetSold, RentalPeriodDue, ServiceRecorded, PaymentMatched, MatchReversed.
**Depends on:** Client, Catalogue, Asset, Platform (PDF, email).

## 6. Data
Invoice, Invoice line, Credit note, Expected payment. See [data model](../data-model.md).

## 7. Open questions
OQ-008 (confirm invoice and retention rules with tax adviser).
