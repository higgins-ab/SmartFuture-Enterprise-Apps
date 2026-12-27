# Architecture

Status: Draft. The backend is **one application made of separate modules**, sharing one
database, not microservices ([ADR-0002](decisions/ADR-0002-modular-backend.md), accepted).
"Service" below means a module of that application.

## 1. Component overview

```mermaid
flowchart LR
  subgraph UI["Web app (complete front end, one area per component)"]
    UC[Clients UI]
    UK[Catalogue UI]
    UA[Assets UI]
    US[Stock UI]
    UI2[Invoicing UI]
    UR[Reconciliation UI]
    USch[Calendar UI]
    UAdm[Admin UI]
    UCfg[Configuration console]
  end

  PORTAL["Client portal<br/>(self-service, clients only)"]
  IOS["Native mobile apps<br/>iPhone first; iPad, Android later"]
  APNS["Push services<br/>(Apple; Google later)"]

  subgraph Backend
    CLI[Client service]
    CAT[Catalogue service]
    AST[Asset service]
    STK[Inventory service]
    INV[Invoicing service]
    REC[Reconciliation service]
    SCH[Scheduling service]
    CFG[Configuration service]
    PLT["Platform: identity, audit,<br/>documents, notifications"]
  end

  DB[(Database)]
  AI["AI matching model<br/>(local, on the Mac mini)"]
  BANK["Mizuho Bank API<br/>(file import fallback)"]
  ACC["Accounting package<br/>(Odoo at launch)"]
  ACON[Accounting connector]
  MAIL[Email]

  UC --> CLI
  UK --> CAT
  UA --> AST
  US --> STK
  UI2 --> INV
  UR --> REC
  USch --> SCH
  UAdm --> PLT
  IOS -- "same APIs as web" --> Backend
  PORTAL -- "own client's data only" --> Backend
  PLT --> APNS
  APNS -.-> IOS
  UCfg --> CFG

  SCH --> CLI
  SCH --> AST
  AST --> CLI
  AST --> CAT
  AST --> STK
  STK --> CAT
  INV --> CLI
  INV --> CAT
  INV --> AST
  REC --> INV
  REC --> CLI
  REC --> AI
  REC --> BANK
  PLT --> MAIL
  INV --> ACON
  REC --> ACON
  STK --> ACON
  ACON --> ACC

  CLI & CAT & AST & STK & INV & REC & SCH & PLT & CFG --> DB
```

| Component | Responsibility | Spec |
|---|---|---|
| Client service | Clients, contacts, addresses, billing details | [clients](components/01-clients.md) |
| Catalogue service | Products, services, prices, rental terms | [catalogue](components/02-catalogue.md) |
| Asset service | Units bought/rented by clients, serial numbers, rentals, service history | [assets](components/03-customer-assets.md) |
| Inventory service | SmartFuture's own stock by location: receipts, transfers, dispatch, returns, parts, counts | [inventory](components/07-inventory.md) |
| Invoicing service | Invoices, credit notes, recurring rental invoices, expected payments | [invoicing](components/04-invoicing.md) |
| Reconciliation service | Bank statement import, AI-assisted matching, payment status | [reconciliation](components/05-reconciliation.md) |
| Platform | Sign-in, roles, audit log, PDF generation, email, scheduled jobs, English/Japanese | [platform](components/06-platform.md) |
| Mobile apps | Native apps (iPhone first; iPad and Android later) for field service, warehouse, sales and approvals; same backend APIs as the web app | [mobile apps](components/09-mobile-apps.md) |
| Scheduling service | Calendar of scheduled work, national holidays and staff holidays | [scheduling](components/11-scheduling.md) |
| Client portal | Self-service for clients: own invoices and details | [client portal](components/10-client-portal.md) |
| Configuration | Run-time settings, feature switches, companies, countries and locations; separate console | [configuration](components/08-configuration.md) |
| Accounting connector | Sends accounting documents (invoices, payments, bank lines, stock values, rental assets) to the accounting package; one connector per package, Odoo first | [accounting](integrations/accounting.md) |

## 2. Dependency rules
- Dependencies point one way: Reconciliation → Invoicing → Assets → Inventory → Clients/Catalogue.
  Scheduling → Assets → Clients in the same way.
  Lower components never call higher ones; they publish events instead.
- Each service owns its data. Other services read it through that service's API, not
  directly from its tables.
- **Several front ends, one backend:** the web app, the client portal and the native mobile apps (iPhone
  first, iPad and Android later) call the same versioned backend APIs; none holds business rules
  ([ADR-0007](decisions/ADR-0007-web-and-native-mobile.md)).
- **Policies are configuration.** Limits, thresholds, approvals, optional features and the
  number of companies, countries and locations are read from the Configuration service at
  run time, never hard-coded ([ADR-0006](decisions/ADR-0006-runtime-configuration.md)).
