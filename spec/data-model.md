# Data model (logical)

Status: Draft. Attributes listed are the minimum; detail is in each component file.

```mermaid
erDiagram
  CLIENT ||--o{ CONTACT : has
  CLIENT ||--o{ ADDRESS : has
  CLIENT ||--o{ CUSTOMER_ASSET : holds
  CATALOGUE_ITEM ||--o{ PRICE : "priced by"
  CATALOGUE_ITEM ||--o{ CUSTOMER_ASSET : "instance of"
  CUSTOMER_ASSET ||--o| RENTAL_AGREEMENT : "rented under"
  CUSTOMER_ASSET ||--o{ SERVICE_RECORD : "serviced in"
  CLIENT ||--o{ INVOICE : billed
  INVOICE ||--|{ INVOICE_LINE : contains
  INVOICE_LINE }o--o| CATALOGUE_ITEM : for
  INVOICE_LINE }o--o| CUSTOMER_ASSET : "relates to"
  INVOICE ||--|| EXPECTED_PAYMENT : creates
  BANK_ACCOUNT ||--o{ BANK_STATEMENT : has
  BANK_STATEMENT ||--|{ BANK_TRANSACTION : contains
  MATCH }o--|{ BANK_TRANSACTION : uses
  MATCH }o--|{ EXPECTED_PAYMENT : settles
```

| Entity | Owner | Key attributes |
|---|---|---|
| Client | Client service | client number, legal name, type (company/individual), status, billing currency, payment terms, tax ID |
| Contact | Client service | name, role, email, phone, preferred contact method, primary flag |
| Address | Client service | type (billing/site/delivery), lines, postcode, country |
| Catalogue item | Catalogue service | SKU/code, name, type (product/service/rental plan), tax category, active flag |
| Price | Catalogue service | item, price type (sale/rental per period/service rate), amount, currency, valid from/to |
| Customer asset | Asset service | item, serial number, client, acquisition type (bought/rented), start date, site address, status |
| Rental agreement | Asset service | asset(s), period, rate, billing frequency, start/end, auto-renew |
| Service record | Asset service | asset, date, engineer, work done, parts, billable flag |
| Invoice | Invoicing service | number, client, issue date, due date, currency, totals, tax, status |
| Expected payment | Invoicing service | invoice, amount outstanding, due date, payment reference |
| Bank transaction | Reconciliation service | account, booking date, amount, currency, counterparty name, reference text, bank ID |
| Match | Reconciliation service | transactions, expected payments, amounts allocated, method (rule/AI/manual), approved by, confidence |

Note: "stock" in the original brief is interpreted as **customer assets** (units at clients).
Whether SmartFuture's own warehouse stock is also in scope is OQ-002.
