# Client portal (self-service)

| | |
|---|---|
| **Status** | Draft. In scope (OQ-001); exact tasks, phase and sign-in method depend on OQ-034 |
| **Prefix** | POR |

## 1. Purpose
Lets **clients** see their own information without contacting SmartFuture. It is a separate
web front end on the same backend APIs as the staff web app
([ADR-0007](../decisions/ADR-0007-web-and-native-mobile.md)) and holds no business rules of
its own. Staff functions are never available in it.

## 2. Users and use cases
| Role | Can do |
|---|---|
| Portal user (a contact at a client) | View that client's invoices, payment status and products; log service requests |
| Sales / account staff | Invite and remove portal users for a client |

## 3. Functional requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| POR-001 | The system shall provide a client portal, separate from the staff web app, switched on or off per legal entity (CFG registry). | Must | Draft |
| POR-002 | Staff shall be able to invite a client's contact as a portal user, and remove their access at any time with immediate effect. There shall be no open self-registration. | Must | Draft |
| POR-003 | A portal user shall only see data of the client they were invited for, and only for legal entities where the portal is on. This shall be enforced in the backend and proved by automated tests. | Must | Draft |
| POR-004 | Portal users shall sign in with an account separate from staff accounts, using multi-factor authentication or a one-time link (method in OQ-034). | Must | Draft |
| POR-005 | Portal users shall be able to view and download their issued invoices and credit notes (PDF) and see the payment status of each. | Must | Draft |
| POR-006 | Portal users shall be able to see the products they have bought, rented or have serviced, with service history. | Should | Draft |
| POR-007 | Portal users shall be able to log a service request against one of their products and follow its status; staff are notified of new requests. Each request belongs to the legal entity that sold, rents or services the product. | Should | Draft |
| POR-008 | The portal, its emails and its error messages shall be available in English and Japanese, defaulting to the client account's document language (INV-023). | Must | Draft |
| POR-009 | Internal information (costs, margins, internal notes, discount approvals, other clients) shall never be returned to the portal. | Must | Draft |
| POR-010 | Portal sign-ins, downloads and requests shall be recorded in the audit log. | Must | Draft |

Online payment is not included: payment collection is out of scope (README §3) unless OQ-034
changes that.

## 4. UI
- **Home:** open invoices, active rentals, open service requests.
- **Invoices**, **My products**, **Service requests**.

## 5. Interfaces
**Uses:** Client, Invoicing and Asset service APIs, restricted to the portal user's client.
**Depends on:** Platform (portal accounts, audit, email), Configuration (feature switch).

## 6. Data
Portal user, Service request. See [data model](../data-model.md).

## 7. Open questions
OQ-034 (tasks, phase, sign-in, online payment).
