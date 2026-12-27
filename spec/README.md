# SmartFuture Enterprise Apps — System Specification

| | |
|---|---|
| **Status** | Draft |
| **Version** | 0.3 |
| **Last updated** | 2026-12-27 |

## 1. Purpose
SmartFuture Enterprise Apps is a system used by SmartFuture employees, with a self-service portal for clients, to:

1. Maintain the list of **clients** and their **contact details**.
2. Maintain the **catalogue** of products and services SmartFuture sells, rents and services.
3. Track the **customer assets** each client has **bought**, **rented** or has
   **serviced** by SmartFuture.
4. Track SmartFuture's own **warehouse stock**: products for sale, the rental fleet and
   spare parts, across one or more locations.
5. Produce and manage **invoices**.
6. **Reconcile** expected customer payments against **bank statements**, with AI-assisted
   matching and an integration with Mizuho Bank where possible.
7. Plan **scheduled work** in a calendar that also shows national and staff holidays.

### 1.1 Operating context
SmartFuture operates in **Japan** only today. All clients are in Japan and all business is
in **JPY**. The system must be **built to support multiple currencies and multiple
locations** (countries, offices, warehouses) without redesign; see
[ADR-0003](decisions/ADR-0003-multi-currency-multi-location.md). It is also a
**multi-entity** system: several legal companies can share one system, each with its own
invoices, bank accounts, stock and tax registration, while sharing clients and the catalogue;
see [ADR-0004](decisions/ADR-0004-multi-entity.md). The books are kept in an
accounting package, **Odoo at launch**, connected through a replaceable connector so the
package can be changed later ([ADR-0005](decisions/ADR-0005-accounting-connector.md)). All
business functions are built in this system, not in Odoo. Everything (screens, documents, emails
and reference data) is available in **English and Japanese**. Japan-specific rules apply
at launch: consumption tax, the qualified invoice system (インボイス制度), APPI for personal
data, and Japanese bank formats.

## 2. Users
| Role | Description |
|---|---|
| Sales / account staff | Manage clients, contacts, and what each client has bought or rented. |
| Service staff | Record service work against client assets; use spare parts from stock. |
| Warehouse staff | Receive, move, dispatch and count stock; process rental returns. |
| Finance staff | Raise invoices, run reconciliation, chase overdue payments. |
| Administrator | Manage users, roles, reference data and integrations. |
| Configuration administrator | Use the separate Configuration console to set up companies, countries and locations, and change policies and feature switches at run time. |
| Portal user | A contact at a client who uses the self-service [client portal](components/10-client-portal.md) to see that client's invoices and change some of its details. |

All other roles are SmartFuture employees.

## 3. Scope
**In scope:** the seven functional areas above, each with backend service(s) and screens in
the **web app**, plus **native mobile apps** (iPhone first; iPad and Android later) for field service, warehouse, sales and
approvals; a self-service **client portal** (invoices and own details); a shared platform for sign-in, permissions, audit and document generation;
bank statement import (Mizuho API, with file import as fallback); AI-suggested
payment matching, using a model on SmartFuture's own hardware ([ADR-0009](decisions/ADR-0009-local-ai.md)).

**Out of scope (for now):** general ledger / full accounting, payroll, purchase orders and
supplier invoices (stock receipts *are* in scope; OQ-016),
payment collection (card/direct debit), intercompany transactions between group entities (deferred while there is one company, OQ-020).

## 3.1 Delivery phases
| Phase | Delivers |
|---|---|
| **1** | Backend and **web app** for all seven functional areas, Configuration console, Mizuho and Odoo connectors |
| **2** | Native **iPhone app** ([mobile apps](components/09-mobile-apps.md)) |
| After phase 1 | **Client portal** ([spec](components/10-client-portal.md)) |
| Later | iPad layouts in the Apple app; native Android app |

Because every function is a backend API from phase 1 (ADR-0007), the iPhone app needs no
backend redesign.

Where it runs: **at home on SmartFuture's Apple hardware**, through a secure tunnel at first and a fixed
IP address later: production
on a dedicated Mac, development, test and the AI model on the other, with off-site backups
([ADR-0008](decisions/ADR-0008-hosting-and-environments.md)).

## 4. Scale
Small scale initially: a single company, tens of users, thousands (not millions) of clients,
invoices and bank transactions per year. See [`non-functional.md`](non-functional.md).

## 5. How this spec is organised
| File | Contents |
|---|---|
| [`architecture.md`](architecture.md) | Components, how they interact, key flows |
| [`data-model.md`](data-model.md) | Core entities and relationships |
| [`components/`](components/) | One file per functional area with its requirements, including [`08-configuration.md`](components/08-configuration.md) (run-time settings registry) and [`09-mobile-apps.md`](components/09-mobile-apps.md) (native mobile apps) and [`10-client-portal.md`](components/10-client-portal.md) (client self-service) and [`11-scheduling.md`](components/11-scheduling.md) (work calendar) |
| [`integrations/mizuho-bank.md`](integrations/mizuho-bank.md) | Bank data integration (Mizuho API) |
| [`integrations/accounting.md`](integrations/accounting.md) | Accounting integration: package-neutral connector, Odoo first |
| [`non-functional.md`](non-functional.md) | Security, availability, performance, data retention |
| [`decisions/`](decisions/) | Architecture Decision Records (ADRs) |
| [`open-questions.md`](open-questions.md) | Unresolved items blocking requirements |

## 6. Glossary
| Term | Meaning |
|---|---|
| Client | An organisation or person that buys, rents or has products serviced by SmartFuture. |
| Contact | A named person at a client, with contact details. |
| Catalogue item | A product or service SmartFuture offers, with prices. |
| Customer asset | A specific product unit held by a client (bought, rented, or client-owned and serviced), tracked over its life. |
| Stock location | A place SmartFuture holds stock: warehouse, office, service van, repair centre. |
| Stock movement | Any change to stock: receipt, transfer, dispatch, return, parts use, adjustment. |
| Legal entity | A company in the SmartFuture group that issues invoices and owns bank accounts and stock, with its own country, functional currency and tax registration. SmartFuture Japan only at launch. |
| Client account | A client's trading relationship with one legal entity: billing currency, payment terms, credit limit. |
| Functional currency | The currency a legal entity keeps its books in (JPY for SmartFuture Japan). |
| Group reporting currency | The currency used for group-wide totals across entities (JPY proposed). |
| Service record | A record of service work performed on a customer asset. |
| Expected payment | An amount SmartFuture expects to receive, derived from an issued invoice. |
| Bank transaction | A credit/debit line from a bank statement. |
| Match | A link between one or more bank transactions and one or more expected payments. |
