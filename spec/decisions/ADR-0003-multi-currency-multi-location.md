# ADR-0003: Japan-first, built for multiple currencies and locations

- **Status:** Proposed (location and entity parts refined by [ADR-0004](ADR-0004-multi-entity.md))
- **Date:** 2026-12-06

## Context
SmartFuture operates only in Japan today, all clients are in Japan, and all business is in
JPY. The system should not need a redesign if SmartFuture later trades in other currencies
or opens locations (offices, warehouses) elsewhere.

## Decision (proposed)
**Money**
- Every monetary amount is stored as an amount **plus an ISO 4217 currency code**, never a
  bare number. Amounts are stored in the currency's minor unit as integers (JPY has no minor
  unit, so ¥1 = 1); no floating-point arithmetic for money. Exception: average unit costs
  for stock are held as exact decimals with at least 4 decimal places (STK-045).
- Each legal entity has a **functional currency** (JPY for SmartFuture Japan); its stock valuation and reports are in that currency. Group-wide reports use a **group reporting currency** (JPY proposed).
- Each client account has a **billing currency** (default: the entity's functional currency, JPY). An invoice is in a single currency.
- Catalogue prices can be held per currency; if there is no price in the invoice currency,
  staff must enter one (no automatic conversion of selling prices).
- An **exchange rate table** (date, from currency, to currency, rate) is used only for
  reporting in an entity's functional currency or the group reporting currency, and for
  valuing foreign-currency stock costs.
- Bank accounts have a currency; reconciliation matches payments to invoices in the same
  currency. Cross-currency matching is a later feature.

**Tax**
- Tax rules are attached to a **tax jurisdiction** (country). Japan consumption tax and the
  qualified invoice system (インボイス制度) are implemented first; other jurisdictions are
  added by configuration plus, where needed, new rule code.

**Locations**
- Country, tax jurisdiction, functional currency, time zone and locale are held on each
  **legal entity** (see [ADR-0004](ADR-0004-multi-entity.md)). SmartFuture Japan is the only
  entity at launch.
- Stock locations (warehouses, vans) belong to a legal entity.
- Clients and their addresses carry a country code, default Japan.
- Multiple legal entities are supported: see [ADR-0004](ADR-0004-multi-entity.md).

**Locale**
- All dates/times stored in UTC and shown in the legal entity's time zone (Asia/Tokyo for SmartFuture Japan).
- Text is held so it can be translated; Japanese name/address fields (kana reading, postal
  code format) are supported. English and Japanese are both required throughout (PLT-011, PLT-020–022).

## Alternatives considered
- **JPY-only, add currencies later:** simplest now, but retrofitting currency onto every
  amount, invoice and bank transaction is expensive and risky.
- **Full multi-currency general ledger now:** more than SmartFuture needs; the books stay in the accounting package (ADR-0005).

## Consequences
- Slightly more complex data model and UI (currency shown on amounts) from day one.
- Japan-specific rules (consumption tax rounding, qualified invoice content, Zengin bank
  formats, kana handling) are isolated so other countries can be added beside them.
