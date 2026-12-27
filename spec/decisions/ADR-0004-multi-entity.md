# ADR-0004: Multi-entity model (several legal companies in one system)

- **Status:** Proposed
- **Date:** 2026-12-06
- **Refines:** [ADR-0003](ADR-0003-multi-currency-multi-location.md) (replaces its "one legal entity" assumption)

## Context
SmartFuture may in future operate through more than one legal company, for example a
subsidiary in another country, each with its own registration, tax obligations, invoices
and bank accounts. The system must support this from the start (answer to OQ-019), even
though there is only one entity, SmartFuture in Japan, at launch.

## Decision (proposed)

### What a legal entity is
A **legal entity** is a company that issues invoices and holds bank accounts and stock.
Each entity has:
- legal name (and name in other scripts, e.g. Japanese and English), registered address, country
- **functional currency** (the currency its books are kept in; JPY for SmartFuture Japan)
- **tax jurisdiction** and tax registrations (e.g. Japan qualified invoice registration number T + 13 digits)
- its own **invoice and credit note number series**
- its own **bank accounts**, **stock locations**, invoice layout/letterhead and email sender
- its own accounting export settings
- default locale and time zone

Entities sit under one **group** (the SmartFuture group), which is the tenant of the system.

### What is shared across the group vs owned by an entity
| Data | Scope | Notes |
|---|---|---|
| Users and roles | Group | Each user is granted roles **per entity** |
| Clients and contacts | Group | One client record across the group, to avoid duplicates; each client records its **originating entity**, the company that introduced it (CLI-016), which controls selected attributes (CLI-021) |
| Client account (billing currency, payment terms, credit limit, invoice recipients) | Per entity | A client may trade with one or several entities |
| Catalogue items | Group | Shared product/service definitions |
| Core price list | Group | One shared price list in JPY |
| Country price lists | Per country | Override the core price in that country's currency |
| Item availability, discount limits, discounts given | Per entity | An entity chooses which items it sells and what discounts it allows |
| Tax categories | Per tax jurisdiction | |
| Stock locations and stock | Per entity | Stock is owned by the entity whose location holds it |
| Customer assets and rental agreements | Per entity | Owned by the entity that sold or rents them |
| Invoices, credit notes, expected payments | Per entity | Issued by exactly one entity |
| Bank accounts, transactions, matches | Per entity | A payment is only matched to that entity's invoices |
| Audit log | Group | Every entry records the entity it relates to |

### Rules
- Every transactional record carries an **entity ID**, set when it is created and never changed.
- A user only sees and acts on data for entities they have a role in; a user with roles in
  several entities can switch entity or view combined lists where permitted.
- Cross-entity actions (e.g. moving stock from one entity's warehouse to another's) are
  **intercompany transactions**. They are not supported at launch; the data model must not
  prevent adding them (deferred while there is one company, OQ-020).
- Group reporting (e.g. total receivables across entities) converts amounts to a
  **group reporting currency** (JPY proposed) using the dated exchange rate table.

## Alternatives considered
- **One system per entity:** simple isolation, but duplicate clients and catalogue, no group
  view, and more systems to run.
- **Single entity with "branches":** cannot give each company its own invoice numbering, tax
  registration and bank accounts, which separate legal companies require.

## Consequences
- Every screen, report and API is entity-aware from day one; at launch there is one entity,
  so the UI can hide the entity selector until a second entity exists.
- Permissions are evaluated per entity.
- Data model includes Legal entity and Client account (see `data-model.md`).
