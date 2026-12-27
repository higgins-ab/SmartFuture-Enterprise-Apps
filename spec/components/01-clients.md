# Client management

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | CLI |

## 1. Purpose
Single source of truth for SmartFuture's clients, their contacts, addresses and billing
details. Does not hold financial balances (Invoicing) or assets (Asset service).

## 2. Users and use cases
| Role | Can do |
|---|---|
| Sales / account staff | Create and edit clients and contacts; search; view client summary |
| Finance staff | Edit billing details and payment terms |
| Administrator | Merge duplicates, archive clients, manage reference data |

## 3. Functional requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| CLI-001 | The system shall let staff create a client with legal name, name reading (furigana/kana), type (company / individual), country (default Japan), and a system-generated unique client number. | Must | Draft |
| CLI-002 | The system shall store one or more contacts per client with name, job role, email, phone(s) and preferred contact method, with one contact marked primary. | Must | Draft |
| CLI-003 | The system shall store multiple addresses per client, each typed as billing, site or delivery, with exactly one default billing address. Address fields shall follow the country's format (Japan: postal code 〒NNN-NNNN, prefecture, city/ward, street, building). | Must | Draft |
| CLI-004 | The system shall store billing details per client account (see CLI-014): billing currency (default JPY), payment terms (e.g. days, or Japanese closing-date terms such as 月末締め翌月末払い), tax status, invoice email recipients. | Must | Draft |
| CLI-005 | The system shall let staff search clients by name (kanji or kana), client number, contact name, email, phone and postcode. | Must | Draft |
| CLI-006 | The system shall warn of likely duplicates (similar name, same email/phone/tax ID) when a client is created. | Should | Draft |
| CLI-007 | The system shall let an administrator merge two duplicate clients, moving all contacts, assets and invoices to the surviving record. | Could | Draft |
| CLI-008 | The system shall let clients be archived (not deleted) when they have assets or invoices; archived clients are hidden from default searches. | Must | Draft |
| CLI-009 | The client page shall show a summary: contacts, assets held, open invoices and outstanding balance (read from other services). | Should | Draft |
| CLI-010 | The system shall record known bank account names / payer names used by the client, to help payment matching. | Should | Draft |
| CLI-011 | The system shall support import of the existing client list from a spreadsheet (CSV/XLSX) during setup. Not needed at launch: existing data is limited and will be entered by hand. | Could | Draft |
| CLI-012 | The system shall record the purpose of use and consent / marketing preference per contact as required by APPI (Japan's Act on the Protection of Personal Information), and by other privacy laws if other countries are added. | Should | Draft |
| CLI-014 | Clients and contacts shall be shared across the group. Each client shall have a **client account** per legal entity it trades with, holding that entity's billing currency, payment terms, credit limit and invoice recipients. | Must | Draft |
| CLI-015 | Staff shall only see a client's financial data (invoices, balances, payments) for entities where they have a role. | Must | Draft |
| CLI-016 | Each client shall record the **originating legal entity**: the group company that first introduced the client. It is required, set on creation, and shown on the client page. | Must | Draft |
| CLI-017 | The originating entity shall only be changed by an administrator, with a reason, and the change audited. Adding client accounts for other entities shall not change it. | Must | Draft |
| CLI-018 | The system shall also record the date the client was introduced and the staff member who introduced them. | Should | Draft |
| CLI-019 | Client lists and reports shall be filterable by originating entity, and show which entities the client trades with. | Should | Draft |
| CLI-020 | Client names shall be stored in Japanese (with kana reading) and in English / romanised form; documents use the form matching their language. | Must | Draft |
| CLI-021 | Administrators shall be able to mark client attributes as **controlled by the originating entity**. Only users with an editing role in the originating entity (or administrators) may change those attributes; users of other entities can view them and propose changes. | Must | Draft |
| CLI-022 | Proposed changes to controlled attributes shall be sent to the originating entity for approval, and applied only when approved; all proposals and decisions are audited. | Must | Draft |
| CLI-023 | By default, the following attributes shall be controlled by the originating entity: legal name (Japanese, kana reading, English), tax registration numbers, default payment terms, and key contacts (primary and billing contacts). Administrators may add or remove attributes from this list. | Must | Draft |
| CLI-025 | Changes and change proposals made by clients in the client portal (POR-011, POR-012) shall be recorded with the portal user as the author; proposals shall go to the originating entity in the same work queue as staff proposals (CLI-024). | Must | Draft |
| CLI-024 | Users of the originating entity shall see pending change proposals in a work queue and be notified of new ones; the proposer is notified of the decision. | Should | Draft |
| CLI-013 | The system shall record a client's qualified invoice issuer registration number (T + 13 digits) where they have one, for information. | Could | Draft |

## 4. UI
- **Client list:** searchable, filterable (status, type), export to CSV.
- **Client detail:** tabs for Details, Contacts, Addresses, Assets, Invoices, Payments, Activity log.
- **Create/edit client** form with duplicate warning.

## 5. Interfaces
**Provides:** client CRUD and search API; client summary API.
**Publishes:** ClientCreated, ClientUpdated, ClientArchived, ClientsMerged.
**Depends on:** Platform (auth, audit). Reads summaries from Asset, Invoicing, Reconciliation.

## 6. Data
Client, Contact, Address, known payer names. See [data model](../data-model.md).

## 7. Open questions
OQ-015 (payment terms conventions).
