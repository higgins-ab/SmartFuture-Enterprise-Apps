# Non-functional requirements

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | NFR |

Figures are initial proposals for a small-scale internal system that must grow to several
companies and countries. Targets marked *(confirm)* are to be agreed in OQ-028. IDs are not
in numeric order because requirements are grouped by area and IDs are never renumbered.

## 1. Capacity and growth
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-001 | **Launch volumes:** 50 named users (20 concurrent); 10,000 clients; 50,000 customer assets; 10 stock locations and 100,000 stock movements a year; 20,000 invoices and 50,000 bank transactions a year. | Must | Draft |
| NFR-019 | **Growth without redesign:** at least 10 legal entities, 10 countries, 100 stock locations, 200 users and 5× launch volumes, by adding resources only (no code or schema redesign). | Must | Draft |

## 2. Performance
Measured at launch volumes, from a user in Japan on a normal office connection.

| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-002 | Screens and searches respond in under 2 seconds for 95% of requests, and under 5 seconds for 99%. | Must | Draft |
| NFR-020 | A rental billing run producing 1,000 draft invoices completes in under 10 minutes; a single invoice PDF is generated in under 5 seconds. | Should | Draft |
| NFR-021 | A day's bank transactions for one account are imported and rule-matched in under 1 minute. | Should | Draft |
| NFR-003 | AI suggestions for a day's unmatched transactions are available within 5 minutes of import. | Should | Draft |
| NFR-022 | Standard reports (aged debtors, stock on hand, stock value) for one entity run in under 10 seconds; group-wide versions in under 60 seconds. | Should | Draft |
| NFR-055 | Each mobile app opens to a usable screen in under 2 seconds, and its screens respond in under 2 seconds on a 4G connection for 95% of requests; a barcode scan is recognised in under 1 second. | Should | Draft |
| NFR-023 | Long-running work (billing runs, imports, exports, report generation) runs in the background with visible progress; users are never blocked waiting for it. | Must | Draft |

