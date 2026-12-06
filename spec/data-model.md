# Data model (logical)

Status: Draft. Attributes listed are the minimum; detail is in each component file.

```mermaid
erDiagram
  CLIENT ||--o{ CONTACT : has
  CLIENT ||--o{ ADDRESS : has
  CLIENT ||--o{ CUSTOMER_ASSET : holds
  CATALOGUE_ITEM ||--o{ PRICE : "priced by"
  CATALOGUE_ITEM ||--o{ CUSTOMER_ASSET : "instance of"
  OPERATING_LOCATION ||--o{ STOCK_LOCATION : has
  STOCK_LOCATION ||--o{ STOCK_UNIT : holds
  STOCK_LOCATION ||--o{ STOCK_MOVEMENT : "from / to"
  CATALOGUE_ITEM ||--o{ STOCK_UNIT : "unit of"
  CATALOGUE_ITEM ||--o{ STOCK_MOVEMENT : moves
  STOCK_UNIT |o--o| CUSTOMER_ASSET : "same serial no."
  CURRENCY ||--o{ EXCHANGE_RATE : "rate to JPY"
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
| Client | Client service | client number, legal name, name kana reading, type (company/individual), country (default JP), status, billing currency (default JPY), payment terms, qualified invoice registration number (if any) |
| Contact | Client service | name, role, email, phone, preferred contact method, primary flag |
| Address | Client service | type (billing/site/delivery), country, postcode, prefecture/region, city, lines |
| Catalogue item | Catalogue service | SKU/code, name, type (product/service/rental plan), tax category, active flag |
| Price | Catalogue service | item, price type (sale/rental per period/service rate), amount, currency, valid from/to |
| Stock location | Inventory service | code, name, type (warehouse/office/van/repair), address, operating location |
| Stock unit | Inventory service | item, serial number, current location, status, condition, unit cost + currency |
| Stock movement | Inventory service | type, item, quantity, serial number(s), from/to location, reason, user, timestamp |
| Stock balance | Inventory service | item, location, on hand, reserved (derived from movements) |
| Customer asset | Asset service | item, serial number, client, acquisition type (bought/rented), start date, site address, status |
| Rental agreement | Asset service | asset(s), period, rate, billing frequency, start/end, auto-renew |
| Service record | Asset service | asset, date, engineer, work done, parts, billable flag |
| Invoice | Invoicing service | number, client, issue date, due date, currency, subtotal and tax per tax rate, total, status |
| Expected payment | Invoicing service | invoice, amount outstanding, due date, payment reference |
| Bank account | Reconciliation service | bank, branch, account type, account number (masked in UI), currency |
| Bank transaction | Reconciliation service | account, booking date, amount, currency, counterparty name (as given and normalised), reference text, bank ID |
| Match | Reconciliation service | transactions, expected payments, amounts allocated, method (rule/AI/manual), approved by, confidence |
| Operating location | Platform | country, time zone, tax jurisdiction, default currency, locale (Japan only at launch) |
| Currency / Exchange rate | Platform | ISO 4217 code, minor units; date, rate to JPY |

## Money and currency rules
- Every amount is an integer in the currency's minor unit plus an ISO 4217 code (JPY: ¥1 = 1).
- Base currency is JPY; foreign amounts are converted with the dated exchange rate only for reporting and valuation.

## Stock vs customer assets
A serial-numbered unit is a **stock unit** while SmartFuture holds it and a **customer
asset** while a client holds it; the serial number links the two records and their history.
A rental unit returns from customer asset to stock unit when the rental ends.
