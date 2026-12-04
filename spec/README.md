# SmartFuture Enterprise Apps — System Specification

| | |
|---|---|
| **Status** | Draft |
| **Version** | 0.1 |
| **Last updated** | 2026-12-04 |

## 1. Purpose
SmartFuture Enterprise Apps is an internal system used by SmartFuture employees to:

1. Maintain the list of **clients** and their **contact details**.
2. Maintain the **catalogue** of products and services SmartFuture sells, rents and services.
3. Track the **customer assets** (stock) each client has **bought**, **rented** or has
   **serviced** by SmartFuture.
4. Produce and manage **invoices**.
5. **Reconcile** expected customer payments against **bank statements**, with AI-assisted
   matching and an integration with Mizuho Bank where possible.

## 2. Users
| Role | Description |
|---|---|
| Sales / account staff | Manage clients, contacts, and what each client has bought or rented. |
| Service staff | Record service work against client assets. |
| Finance staff | Raise invoices, run reconciliation, chase overdue payments. |
| Administrator | Manage users, roles, reference data and integrations. |

Only SmartFuture employees use the system. There is no customer-facing portal in scope (see OQ-001).

## 3. Scope
**In scope:** the five functional areas above, each with a management UI and backend
service(s); a shared platform for sign-in, permissions, audit and document generation;
bank statement import (Mizuho API where available, file import otherwise); AI-suggested
payment matching.

**Out of scope (for now):** general ledger / full accounting, payroll, procurement of stock
from suppliers, customer self-service portal, payment collection (card/direct debit).

## 4. Scale
Small scale initially: a single company, tens of users, thousands (not millions) of clients,
invoices and bank transactions per year. See [`non-functional.md`](non-functional.md).

## 5. How this spec is organised
| File | Contents |
|---|---|
| [`architecture.md`](architecture.md) | Components, how they interact, key flows |
| [`data-model.md`](data-model.md) | Core entities and relationships |
| [`components/`](components/) | One file per functional area with its requirements |
| [`integrations/mizuho-bank.md`](integrations/mizuho-bank.md) | Bank data integration |
| [`non-functional.md`](non-functional.md) | Security, availability, performance, data retention |
| [`decisions/`](decisions/) | Architecture Decision Records (ADRs) |
| [`open-questions.md`](open-questions.md) | Unresolved items blocking requirements |

## 6. Glossary
| Term | Meaning |
|---|---|
| Client | An organisation or person that buys, rents or has products serviced by SmartFuture. |
| Contact | A named person at a client, with contact details. |
| Catalogue item | A product or service SmartFuture offers, with prices. |
| Customer asset | A specific product unit held by a client (bought or rented), tracked over its life. |
| Service record | A record of service work performed on a customer asset. |
| Expected payment | An amount SmartFuture expects to receive, derived from an issued invoice. |
| Bank transaction | A credit/debit line from a bank statement. |
| Match | A link between one or more bank transactions and one or more expected payments. |
