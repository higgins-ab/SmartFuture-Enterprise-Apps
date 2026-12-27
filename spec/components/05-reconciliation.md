# Payment reconciliation

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | REC |

## 1. Purpose
Brings in bank statement transactions, matches incoming payments to expected payments
(issued invoices), and updates invoice payment status. Uses deterministic rules first and
an AI model to suggest matches for what the rules cannot resolve. **A person approves every
AI suggestion** before it affects an invoice.

## 2. Users and use cases
| Role | Can do |
|---|---|
| Finance staff | Import statements, review and approve matches, match manually, reverse matches, handle exceptions |
| Administrator | Configure bank accounts, matching rules, AI settings |

## 3. Functional requirements

### 3.1 Bank data
| ID | Requirement | Priority | Status |
|---|---|---|---|
| REC-001 | The system shall fetch transactions automatically from Mizuho Bank through Mizuho's API (see [integration](../integrations/mizuho-bank.md)). | Should | Draft |
| REC-002 | As a fallback (API outage, historical backfill), the system shall import bank statement files uploaded by staff, in the formats Mizuho provides. | Should | Draft |
| REC-003 | The system shall prevent duplicate import of the same transaction (by bank transaction ID, or by date + amount + reference hash). | Must | Draft |
| REC-004 | The system shall support more than one bank account, each belonging to one legal entity and having one currency (JPY at launch). | Must | Draft |
| REC-025 | A bank transaction shall only be matched to expected payments of the legal entity that owns the bank account. A payment received by the wrong entity shall be flagged as an exception. | Must | Draft |
| REC-005 | Imported transactions shall be immutable; corrections are made through matches, not by editing bank data. | Must | Draft |

### 3.2 Matching
| ID | Requirement | Priority | Status |
|---|---|---|---|
| REC-010 | The system shall automatically match a credit to an expected payment when the payment reference and amount both match exactly. | Must | Draft |
| REC-011 | The system shall support configurable rules (e.g. invoice number in reference text, known payer name + exact amount). | Should | Draft |
| REC-012 | For transactions not matched by rules, the system shall request AI suggestions, providing the transaction details and candidate open expected payments. | Must | Draft |
| REC-013 | Each AI suggestion shall include the proposed match (one-to-one, one-to-many or many-to-one), a confidence level and a plain-language reason, in the user's language (English or Japanese). | Must | Draft |
| REC-014 | AI suggestions shall never be applied without explicit approval by a finance user. | Must | Draft |
| REC-015 | The system shall support partial payments, overpayments and one payment covering several invoices, recording the amount allocated to each. | Must | Draft |
| REC-022 | A transaction shall only be matched to expected payments in the same currency; cross-currency matching is out of scope until needed. | Must | Draft |
| REC-023 | The system shall handle short payments where the client deducted the bank transfer fee (振込手数料), even though clients are expected to pay the fee (INV-027): the shortfall stays outstanding and is flagged, unless staff write it off as a fee within a configurable limit (default ¥0, so no write-off). | Must | Draft |
| REC-016 | The system shall let users match manually, searching open expected payments by client, amount, invoice number or date. | Must | Draft |
| REC-017 | The system shall let users reverse a match, restoring invoice status, with the reason audited. | Must | Draft |
| REC-018 | The system shall record for each match: method (rule / AI / manual), who approved it and when, and the AI confidence and reason if applicable. | Must | Draft |
| REC-024 | Payer names shall be compared after normalising Japanese text (full-width/half-width kana, company-type abbreviations such as カ) / (カ, spacing). | Must | Draft |
| REC-019 | Approved AI matches where the payer name was new shall offer to save that name to the client's known payer names (CLI-010). | Should | Draft |
| REC-020 | The system shall classify unmatched items as exceptions (unknown payer, amount mismatch, duplicate payment, non-customer receipt) for follow-up. | Should | Draft |
| REC-021 | The system shall report match rates (rule vs AI vs manual) and AI suggestion acceptance rate. | Could | Draft |

### 3.3 AI usage constraints
| ID | Requirement | Priority | Status |
|---|---|---|---|
| REC-030 | Only the data needed to match (amounts, dates, reference text, payer name, client names, invoice numbers) shall be sent to the AI model, local or hosted; no full contact details or bank account numbers. | Must | Draft |
| REC-035 | By default the AI model shall run on SmartFuture's own hardware, with no matching data sent to an outside provider ([ADR-0009](../decisions/ADR-0009-local-ai.md)). Using a hosted provider shall require a sensitive setting change (CFG-007). | Must | Draft |
| REC-031 | Any outside AI provider shall be used under terms that do not allow training on SmartFuture data. | Must | Draft |
| REC-032 | If the AI service is unavailable, reconciliation shall continue with rules and manual matching. | Must | Draft |
| REC-034 | The AI model or provider shall be reached through a connector interface defined by this system, so it can be replaced without changing reconciliation logic. | Must | Draft |
| REC-033 | Prompts, model version and responses for each suggestion shall be logged for audit and quality review. | Should | Draft |

## 4. UI
- **Bank transactions inbox:** unmatched / suggested / matched / exceptions tabs.
- **Suggestion review:** transaction alongside proposed invoice(s), confidence, reason;
  Approve / Reject / Edit actions; bulk-approve for high-confidence suggestions (still a user action).
- **Manual match** panel with search of open expected payments.
- **Import** screen: upload file or trigger fetch; import history.

## 5. Interfaces
**Provides:** transactions API; matches API; reconciliation status per invoice.
**Publishes:** PaymentMatched, MatchReversed.
**Consumes:** InvoiceIssued, InvoiceCancelled, CreditNoteIssued.
**Depends on:** Invoicing, Client (payer names), AI model, Mizuho Bank, Platform.

## 6. Data
Bank account, Bank statement, Bank transaction, Match, Match allocation, AI suggestion log.

## 7. Open questions
OQ-009 (Mizuho API access and contract), OQ-012 (which local AI model, after a trial).
