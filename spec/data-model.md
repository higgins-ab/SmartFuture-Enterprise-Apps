# Data model (logical)

Status: Draft. Attributes listed are the minimum; detail is in each component file.

```mermaid
erDiagram
  LEGAL_ENTITY ||--o{ CLIENT_ACCOUNT : "trades via"
  CLIENT ||--o{ CLIENT_ACCOUNT : has
  LEGAL_ENTITY ||--o{ STOCK_LOCATION : owns
  LEGAL_ENTITY ||--o{ INVOICE : issues
  LEGAL_ENTITY ||--o{ BANK_ACCOUNT : holds
  LEGAL_ENTITY ||--o{ CUSTOMER_ASSET : "sold / rents"
  PRICE_LIST ||--o{ PRICE : contains
  LEGAL_ENTITY ||--o{ DISCOUNT_LIMIT : sets
  CLIENT ||--o{ CONTACT : has
  CLIENT ||--o{ ADDRESS : has
  CLIENT ||--o{ PORTAL_USER : "self-service by"
  CLIENT ||--o{ CHANGE_PROPOSAL : "proposed for"
  CLIENT ||--o{ CUSTOMER_ASSET : holds
  CATALOGUE_ITEM ||--o{ PRICE : "priced by"
  CATALOGUE_ITEM ||--o{ CUSTOMER_ASSET : "instance of"
  STOCK_LOCATION ||--o{ STOCK_UNIT : holds
  STOCK_LOCATION ||--o{ STOCK_MOVEMENT : "from / to"
  CATALOGUE_ITEM ||--o{ STOCK_UNIT : "unit of"
  CATALOGUE_ITEM ||--o{ STOCK_MOVEMENT : moves
  STOCK_UNIT |o--o| CUSTOMER_ASSET : "same serial no."
  CURRENCY ||--o{ EXCHANGE_RATE : "from / to"
  CUSTOMER_ASSET ||--o| RENTAL_AGREEMENT : "rented under"
  CUSTOMER_ASSET ||--o{ SERVICE_RECORD : "serviced in"
  CLIENT ||--o{ SCHEDULED_JOB : "work planned for"
  CUSTOMER_ASSET |o--o{ SCHEDULED_JOB : "concerns"
  SCHEDULED_JOB |o--o| SERVICE_RECORD : "recorded as"
  CLIENT_ACCOUNT ||--o{ INVOICE : billed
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
| Client | Client service | client number, originating legal entity, introduced date and by, legal name (Japanese and English), name kana reading, type (company/individual), country (default JP), status, billing currency (default JPY), payment terms, qualified invoice registration number (if any) |
| Client account | Client service | client, legal entity, billing currency, document language (JA/EN), payment terms, credit limit, invoice recipients, status |
| Contact | Client service | name, role, email, phone, preferred contact method, primary flag |
| Address | Client service | type (billing/site/delivery), country, postcode, prefecture/region, city, lines |
| Catalogue item | Catalogue service | SKU/code, name and description (EN/JA), type (product/service/rental plan), tax category, active flag |
| Client-specific price | Catalogue service | client, legal entity, item, price type, amount, currency, valid from/to (when the feature is on, CAT-009) |
| Price list | Catalogue service | type (core / country), country (for country lists), currency |
| Price | Catalogue service | price list, item, price type (sale/rental per period/service rate), amount, currency, valid from/to |
| Discount limit | Catalogue service | legal entity, role, maximum % / amount |
| Stock location | Inventory service | code, name, type (warehouse/office/van/repair), address, legal entity |
| Stock unit | Inventory service | item, serial number, current location, status, condition, unit cost + currency |
| Stock movement | Inventory service | type, item, quantity, serial number(s), from/to location, unit cost and value (functional currency), reason, user, timestamp |
| Stock balance | Inventory service | item, location, on hand, reserved (derived from movements) |
| Average cost | Inventory service | item, legal entity, current average unit cost (≥4 dp), quantity basis, history of changes |
| Customer asset | Asset service | item, serial number, client, acquisition type (bought/rented), start date, site address, status |
| Rental agreement | Asset service | asset(s), period, rate, billing frequency, start/end, auto-renew |
| Service record | Asset service | asset, date, engineer, work done, parts, billable flag |
| Portal user | Platform | contact, client, sign-in email, language, status, invited by, last sign-in |
| Change proposal | Client service | client, attribute, current and proposed value, proposed by (staff or portal user), date, status, decided by |
| Scheduled job | Scheduling service | legal entity, client, asset (optional), type, date, start/end time, site address, assigned people, status, repeat rule, resulting service record |
| National holiday | Scheduling service | country, date, name (EN/JA) |
| Staff holiday | Scheduling service | person, date(s), whole or half day, status (requested / confirmed) |
| Invoice line | Invoicing service | item, quantity, list price, price source (client-specific/country/core/manual), line discount and reason, share of any invoice discount, net amount, tax category |
| Invoice | Invoicing service | number, client, issue date, due date, currency, invoice-level discount (percentage or amount, reason, approver), subtotal and tax per tax rate, total, status |
| Expected payment | Invoicing service | invoice, amount outstanding, due date, payment reference |
| Bank account | Reconciliation service | bank, branch, account type, account number (masked in UI), currency |
| Bank transaction | Reconciliation service | account, booking date, amount, currency, counterparty name (as given and normalised), reference text, bank ID |
| Match | Reconciliation service | transactions, expected payments, amounts allocated, method (rule/AI/manual), approved by, confidence |
| Legal entity | Platform | code, legal names, registered address, country, functional currency, tax jurisdiction, tax registration numbers, time zone, locale, invoice number series, letterhead (SmartFuture Japan only at launch) |
| Currency / Exchange rate | Platform | ISO 4217 code, minor units; date, from currency, to currency, rate |

## Money and currency rules
- Every amount is an integer in the currency's minor unit plus an ISO 4217 code (JPY: ¥1 = 1).
- Each legal entity has a functional currency (JPY for SmartFuture Japan); group totals use the group reporting currency (JPY proposed). Conversion uses the dated exchange rate table and is only for reporting and valuation.

## Entity scoping
Records owned by a legal entity: client account, discount limits, client-specific prices, stock location and stock, customer asset, rental agreement, service record, scheduled job, invoice, expected payment, bank account, bank transaction, match. Shared across the group: client, contact, portal user, change proposal, address, catalogue item, core price list, users, staff holidays. Country price lists and national holidays are per country. See [ADR-0004](decisions/ADR-0004-multi-entity.md).

## Stock vs customer assets
A serial-numbered unit is a **stock unit** while SmartFuture holds it and a **customer
asset** while a client holds it; the serial number links the two records and their history.
A rental unit returns from customer asset to stock unit when the rental ends.
