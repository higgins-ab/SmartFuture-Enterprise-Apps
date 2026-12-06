# ADR-0003: Japan-first, built for multiple currencies and locations

- **Status:** Proposed
- **Date:** 2026-12-06

## Context
SmartFuture operates only in Japan today, all clients are in Japan, and all business is in
JPY. The system should not need a redesign if SmartFuture later trades in other currencies
or opens locations (offices, warehouses) elsewhere.

## Decision (proposed)
**Money**
- Every monetary amount is stored as an amount **plus an ISO 4217 currency code**, never a
  bare number. Amounts are stored in the currency's minor unit as integers (JPY has no minor
  unit, so ¥1 = 1); no floating-point arithmetic for money.
- The company has one **base currency: JPY**. Reports and stock valuation are in JPY.
- Clients have a **billing currency** (default JPY). An invoice is in a single currency.
- Catalogue prices can be held per currency; if there is no price in the invoice currency,
  staff must enter one (no automatic conversion of selling prices).
- An **exchange rate table** (date, currency, rate to JPY) is used only for reporting in
  base currency and for valuing foreign-currency stock costs.
- Bank accounts have a currency; reconciliation matches payments to invoices in the same
  currency. Cross-currency matching is a later feature.

**Tax**
- Tax rules are attached to a **tax jurisdiction** (country). Japan consumption tax and the
  qualified invoice system (インボイス制度) are implemented first; other jurisdictions are
  added by configuration plus, where needed, new rule code.

**Locations**
- An **operating location** (country, address, base settings such as time zone, locale and
  tax jurisdiction) is a first-class entity. Japan is the only one at launch.
- Stock locations (warehouses, vans) belong to an operating location.
- Clients and their addresses carry a country code, default Japan.
- One legal entity (SmartFuture) for now. Multiple legal entities (separate invoice
  numbering, bank accounts and accounts per company) are not designed in yet: OQ-019.

**Locale**
- All dates/times stored in UTC and shown in the operating location's time zone (Asia/Tokyo).
- Text is held so it can be translated; Japanese name/address fields (kana reading, postal
  code format) are supported. Which UI languages ship first is OQ-005.

## Alternatives considered
- **JPY-only, add currencies later:** simplest now, but retrofitting currency onto every
  amount, invoice and bank transaction is expensive and risky.
- **Full multi-entity, multi-currency accounting now:** more than SmartFuture needs today.

## Consequences
- Slightly more complex data model and UI (currency shown on amounts) from day one.
- Japan-specific rules (consumption tax rounding, qualified invoice content, Zengin bank
  formats, kana handling) are isolated so other countries can be added beside them.