## 3. Availability and resilience
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-004 | 99% monthly availability during business hours (08:00–20:00 in each entity's time zone, working days), reflecting a single home site *(confirm)*. Planned maintenance outside those hours, announced 3 working days ahead. | Should | Draft |
| NFR-024 | **Graceful degradation:** if an external system is unavailable (Mizuho API, accounting package, AI provider, email), core work continues. Bank import falls back to file upload; accounting documents and emails are queued and sent later; reconciliation continues with rules and manual matching. | Must | Draft |
| NFR-025 | Scheduled jobs and integrations are safe to re-run: a failure or retry never creates duplicate invoices, payments, stock movements or accounting postings. | Must | Draft |
| NFR-026 | Events between components are delivered at least once and never lost, even if a component restarts; consumers ignore duplicates. | Must | Draft |
| NFR-027 | Deployments of new versions cause no downtime in business hours. | Should | Draft |

## 4. Backup and disaster recovery
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-005 | All business data (database and stored documents) is backed up in full at least **daily**; hourly copies of changes are added by NFR-069. The system is never out of service for more than 24 hours, including weekends and holidays (**RTO ≤ 24 hours**). Restore tested quarterly. | Must | Draft |
| NFR-069 | Between daily backups, database changes are also copied off-site at least hourly, so that issued invoices and their numbers are not lost (**RPO ≤ 1 hour**). | Must | Draft |
| NFR-028 | Each backup is copied to a second Mac and then to an **off-site** location (not the house where production runs): **iCloud** for now, reviewed as data grows. Backups are retained for 35 days (daily) and 12 months (monthly). | Must | Draft |
| NFR-071 | Backups are encrypted before they leave the production Mac, so neither the storage provider nor anyone with access to the storage account can read them. The decryption key is kept separately from the backups, with a copy outside the home. | Must | Proposed |
| NFR-072 | Each backup is a separate dated copy that later backups never overwrite. Deleting files on the Mac mini, or losing it, does not remove every off-site copy. | Must | Proposed |
| NFR-073 | The owner is alerted if a daily backup or hourly copy has not reached the off-site location within 2 hours of its due time. | Must | Proposed |
| NFR-029 | A documented disaster recovery plan exists, covering loss of the production Mac and loss of the home site; a full recovery onto the other Mac from off-site backups is rehearsed at least once a year. | Must | Draft |

## 4a. Home hosting safeguards (ADR-0008)
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-057 | The production Mac, router and fibre terminal are on a UPS that keeps them running for at least 30 minutes and triggers a clean shutdown before the battery runs out; the Mac restarts automatically when power returns. | Must | Draft |
| NFR-058 | The system is reached on SmartFuture's own web address, through a secure tunnel at first and a fixed IPv4 address later; changing between them needs no application change. A backup mobile (4G/5G) connection is recommended so staff can keep working if the line fails. | Must | Draft |
| NFR-059 | Only the application's HTTPS address is reachable from the internet, with a trusted TLS certificate and rate limiting. With the tunnel, no inbound port is open on the home network; with a fixed IP address, only port 443 is, through a firewall and reverse proxy; all other access, including administration and the test environment, is only over a private VPN. | Must | Draft |
| NFR-060 | The production server is on a separate network segment (VLAN or separate router network) from other home devices. | Must | Draft |
| NFR-061 | If the production Mac fails, the system can be restored onto the other Mac from the Mac mini's copy or the off-site backups within the recovery time target (NFR-005); the steps are documented. | Must | Draft |
| NFR-074 | The owner can move the system from a failed production Mac to the Mac mini entirely remotely, over the private VPN, following written steps and within the recovery time target (NFR-005). This is rehearsed remotely as part of the yearly recovery test (NFR-029). | Must | Draft |
| NFR-062 | An external monitoring service checks the system every few minutes and alerts the owner's phone when it is unreachable or slow. | Must | Draft |
| NFR-063 | macOS, container runtime and application security updates are applied at least monthly, and critical security updates within 7 days, at planned times outside business hours. | Must | Draft |
| NFR-064 | Production runs from encrypted disks; after a power loss the Mac restarts automatically, then waits for an authorised person to log in and unlock the disk before the system starts. The procedure is documented, and the external monitoring (NFR-062) alerts the owner that a login is needed. | Must | Draft |
| NFR-066 | The AI model service on the Mac mini accepts requests only from the production server over the private network, is kept separate from development and test, and keeps no prompts or business data after answering; the log required by REC-033 is held in production. | Must | Draft |
| NFR-068 | An authorised person can unlock the production Mac's disk remotely after a restart, over the private VPN only. The VPN therefore runs on the router or another device that does not depend on the locked Mac. | Should | Draft |
| NFR-070 | A second trusted person at home can restart and unlock the production Mac when the owner is unavailable, using their own login and a short written procedure (English and Japanese). Their login gives no access to business data in the application. | Must | Draft |
| NFR-065 | The production Mac is used only as a server: no personal use, browsing or unrelated software. | Should | Draft |

## 5. Security
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-006 | All traffic encrypted in transit (TLS 1.2 or later); all data encrypted at rest, including backups and file storage. | Must | Draft |
| NFR-007 | Least privilege for users and services; no shared accounts; service accounts have only the permissions they need. | Must | Draft |
| NFR-067 | The client portal is rate limited, locks out repeated failed sign-ins, and is covered by the penetration test (NFR-032) before it is opened to clients. | Must | Draft |
| NFR-030 | Staff sign in through the staff identity provider with multi-factor authentication (PLT-001). Idle sessions time out after a configurable period (default 30 minutes). | Must | Draft |
| NFR-031 | The application meets **OWASP ASVS Level 2**, verified before go-live. | Must | Draft |
| NFR-032 | An independent penetration test is carried out before go-live and then yearly, and after major changes; high and critical findings are fixed before go-live. | Must | Draft |
| NFR-008 | Dependencies and container images are scanned for known vulnerabilities on every build; critical issues are fixed within 7 days and high within 30 days. | Must | Draft |
| NFR-033 | Secrets (bank API credentials, Odoo API keys, AI provider keys) are held in a secrets manager, never in code or configuration, and rotated at least yearly or when staff with access leave. | Must | Draft |
| NFR-034 | Security events (sign-ins, failed sign-ins, permission changes, configuration changes, bulk exports, bank and accounting connector changes) are logged and alert administrators when unusual. | Must | Draft |
| NFR-035 | Bank account numbers and tax registration numbers are masked on screens and exports except for users who need them. | Should | Draft |
| NFR-036 | Test and development environments never hold real personal or bank data unless masked. | Must | Draft |

## 6. Privacy and data residency
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-009 | Personal data is handled per APPI (Japan): stated purposes of use, security measures, and handling of disclosure, correction and deletion requests where financial record retention does not override them. Other countries' laws are assessed before an entity in that country is activated. | Must | Draft |
| NFR-015 | Data is hosted in Japan by default (ADR-0008), including AI matching (ADR-0009). The exceptions are accounting data in Odoo Online, hosted in Singapore with backups in other countries (INT-031), and encrypted backups in iCloud, whose storage country is not confirmed (NFR-028). Any transfer abroad meets APPI cross-border transfer rules (OQ-035). | Must | Draft |
| NFR-037 | A record of personal data held (what, where, why, retention) is kept up to date as part of the system documentation. | Should | Draft |
| NFR-038 | In a suspected data breach, the system can identify which clients, contacts and records were affected, to support reporting to the authorities and the people affected. | Should | Draft |

## 7. Data integrity and segregation
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-016 | Legal-entity boundaries are enforced in the backend, not only in the UI; automated tests prove a user cannot read or change another entity's data without a role there. | Must | Draft |
| NFR-039 | Money is calculated exactly (integers in minor units, decimals for average costs; never floating point), per ADR-0003. | Must | Draft |
| NFR-040 | Automated daily checks confirm that stock balances equal the sum of movements, invoice totals equal the sum of lines and tax, and matched amounts equal allocations; differences alert administrators. | Should | Draft |

## 8. Compliance, records and audit
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-010 | Invoices, credit notes, bank transactions, matches, stock records and accounting documents are retained for at least the period required by Japanese tax law (generally 7 years, longer in some cases; confirm in OQ-008), and per local law for other entities. | Must | Draft |
| NFR-041 | Electronic records of invoices and credit notes meet Japan's Electronic Books Maintenance Act (電子帳簿保存法): protection against undetected change (or a change history), and search by transaction date, amount and counterparty (INV-017). Confirm details with the tax adviser (OQ-008). | Must | Draft |
| NFR-011 | The audit log is append-only, covers data and configuration changes, and is retained at least as long as financial records. | Must | Draft |

## 9. Usability and accessibility
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-012 | The web app works in current Chrome, Edge and Safari on desktop and laptop. Mobile tasks are provided by native mobile apps: iPhone first, iPad and Android later (MOB-001, MOB-010, MOB-011). | Must | Draft |
| NFR-054 | Each mobile app follows its platform's design guidelines (Apple Human Interface Guidelines; Material Design for Android) and accessibility features (larger text sizes, VoiceOver / TalkBack). | Should | Draft |
| NFR-017 | All user-facing text is externalised; a release contains no untranslated English or Japanese text; layouts are tested in both languages. | Must | Draft |
| NFR-042 | Japanese input (IME), full-width and half-width characters, and Japanese fonts work correctly in all fields, documents and exports (CSV exports offer UTF-8 and, where needed for Excel, UTF-8 with BOM). | Must | Draft |
| NFR-043 | Core web screens meet WCAG 2.2 level AA. | Should | Draft |
| NFR-044 | All screens follow one design system (layout, terms, buttons, date and amount formats), so moving between areas needs no relearning. | Should | Draft |

## 10. Maintainability and quality
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-013 | Every "Must" requirement is covered by automated tests; tests run on every change. | Must | Draft |
| NFR-045 | Changes are built, tested and deployed through an automated pipeline, with separate development, test and production environments (ADR-0008). | Must | Draft |
| NFR-046 | Module boundaries (ADR-0002) and the no-direct-dependency rule for external products (architecture §2) are enforced by automated checks. | Should | Draft |
| NFR-047 | Every component API is documented (e.g. OpenAPI) and versioned; breaking changes need a new version. | Should | Draft |
| NFR-056 | The backend supports the current and previous release of each mobile app at the same time; administrators can require a minimum app version, and older versions are asked to update. | Must | Draft |
| NFR-048 | Each connector (bank, accounting, AI, email, identity) has contract tests run against a test instance of the external system (e.g. before each Odoo Online upgrade, INT-030). | Must | Draft |
| NFR-018 | No release or restart is needed to add a legal entity, country (with supported rules), stock location, bank account or user, or to change any setting in the registry. | Must | Draft |

## 11. Monitoring and support
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-049 | Health, errors, response times, queue lengths and integration failures are monitored, with alerts to the support team; logs are structured, carry a correlation ID across components, and are kept for 12 months. | Must | Draft |
| NFR-050 | The owner provides support, remotely when away. Support hours and incident targets are agreed before go-live, e.g. critical (system down or invoices cannot be issued): response within 1 business hour *(confirm)*. | Should | Draft |

## 12. Portability and cost
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-051 | The system runs on standard, widely supported technology (e.g. containers and a mainstream relational database) and avoids cloud services that cannot be replaced, so hosting can be moved (e.g. from the home Mac to another Mac, or to a cloud provider) without application changes. | Must | Draft |
| NFR-014 | Running cost is appropriate for a small business; the monthly target is a run-time setting (CFG registry), not fixed in the system. | Should | Draft |

## 13. Data migration and go-live
| ID | Requirement | Priority | Status |
|---|---|---|---|
| NFR-052 | Where import tools are provided (CLI-011, CAT-010, STK-034), they validate every row and report errors before anything is loaded. | Could | Draft |
| NFR-053 | Opening data is entered by hand. Before go-live, record counts and totals (clients, stock quantities and value, open receivables) are checked and agreed against the old records. | Must | Draft |
