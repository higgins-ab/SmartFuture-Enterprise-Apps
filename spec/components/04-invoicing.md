# Invoicing

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | INV |

## 1. Purpose
Creates, issues and tracks invoices and credit notes for sales, rentals and service work,
and turns each issued invoice into an **expected payment** for Reconciliation. It is not a
general ledger (see OQ-007 for accounting export).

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
| INV-003 | Invoice lines shall take prices from the catalogue as at the supply date; staff may override with a reason, which is audited. | Must | Draft |
| INV-004 | The system shall calculate tax per line from the item's tax category and the client's tax status, and show tax totals per rate. | Must | Draft |
| INV-005 | On issue, the invoice shall receive a sequential, gap-free number and become read-only. | Must | Draft |
| INV-006 | The system shall generate an invoice PDF in SmartFuture's layout, including bank details and a unique **payment reference**. | Must | Draft |
| INV-007 | The system shall email the invoice PDF to the client's invoice recipients and record when it was sent. | Should | Draft |
| INV-008 | Issued invoices can only be corrected by a credit note (full or partial), never edited or deleted. | Must | Draft |
| INV-009 | Issuing an invoice shall create an expected payment (amount, currency, due date from payment terms, payment reference). | Must | Draft |
| INV-010 | Invoice status shall follow: Draft → Issued → Part-paid → Paid, or Cancelled / Credited; updated from Reconciliation matches. | Must | Draft |
| INV-011 | The system shall run rental billing in batch for a chosen period, producing draft invoices for review before issue. | Must | Draft |
| INV-012 | The system shall show an aged debtors view (current, 1–30, 31–60, 61–90, 90+ days overdue). | Should | Draft |
| INV-013 | The system shall produce payment reminder emails for overdue invoices, triggered manually or on a schedule. | Could | Draft |
| INV-014 | The system shall export invoices, credit notes and payments for the accounting system. | Should | Draft |
| INV-015 | The system shall support client statements listing invoices, credits and payments over a period. | Could | Draft |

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
OQ-005 (currencies, tax), OQ-007 (accounting system), OQ-008 (invoice legal requirements).
