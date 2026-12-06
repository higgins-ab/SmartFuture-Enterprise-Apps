# Open questions

Answer a question by opening a PR that moves it to the **Answered** table and updates the
affected spec files. Reference the OQ number in the PR description.

## Open
| ID | Question | Affects | Owner | Status |
|---|---|---|---|---|
| OQ-001 | Will clients ever need self-service access (view invoices, pay, log service requests)? If so, is it a later phase? | Scope, Platform | | Open |
| OQ-003 | Where are clients, products, assets and current stock held today (spreadsheets, another system)? Approximate volumes? | Clients, Catalogue, Assets, Inventory (migration) | | Open |
| OQ-005 | Which UI languages are needed at launch: Japanese only, or Japanese and English? Should invoices be available in English for some clients? | Platform, Invoicing | | Open |
| OQ-006 | Is service scheduling / engineer dispatch in scope, or only recording completed service work? | Assets | | Open |
| OQ-007 | Which accounting system is used (e.g. freee, Money Forward, Yayoi, OBIC), and what export format does it need? | Invoicing | | Open |
| OQ-008 | Confirm with SmartFuture's tax adviser: qualified invoice content, consumption tax rounding method, invoice numbering, and record retention periods. Is SmartFuture a registered qualified invoice issuer (registration number)? | Invoicing, NFR | | Open |
| OQ-009 | Which Mizuho account(s) and corporate online banking service? Is API access available under SmartFuture's contract? Which statement file formats can be exported? | Reconciliation, Integration | | Open |
| OQ-010 | Hosting preference (cloud provider and Japan region, on-premise) and running-cost target? | Architecture, NFR | | Open |
| OQ-011 | Preferred tech stack, or any in-house skills/constraints to respect? Will SmartFuture build in-house or with a supplier? | Architecture | | Open |
| OQ-012 | Which AI provider (e.g. Anthropic Claude via API)? Where is data processed, and does that meet APPI cross-border transfer rules (NFR-015)? | Reconciliation | | Open |
| OQ-013 | Which identity provider does SmartFuture use for staff accounts (e.g. Microsoft 365 / Entra ID, Google Workspace)? | Platform | | Open |
| OQ-014 | Do invoices need approval by a second person before issue above a certain amount? | Invoicing | | Open |
| OQ-015 | Which payment terms do clients use (e.g. 月末締め翌月末払い, net 30)? Who usually pays bank transfer fees? | Clients, Invoicing, Reconciliation | | Open |
| OQ-016 | Should purchasing be in scope (purchase orders to suppliers, receiving against a PO, supplier invoices), or only recording goods receipts? | Inventory | | Open |
| OQ-017 | Are rental fleet units depreciated in this system, or only in the accounting system? (Valuation method is answered: average cost.) | Inventory | | Open |
| OQ-018 | How many warehouses/stock locations today? Do service engineers carry van stock? Is barcode/QR scanning wanted? | Inventory | | Open |
| OQ-020 | Which intercompany transactions will be needed, and when (stock transfers/sales between entities, shared service work, recharges)? | Inventory, Invoicing | | Open |
| OQ-021 | Confirm: should clients and the catalogue be shared across entities (proposed in ADR-0004), or kept separate per entity? | Clients, Catalogue | | Open |
| OQ-022 | Is a group reporting currency and consolidated view needed (proposed: JPY)? Which entities are expected next, and in which countries? | Platform, Invoicing | | Open |

## Answered
| ID | Question | Answer | Date | Applied in |
|---|---|---|---|---|
| OQ-002 | Does "stock" include SmartFuture's own warehouse inventory? | **Yes.** Warehouse stock is tracked as well as products at clients. | 2026-12-06 | New [Inventory](components/07-inventory.md) component; architecture, data model, assets |
| OQ-004 | Which country and privacy law? | **Japan only today; APPI applies.** Must be able to add other countries later. | 2026-12-06 | README, NFR-009, NFR-015, CLI-012, ADR-0003 |
| OQ-019 | Could future locations be separate legal entities? | **Yes: the system must be multi-entity.** | 2026-12-06 | ADR-0004; PLT-012, PLT-016–019, CLI-014–015, CAT-013, AST-014, STK-003, STK-035, INV-005, INV-021–022, REC-004, REC-025, NFR-016; data model, architecture |
| OQ-017 (part) | How should stock be valued? | **Average cost.** Specified as moving weighted average per product per legal entity. | 2026-12-06 | STK-014, STK-040–048; data model; ADR-0003 |
| OQ-005 (part) | Which currencies and tax regimes? | **JPY only today, all clients in Japan; system must be multi-currency and multi-location capable.** Japan consumption tax and qualified invoice system apply. UI languages still open (see OQ-005 above). | 2026-12-06 | ADR-0003, PLT-012–015, CAT-003/005, INV-004/018–020, REC-004/022 |
