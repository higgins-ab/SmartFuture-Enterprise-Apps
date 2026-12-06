# Non-functional requirements

Status: Draft. Figures are initial proposals for a small-scale internal system.

| ID | Area | Requirement | Priority | Status |
|---|---|---|---|---|
| NFR-001 | Scale | Support up to 50 named users, 20 concurrent; 10,000 clients; 50,000 assets; 10 stock locations and 100,000 stock movements per year; 20,000 invoices and 50,000 bank transactions per year, without redesign. | Must | Draft |
| NFR-002 | Performance | Searches and page loads complete in under 2 seconds for 95% of requests. | Should | Draft |
| NFR-003 | Performance | AI suggestions for a day's unmatched transactions are available within 5 minutes of import. | Should | Draft |
| NFR-004 | Availability | Available during SmartFuture business hours with 99.5% monthly availability; planned maintenance outside business hours. | Should | Draft |
| NFR-005 | Backup | Database backed up daily with point-in-time recovery; restore tested quarterly. RPO ≤ 24h (target 1h), RTO ≤ 1 business day. | Must | Draft |
| NFR-006 | Security | All traffic encrypted in transit (TLS); data encrypted at rest. | Must | Draft |
| NFR-007 | Security | Principle of least privilege for users and services; no shared accounts. | Must | Draft |
| NFR-008 | Security | Dependencies scanned for known vulnerabilities; critical issues fixed within 14 days. | Should | Draft |
| NFR-009 | Privacy | Personal data handled per APPI (Japan), including stated purpose of use, security measures, and disclosure/correction/deletion requests where not overridden by financial record retention. Other countries' laws are assessed when a location is added. | Must | Draft |
| NFR-015 | Data residency | Data hosted in Japan by default (OQ-010); any transfer abroad, including to the AI provider (OQ-012), must meet APPI cross-border transfer rules. | Should | Draft |
| NFR-016 | Data segregation | Access control shall enforce legal-entity boundaries in the backend, not only in the UI; automated tests shall prove a user cannot read or change another entity's data without a role there. | Must | Draft |
| NFR-017 | Localisation | All user-facing text is externalised for translation; a release shall not contain untranslated English or Japanese text; layouts shall be tested in both languages. | Must | Draft |
| NFR-018 | Configurability | No release or restart shall be needed to add a legal entity, country (with supported rules), stock location, bank account or user, or to change any setting in the registry. | Must | Draft |
| NFR-010 | Retention | Invoices, credit notes, bank transactions, matches and stock records retained for at least the period required by Japanese tax law (generally 7 years, longer in some cases; to confirm in OQ-008). | Must | Draft |
| NFR-011 | Audit | Audit log is append-only and retained at least as long as financial records. | Must | Draft |
| NFR-012 | Usability | Works in current Chrome, Edge and Safari on desktop; usable on tablet/phone for service and warehouse staff. | Should | Draft |
| NFR-013 | Maintainability | Each component has automated tests covering its "Must" requirements. | Should | Draft |
| NFR-014 | Cost | Running cost appropriate to a small business; target to be set in OQ-010. | Should | Draft |
