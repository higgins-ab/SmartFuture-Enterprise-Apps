# Client portal (self-service)

| | |
|---|---|
| **Status** | Draft. Delivered after the staff web app (OQ-001, OQ-034); editable details and sign-in method to confirm in OQ-037 |
| **Prefix** | POR |

## 1. Purpose
Lets **clients** see their invoices and update some of their own details without contacting
SmartFuture. It is a separate
web front end on the same backend APIs as the staff web app
([ADR-0007](../decisions/ADR-0007-web-and-native-mobile.md)) and holds no business rules of
its own. Staff functions are never available in it.

## 2. Users and use cases
| Role | Can do |
|---|---|
| Portal user (a contact at a client) | View that client's invoices and payment status; change some of that client's details |
| Sales / account staff | Invite and remove portal users for a client; approve or reject changes that need approval |

## 3. Functional requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| POR-001 | The system shall provide a client portal, separate from the staff web app, switched on or off per legal entity (CFG registry). | Must | Draft |
| POR-002 | Staff shall be able to invite a client's contact as a portal user, and remove their access at any time with immediate effect. There shall be no open self-registration. | Must | Draft |
| POR-003 | A portal user shall only see data of the client they were invited for, and only for legal entities where the portal is on. This shall be enforced in the backend and proved by automated tests. | Must | Draft |
| POR-004 | Portal users shall sign in with an account separate from staff accounts, using multi-factor authentication or a one-time link (method in OQ-037). | Must | Draft |
| POR-005 | Portal users shall be able to view and download their issued invoices and credit notes (PDF) and see the payment status of each. | Must | Draft |
| POR-006 | Portal users shall be able to see the products they have bought, rented or have serviced, with service history. Not wanted (OQ-034). | Should | Withdrawn |
| POR-007 | Portal users shall be able to log a service request against one of their products and follow its status; staff are notified of new requests. Each request belongs to the legal entity that sold, rents or services the product. Not wanted (OQ-034). | Should | Withdrawn |
| POR-011 | Portal users shall be able to change the client details that the *details clients can change* setting allows (CFG registry). Shared details apply across the group; details on a client account apply to that legal entity only. | Must | Draft |
| POR-012 | Portal users shall be able to propose, but not directly make, changes to attributes controlled by the originating entity (CLI-023), such as legal name. Proposals follow the existing approval process (CLI-022). | Must | Draft |
| POR-013 | Payment terms, credit limit, prices, discounts and tax status shall never be changeable or open to proposals in the portal. | Must | Draft |
| POR-014 | When a detail is changed in the portal, the system shall notify staff and email the client's primary contact. If an email address was changed, the notice shall also go to the previous address. | Must | Draft |
| POR-008 | The portal, its emails and its error messages shall be available in English and Japanese, defaulting to the client account's document language (INV-023). | Must | Draft |
| POR-009 | Internal information (costs, margins, internal notes, discount approvals, other clients) shall never be returned to the portal. | Must | Draft |
| POR-010 | Portal sign-ins, downloads, detail changes and proposals shall be recorded in the audit log. | Must | Draft |

Not included: online payment, viewing products and logging service requests (OQ-034).

## 4. UI
- **Invoices:** list with payment status, view and download.
- **My details:** view, change, and see proposals waiting for approval.

## 5. Interfaces
**Uses:** Client and Invoicing service APIs, restricted to the portal user's client.
**Depends on:** Platform (portal accounts, audit, email), Configuration (feature switch).

## 6. Data
Portal user, Client, Contact, Address, Change proposal. See [data model](../data-model.md).

## 7. Open questions
OQ-037 (which details clients can change, sign-in, timing against the iPhone app).
