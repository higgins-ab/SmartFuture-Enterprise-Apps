# Open questions

Answer a question by opening a PR that moves it to the **Answered** table and updates the
affected spec files. Reference the OQ number in the PR description.

## Open
| ID | Question | Affects | Owner | Status |
|---|---|---|---|---|
| OQ-008 | Confirm with SmartFuture's tax adviser: qualified invoice content, consumption tax rounding method, invoice numbering, and record retention periods. Is SmartFuture a registered qualified invoice issuer (registration number)? | Invoicing, NFR | | Open |
| OQ-009 | Mizuho API: which account(s), contract and cost, onboarding and authentication, rate limits, history available, whether calls must come from a registered fixed IP address, and any registration needed (see integrations/mizuho-bank.md §4)? | Reconciliation, Integration | | Open |
| OQ-032 | Home hosting set-up: which Mac is production (proposed: Mac Studio M1)? Is a small UPS needed as well as the house batteries (proposed: yes)? Backup mobile line? When to move to a fixed IP address, and on which plan? | Hosting | | Open |
| OQ-011 | Confirm the rest of the tech stack: TypeScript for the web screens, PostgreSQL, and which Swift web framework (Vapor or Hummingbird, chosen by a prototype)? (Backend language and who builds it: answered.) | Architecture | | Open |
| OQ-012 | Which local AI model and runtime? To be chosen by a trial on sample transactions (ADR-0009). Is a hosted fallback processed in Japan acceptable if the local model is not accurate enough? (Local hosting: answered.) | Reconciliation | | Open |
| OQ-025 | Odoo Online: is SmartFuture on a **Custom** plan (Odoo's version 18 documentation limits external API access to it; confirm for version 20)? Confirm the asset register, API rate limits, test databases before upgrades, and API version. | Accounting connector | | Open |
| OQ-028 | Confirm non-functional targets: hours the system must be available, support hours, and growth assumptions (NFR-004, NFR-005, NFR-019, NFR-050). (Backups, longest outage and who provides support: answered.) | NFR | | Open |
| OQ-037 | Client portal: how do clients sign in, and is it delivered before or after the iPhone app? (Editable details: answered.) | Client portal | | Open |
| OQ-035 | Client data outside Japan: Odoo in Singapore with backups in Europe and Canada, and encrypted backups in iCloud. Confirm with an adviser what APPI requires (e.g. client notice or consent, checks on the providers) before client data is sent. | Accounting connector, Hosting, Privacy | | Open |
| OQ-039 | Which tunnel service? Can it read the traffic, where is traffic processed, and what does it cost? | Hosting, Security, Privacy | | Open |
| OQ-029 | Mobile app scope: which tasks beyond those in the mobile apps spec §3 (e.g. invoicing, reconciliation review, reports)? Is offline working needed for service and warehouse staff? Rough timing for iPad and Android? | Mobile apps | | Open |
| OQ-030 | Mobile app distribution and devices: company-owned or personal phones? Is a device management (MDM) service used? Distribute privately (e.g. Apple Business Manager custom app) or via TestFlight during pilot? Later: who holds the Google Play developer account (Android private distribution via managed Google Play)? (Apple Developer account: answered.) | Mobile apps, Security | | Open |

## Answered
| ID | Question | Answer | Date | Applied in |
|---|---|---|---|---|
| OQ-028 (part) | Who repairs the system if a Mac fails while the owner is away? | **The owner, remotely.** | 2026-12-27 | NFR-050, NFR-074, ADR-0008 |
| OQ-032 (part) | Fixed IP address or tunnel? Where do backups go? | **A secure tunnel to start with, a fixed IP address later. Backups go to the owner's Mac (taken to be the Mac mini) and then to iCloud for now;** other options when data grows. | 2026-12-27 | ADR-0008, NFR-015, NFR-028, NFR-058, NFR-059, NFR-061, NFR-071–073, architecture §6, README §3.1 |
| OQ-028 (part) | How long an outage is acceptable? | **No more than 24 hours.** | 2026-12-27 | NFR-005, NFR-061 |
| OQ-032 (part) | Internet provider and backup power? | **NURO; two Powerwall 3 house batteries.** Suitability still to confirm. | 2026-12-27 | ADR-0008 |
| OQ-033 | Who can unlock the production Mac if the owner is away? | **A second trusted person at home.** | 2026-12-27 | NFR-070, ADR-0008 |
| OQ-038 | Who enters staff holidays, and do they need approval? | **Staff enter their own.** Approval was not specified: assumed not needed, and can be switched on as a setting. | 2026-12-27 | SCH-011, SCH-012, CFG registry |
| OQ-006 | Is service scheduling in scope? | **Yes: a calendar of scheduled work, national holidays and staff holidays.** | 2026-12-27 | New [Scheduling](components/11-scheduling.md) component; README, architecture, data model, CFG registry |
| OQ-028 (part) | How often is data backed up? | **Daily, plus hourly copies of changes.** | 2026-12-27 | NFR-005, NFR-028, NFR-069, ADR-0008 |
| OQ-013 | Which identity provider for staff? | **Apple (Sign in with Apple)**, behind a replaceable connector. The Apple Developer account (MOB-070) is therefore needed from phase 1. | 2026-12-27 | PLT-001, PLT-026, PLT-027, MOB-003, NFR-030, CFG registry |
| OQ-015 | Which payment terms? | **Payment by the end of the month following the invoice** (翌月末払い), as the default. | 2026-12-27 | INV-009, CFG registry |
| OQ-016 | Is purchasing in scope? | **No. For now only stock is tracked;** goods receipts are recorded by hand. | 2026-12-27 | README §3, Inventory §1 |
| OQ-020 | Which intercompany transactions are needed? | **None for now: there is only one company.** Left for later design; the data model must not prevent it. | 2026-12-27 | ADR-0004, STK-035, INV-022, README §3 |
| OQ-033 (part) | How does the encrypted production Mac restart after a power cut? | **It restarts automatically, then needs a login to unlock it.** | 2026-12-27 | NFR-064, NFR-068, ADR-0008 |
| OQ-036 | What monthly running cost is acceptable? | **Not decided. It is a run-time setting, not hard-coded.** | 2026-12-27 | NFR-014, CFG registry |
| OQ-037 (part) | Which details can clients change in the portal? | **Directly:** phone numbers, site and delivery addresses, non-key contacts. **With approval:** legal name, tax registration, primary and billing contacts. **Staff only:** everything else. | 2026-12-27 | POR-011–013, CFG registry |
| OQ-034 | Client portal: which tasks and which phase? | **Clients see their invoices and change some of their details. Delivered after the staff web app.** Products, service requests and online payment are not included. | 2026-12-27 | POR-005–007, POR-011–014, CLI-025, AST-015 (withdrawn), CFG registry, README §3.1 |
| OQ-001 | Will clients need self-service access? | **Yes.** Tasks and phase: see OQ-034. | 2026-12-27 | New [Client portal](components/10-client-portal.md) component; README, architecture, data model, PLT-025, NFR-067 |
| OQ-003 | Where is data held today, and how much? | **Limited data; it will be entered by hand.** Import tools are no longer needed for launch. | 2026-12-27 | CLI-011, CAT-010, STK-034, NFR-052, NFR-053 |
| OQ-011 (part) | Which language for the backend? | **Swift for the backend and iPhone app.** | 2026-12-27 | ADR-0010, ADR-0007, architecture §6 |
| OQ-011 (part) | Who builds the system, and with what tools? | **Built with Claude Code, using Xcode where possible.** | 2026-12-27 | Architecture §6 |
| OQ-012 (part) | Which AI provider? | **Prefer a model hosted on SmartFuture's own 64 GB Mac mini.** | 2026-12-27 | ADR-0009, REC-030, REC-031, REC-034, REC-035, NFR-015, NFR-066 |
| OQ-015 (part) | Who pays bank transfer fees? | **The client.** | 2026-12-27 | INV-027, REC-023, CFG registry |
| OQ-018 | Which stock locations exist today? | **One: the owner's home.** | 2026-12-27 | CFG registry |
| OQ-025 (part) | Which Odoo hosting region? | **Singapore.** | 2026-12-27 | INT-031, NFR-015 |
| OQ-010 | Where does production run? | **At home on SmartFuture's Apple hardware, with a paid fixed IP address** (cloud hosting declined). Reconfirmed for now on 2026-12-27, but starting with a tunnel: see OQ-032. | 2026-12-12 | ADR-0008, NFR-004, NFR-028, NFR-029, NFR-057–065, architecture §6 |
| OQ-031 | Which front end first? | **Web app first (phase 1); iPhone app in phase 2.** | 2026-12-12 | README §3.1, ADR-0007, mobile apps spec |
| OQ-030 (part) | Who holds the Apple Developer account? | **The SmartFuture project owner holds it.** Recommended: enrol as an organisation (in SmartFuture's legal name) rather than as an individual, so the app is published under the company's name, and add other team members to the account so access does not depend on one person. | 2026-12-07 | MOB-070 |
| OQ-029 (part) | iPad and Android? Native or cross-platform? | **iPad and Android later; native apps preferred** (Swift/SwiftUI for Apple, Kotlin/Jetpack Compose for Android). | 2026-12-07 | ADR-0007, MOB-010–012, NFR-054 |
| OQ-002 | Does "stock" include SmartFuture's own warehouse inventory? | **Yes.** Warehouse stock is tracked as well as products at clients. | 2026-12-06 | New [Inventory](components/07-inventory.md) component; architecture, data model, assets |
| OQ-004 | Which country and privacy law? | **Japan only today; APPI applies.** Must be able to add other countries later. | 2026-12-06 | README, NFR-009, NFR-015, CLI-012, ADR-0003 |
| OQ-019 | Could future locations be separate legal entities? | **Yes: the system must be multi-entity.** | 2026-12-06 | ADR-0004; PLT-012, PLT-016–019, CLI-014–015, CAT-013, AST-014, STK-003, STK-035, INV-005, INV-021–022, REC-004, REC-025, NFR-016; data model, architecture |
| OQ-017 | How should stock be valued, and are rental units depreciated here? | **Average cost** (moving weighted average per product per legal entity). **Rental fleet depreciation only in the accounting system.** | 2026-12-06 | STK-014, STK-040–049; data model; ADR-0003 |
| OQ-021 | Shared clients and catalogue across entities? | **Clients shared**, recording which company introduced them. **Catalogue and core pricing shared**; countries can have their own prices; companies can give discounts when selling. | 2026-12-07 | CLI-016–019, CAT-013, CAT-015–021, INV-003, INV-024–025, ADR-0004, data model |
| OQ-024 | Does the originating entity affect anything beyond reporting? | **It may control permission to change certain client attributes.** Which attributes: OQ-026. | 2026-12-07 | CLI-021–022, PLT-023, ADR-0004 |
| OQ-025 (part) | Odoo edition, version and hosting? | **Odoo 20, Enterprise edition, on Odoo Online.** | 2026-12-07 | INT-026, INT-029–030, integrations/accounting.md §4 |
| OQ-026 | Which client attributes are controlled by the originating entity, and can other entities propose changes? | **Yes to both:** legal name, tax registration, payment terms and key contacts are controlled; other entities can propose changes for approval. | 2026-12-07 | CLI-022–024 |
| OQ-027 | Discount limits per role? Client-specific prices? Invoice-level discounts? | **Invoice-level discounts allowed. Discount limits per role and client-specific prices are run-time settings** (on/off and values per entity). | 2026-12-07 | CAT-009, CAT-018, CAT-019, CFG registry |
| OQ-014 | Invoice approval above an amount? | **Run-time setting** per entity (on/off and threshold), default off. | 2026-12-07 | INV-026, CFG registry |
| OQ-022 | Group reporting currency; how many entities? | **Number of companies and locations is configurable at run time with no limit**; reporting currency is a group setting (default JPY). | 2026-12-07 | CFG-020–024, PLT-019, NFR-018, ADR-0006 |
| OQ-007 | Which accounting system? | **Odoo**, but it must be replaceable by another package later. | 2026-12-07 | ADR-0005, integrations/accounting.md (INT-009–028), INV-014 |
| OQ-023 | Should parts of this system use Odoo's own apps? | **No.** All business functions are built in this system; Odoo only keeps the books, through a replaceable connector. | 2026-12-07 | ADR-0005, architecture.md §2, integrations/accounting.md, REC-034 |
| OQ-009 (part) | Mizuho: API or file import? | **API route.** File import kept only as fallback. | 2026-12-07 | integrations/mizuho-bank.md, REC-001, REC-002, INT-003 |
| OQ-005 | Which languages? | **English and Japanese for everything** (screens, documents, emails, reference data). | 2026-12-07 | PLT-011, PLT-020–022, CLI-020, CAT-014, INV-006, INV-007, INV-023, REC-013, NFR-017 |
| OQ-005 (part) | Which currencies and tax regimes? | **JPY only today, all clients in Japan; system must be multi-currency and multi-location capable.** Japan consumption tax and qualified invoice system apply. UI languages still open (see OQ-005 above). | 2026-12-06 | ADR-0003, PLT-012–015, CAT-003/005, INV-004/018–020, REC-004/022 |
