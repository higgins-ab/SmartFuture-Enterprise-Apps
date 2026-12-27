# Configuration (run-time settings and feature switches)

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | CFG |

## 1. Purpose
Business policies that can differ between companies, countries or over time are **settings**,
not code. Authorised staff change them while the system is running, through a separate
**Configuration console**, without a new release or restart. This covers:

- **Structure:** how many legal entities, countries, stock locations and bank accounts exist.
  None of these has a built-in limit.
- **Policies:** limits, thresholds, approval rules, defaults (e.g. discount limits, invoice
  approval amount, bank-fee write-off limit).
- **Feature switches:** optional capabilities that can be turned on or off (e.g. discount
  limits per role, client-specific prices, van stock).

Rules required by law (e.g. qualified invoice content for a registered Japanese issuer) are
**not** switchable. See [ADR-0006](../decisions/ADR-0006-runtime-configuration.md).

## 2. Users
| Role | Can do |
|---|---|
| Configuration administrator (group) | Change group-wide settings; create legal entities and countries; approve sensitive changes |
| Configuration administrator (entity) | Change settings for their own entity and its locations |
| Auditor / read-only | View current and historical settings |

These roles are separate from day-to-day roles. Holding Finance or Sales does not give access
to the Configuration console.

## 3. Functional requirements

### 3.1 Configuration console
| ID | Requirement | Priority | Status |
|---|---|---|---|
| CFG-001 | The system shall provide a Configuration console, separate from the day-to-day screens, available only to configuration administrator roles. | Must | Draft |
| CFG-002 | Setting changes shall take effect while the system is running, without a release or restart, within 1 minute of being saved (or at their effective date). | Must | Draft |
| CFG-003 | Every setting shall have a type, allowed values or range, default value, description (English and Japanese), and the scopes at which it can be set. | Must | Draft |
| CFG-004 | Settings shall be inherited: group → country → legal entity → stock location (and per role where relevant). The console shall show where each effective value comes from and allow overriding at a lower level where permitted. | Must | Draft |
| CFG-005 | Policy changes shall support an effective date (now or future). Documents already created keep the rules in force when they were created. | Must | Draft |
| CFG-006 | Every change shall be audited (who, when, old value, new value, reason) and the history viewable; a previous value can be restored as a new change. | Must | Draft |
| CFG-007 | Settings marked as **sensitive** (e.g. tax rounding, invoice number series, connector targets, AI model used, staff identity provider, enabling/disabling approvals) shall need approval by a second configuration administrator before taking effect. Which settings are sensitive is itself a group setting. | Must | Draft |
| CFG-008 | The console shall validate dependencies before saving (e.g. enabling discount approvals requires at least one role with a higher limit; activating an entity requires a number series, currency and tax jurisdiction). | Must | Draft |
| CFG-009 | The console shall show the **effective configuration** for any entity or location as a read-only summary, exportable to PDF/CSV. | Should | Draft |
| CFG-010 | Configuration shall be exportable and importable between environments (e.g. test → production), excluding secrets, with a preview of differences before import. | Should | Draft |
| CFG-011 | Secrets (API keys, certificates) shall never be stored as settings; a setting may only reference a secret held in the secrets manager. | Must | Draft |

### 3.2 Structure: companies, countries, locations
| ID | Requirement | Priority | Status |
|---|---|---|---|
| CFG-020 | There shall be no built-in limit on the number of legal entities, countries, stock locations, bank accounts, price lists or users; all are created and maintained in the Configuration console. | Must | Draft |
| CFG-021 | A **new legal entity wizard** shall guide set-up of: legal names (EN/JA), country, functional currency, tax jurisdiction and registrations, time zone, languages, invoice number series, document templates, bank accounts and bank connector, accounting connector and mappings, stock locations, discount and approval policies. The entity becomes active only when required items pass validation. | Must | Draft |
| CFG-022 | Countries shall be enabled in the console (country code, currency, tax jurisdiction, address format, default language), provided the country's tax and invoice rules are supported by the system. | Must | Draft |
| CFG-023 | Stock locations shall be added, edited and deactivated per entity in the console (type, address, whether it holds van stock, whether bins are used). | Must | Draft |
| CFG-024 | Entities, countries and locations that have data shall never be deleted, only deactivated; deactivation is blocked while stock, open invoices or active rentals remain. | Must | Draft |

### 3.3 Feature switches
| ID | Requirement | Priority | Status |
|---|---|---|---|
| CFG-030 | Optional capabilities shall be controlled by feature switches, at the scopes listed in section 4. | Must | Draft |
| CFG-031 | Turning a feature off shall hide its screens and stop its processing but keep existing data; turning it back on restores access to that data. | Must | Draft |
| CFG-032 | Feature switches shall not be able to turn off legally required behaviour; such items are shown as fixed in the console. | Must | Draft |

## 4. Settings registry (initial)
Defaults are starting values to confirm; all can be changed at run time.

