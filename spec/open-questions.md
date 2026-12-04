# Open questions

Answer a question by opening a PR that removes it from this list and updates the affected
spec files. Reference the OQ number in the PR description.

| ID | Question | Affects | Owner | Status |
|---|---|---|---|---|
| OQ-001 | Will clients ever need self-service access (view invoices, pay, log service requests)? If so, is it a later phase? | Scope, Platform | | Open |
| OQ-002 | Does "stock" include SmartFuture's own warehouse inventory (stock levels, purchasing, locations), or only units held by clients? | Assets, Catalogue | | Open |
| OQ-003 | Where are clients, products and assets held today (spreadsheets, another system)? Approximate volumes? | Clients, Catalogue, Assets (migration) | | Open |
| OQ-004 | Which country/countries does SmartFuture operate in, and which privacy law applies (e.g. Japan APPI, UK/EU GDPR)? | Platform, NFR | | Open |
| OQ-005 | Which currencies, tax regimes (e.g. Japan consumption tax / qualified invoice system, VAT) and UI languages are needed? | Catalogue, Invoicing, Platform | | Open |
| OQ-006 | Is service scheduling / engineer dispatch in scope, or only recording completed service work? | Assets | | Open |
| OQ-007 | Which accounting system is used, and what export format does it need? | Invoicing | | Open |
| OQ-008 | What are the legal requirements for invoice content, numbering and record retention? | Invoicing, NFR | | Open |
| OQ-009 | Which Mizuho entity and account(s)? Is API access available under SmartFuture's contract? Which statement file formats can be exported? | Reconciliation, Integration | | Open |
| OQ-010 | Hosting preference (a specific cloud provider, on-premise) and running-cost target? | Architecture, NFR | | Open |
| OQ-011 | Preferred tech stack, or any in-house skills/constraints to respect? Will SmartFuture build in-house or with a supplier? | Architecture | | Open |
| OQ-012 | Which AI provider (e.g. Anthropic Claude via API), and are there data residency requirements for sending transaction data to it? | Reconciliation | | Open |
| OQ-013 | Which identity provider does SmartFuture use for staff accounts (e.g. Microsoft 365 / Entra ID, Google Workspace)? | Platform | | Open |
| OQ-014 | Do invoices need approval by a second person before issue above a certain amount? | Invoicing | | Open |