- **No dependency on any external product.** Every outside system (accounting package, bank,
  AI provider, email, identity provider) sits behind an interface defined by this system,
  with a connector per product. Business components use only that interface and this
  system's own codes, and never store a product-specific identifier outside the connector.
  Replacing a product means writing a new connector and its configuration. See
  [ADR-0005](decisions/ADR-0005-accounting-connector.md).

## 3. Key flows

### 3.1 Sale or rental → invoice → payment → reconciliation
```mermaid
sequenceDiagram
  actor Staff
  participant STK as Inventory service
  participant AST as Asset service
  participant INV as Invoicing service
  participant REC as Reconciliation service
  participant BANK as Mizuho Bank
  participant AI as AI matching

  Staff->>AST: Record sale/rental of catalogue item to client
  AST->>STK: Dispatch unit (serial no.) from stock location
  AST-->>INV: AssetSold / RentalStarted event
  INV->>INV: Create draft invoice (or rental schedule)
  Staff->>INV: Review and issue invoice
  INV-->>REC: InvoiceIssued (expected payment, due date)
  BANK-->>REC: Statement transactions (API pull or file import)
  REC->>REC: Rule-based matching (exact reference / amount)
  REC->>AI: Unmatched transactions + open expected payments
  AI-->>REC: Suggested matches with confidence and reason
  Staff->>REC: Approve / reject / adjust suggestions
  REC-->>INV: PaymentMatched → invoice marked paid / part-paid
```

### 3.2 Service work
Staff record a service visit against a customer asset; parts used are taken from stock
(warehouse or van); billable service items create invoice lines in Invoicing; non-billable
(e.g. warranty) work is recorded only.

### 3.3 Rental return
Staff end the rental in Assets; Inventory receives the unit back into a chosen location with
its condition (ready to rent, needs repair, write-off); rental billing stops.

### 3.4 Stock receipt
Warehouse staff record goods arriving (product, quantity, serial numbers, unit cost and
currency); the stock becomes available to sell or rent.

## 4. Events (initial list)
| Event | Published by | Consumed by |
|---|---|---|
| ClientUpdated | Client | Invoicing (billing details cache) |
| CatalogueItemPriceChanged | Catalogue | Invoicing (future invoices only) |
| AssetSold / RentalStarted / RentalEnded | Asset | Invoicing, Inventory |
| ServiceRecorded | Asset | Invoicing (if billable), Inventory (parts used) |
| JobScheduled / JobChanged / JobCompleted / JobCancelled | Scheduling | Platform (notifications) |
| StockReceived / StockMoved / StockAdjusted | Inventory | (reporting) |
| StockBelowReorderLevel | Inventory | Platform (notifications) |
| InvoiceIssued / InvoiceCancelled / CreditNoteIssued | Invoicing | Reconciliation |
| PaymentMatched / MatchReversed | Reconciliation | Invoicing |

## 5. Multi-entity, multi-currency and multi-location
Built Japan-first, but every amount carries a currency, and countries, tax jurisdictions,
time zones and stock locations are data rather than hard-coded
([ADR-0003](decisions/ADR-0003-multi-currency-multi-location.md)).

The system is **multi-entity** ([ADR-0004](decisions/ADR-0004-multi-entity.md)): every
transactional record belongs to one legal entity; clients, contacts, the catalogue and
users are shared across the group. Every service API takes the entity into account, and
permission checks are made per entity in the backend.

## 6. Technology and hosting
The backend is written in **Swift**, developed in Xcode with Claude Code
([ADR-0010](decisions/ADR-0010-swift-backend.md)). The web framework, web front-end technology
and database are proposed there and still to confirm (OQ-011). For a small-scale internal system the default proposal
is one web app, one backend deployment and one relational database, packaged as containers.

Hosting: **at home, on SmartFuture's Apple hardware, through a secure tunnel at first and a
fixed IP address later**
([ADR-0008](decisions/ADR-0008-hosting-and-environments.md)). The AI matching model runs on the
Mac mini ([ADR-0009](decisions/ADR-0009-local-ai.md)).

```mermaid
flowchart LR
  subgraph Home["Home site"]
    DEV["Mac mini M4, 64 GB<br/>development + test copy"]
    LLM["AI matching model<br/>(on the Mac mini, isolated)"]
    PROD["Mac Studio M1<br/>production server<br/>(separate network, UPS)"]
    FW["Tunnel connection<br/>(later: firewall, HTTPS only)"]
  end
  NET(("Internet<br/>secure tunnel;<br/>fixed IP later"))
  USERS["Staff: web app,<br/>later iPhone app"] --> NET --> FW --> PROD
  ADMIN["Administration"] -. private VPN .-> PROD
  CLIENTS["Clients: portal"] --> NET
  PROD -- "private network" --> LLM
  PROD --> MIZ["Mizuho API"]
  PROD --> ODOO["Odoo Online<br/>(Singapore region)"]
  PROD -- "encrypted backups" --> DEV
  DEV --> BK[("iCloud<br/>off-site backups")]
  DEV -. releases .-> PROD
```