| Area | Setting | Scope | Type / default | Related |
|---|---|---|---|---|
| Structure | Legal entities | Group | List; SmartFuture Japan | CFG-021, PLT-012 |
| Structure | Countries enabled | Group | List; Japan | CFG-022 |
| Structure | Stock locations | Entity | List; one location at launch, the owner's home | CFG-023, STK-001 |
| Structure | Group reporting currency | Group | Currency; JPY | ADR-0004 |
| Structure | Languages enabled / default language | Group, entity | EN + JA; JA | PLT-011, PLT-020 |
| Pricing | Country price lists enabled | Country | On/off; off for Japan (core list used) | CAT-016 |
| Pricing | Discounts allowed | Entity | On/off; on | CAT-018 |
| Pricing | Whole-invoice discounts allowed | Entity | On/off; on | CAT-018 |
| Pricing | **Discount limits per role** | Entity | On/off; off. When on: max % and amount per role | CAT-019 |
| Pricing | Discount approval above limit | Entity | On/off; on when limits are on. Off: discounts above the limit are blocked | CAT-019, INV-025 |
| Pricing | Client-specific prices | Entity | On/off; off | CAT-009 |
| Pricing | Manual price override allowed (roles) | Entity | Role list; Finance | INV-003 |
| Clients | Controlled attributes (originating entity) | Group | List; legal name, tax registration, default payment terms, key contacts | CLI-023 |
| Clients | Change proposals by other entities | Group | On/off; on | CLI-022 |
| Clients | Duplicate check strictness | Group | Warn / block; warn | CLI-006 |
| Invoicing | Invoice number series format | Entity | Pattern; e.g. `SFJ-{YYYY}-{00000}` | INV-005 |
| Invoicing | Invoice approval before issue | Entity | On/off; off. When on: amount threshold | INV-026 |
| Invoicing | Consumption tax rounding | Entity (Japan) | Down / half up / up; down (confirm OQ-008) | INV-004 |
| Invoicing | Payment terms list and default | Entity | List; end of the month following the invoice (翌月末払い) | CLI-004 |
| Invoicing | Bank transfer fee paid by | Entity | Client / SmartFuture; client | INV-027 |
| Invoicing | Monthly consolidated invoicing | Entity | On/off; off | INV-016 |
| Invoicing | Overdue reminders | Entity | On/off + schedule; off | INV-013 |
| Reconciliation | AI suggestions | Entity | On/off; on | REC-012 |
| Reconciliation | Bulk-approve minimum confidence | Entity | Level; high | REC-013 |
| Reconciliation | AI model used | Group | Local / hosted provider; local (sensitive) | REC-035 |
| Reconciliation | Bank-fee write-off limit | Entity | Amount; 0 (client pays the fee) | REC-023 |
| Reconciliation | Bank fetch frequency | Bank account | Interval; hourly in business hours | INT-003 |
| Inventory | Adjustment approval threshold | Entity | Amount; to set | STK-025 |
| Inventory | Van stock | Entity | On/off; off | STK-024 |
| Inventory | Bins within locations | Location | On/off; off | STK-002 |
| Inventory | Barcode/QR scanning | Entity | On/off; off | STK-033 |
| Inventory | Reservation default expiry | Entity | Days; 14 | STK-027 |
| Inventory | Reorder alerts | Location | On/off; on | STK-030 |
| Accounting | Connector and target per entity | Entity | Odoo / file export | INT-011 |
| Accounting | Stock entry summarisation | Entity | Daily / monthly; daily | INT-016 |
| Scheduling | Work scheduling and calendar | Entity | On/off; on | SCH-001 |
| Scheduling | Staff holiday approval | Group | On/off; off | SCH-012 |
| Client portal | Client portal enabled | Entity | On/off; off until launched | POR-001 |
| Client portal | Details clients can change | Group | List; phone numbers, site and delivery addresses, non-key contacts | POR-011 |
| Security | Staff identity provider | Group | Sign in with Apple (sensitive) | PLT-001 |
| Operations | Monthly running cost target | Group | Amount and currency; not set | NFR-014 |
| Security | Sensitive settings list | Group | List; see CFG-007 | CFG-007 |
| Mobile apps | Mobile apps enabled for entity (per platform) | Entity | On/off; on | MOB-001, MOB-011 |
| Mobile apps | Biometric unlock period | Group | Hours; 8 | MOB-003 |
| Mobile apps | Offline working | Entity | On/off; on | MOB-050 |
| Mobile apps | Client signature on service | Entity | On/off; off | MOB-023 |
| Mobile apps | Restrict screenshots on sensitive screens | Group | On/off; off | MOB-063 |
| Mobile apps | Minimum app version allowed (per platform) | Group | Version; to set | NFR-056 |

## 5. Interfaces
**Provides:** settings API (read effective value for a scope; subscribe to changes), feature-switch API.
**Publishes:** SettingChanged, FeatureSwitched, EntityActivated, LocationActivated.
**Used by:** every component. Components read settings through this API; they never hard-code
values listed in the registry.
