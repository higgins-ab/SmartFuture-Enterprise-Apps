# Platform (cross-cutting)

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | PLT |

## 1. Purpose
Shared capabilities used by all components: sign-in, roles and permissions, audit log,
document (PDF) generation, email, scheduled jobs, and the common web UI shell.

## 2. Functional requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| PLT-001 | Users shall sign in with SmartFuture's existing identity provider (single sign-on) where available, with multi-factor authentication. | Must | Draft |
| PLT-002 | Access shall be role-based; initial roles: Sales/Account, Service, Warehouse, Finance, Administrator, Read-only. Roles may be limited to specific operating or stock locations. | Must | Draft |
| PLT-003 | Finance functions (issue/credit invoices, approve matches, bank configuration) shall require the Finance or Administrator role. | Must | Draft |
| PLT-004 | Every create, update, delete, issue, approve and reverse action shall be written to an audit log with user, time, before and after values. | Must | Draft |
| PLT-005 | Administrators shall be able to view and filter the audit log. | Should | Draft |
| PLT-006 | The platform shall generate PDFs from templates (invoices, credit notes, statements). | Must | Draft |
| PLT-007 | The platform shall send email from a SmartFuture address and record delivery status. | Should | Draft |
| PLT-008 | The platform shall run scheduled jobs (bank fetch, rental billing reminders, overdue reminders) with a visible job history. | Should | Draft |
| PLT-009 | The web UI shall be a single application with navigation across all areas and a global search (clients, invoices, serial numbers). | Should | Draft |
| PLT-010 | All lists shall support export to CSV. | Should | Draft |
| PLT-011 | The UI shall support more than one language; which languages ship first is OQ-005. Dates, numbers and currency amounts shall be formatted for the user's locale (Japan: YYYY/MM/DD, ¥ with no decimals; Japanese era (和暦) display optional). | Must | Draft |
| PLT-012 | The platform shall hold **operating locations** (country, time zone, tax jurisdiction, default currency, locale). Japan (Asia/Tokyo, JPY) is the only one at launch; adding another must be configuration plus country-specific rules, not a redesign. | Must | Draft |
| PLT-013 | The platform shall hold the list of enabled currencies (ISO 4217, with minor units) and a dated exchange-rate table to the base currency JPY, maintained manually or by import. | Must | Draft |
| PLT-014 | All timestamps shall be stored in UTC and displayed in the operating location's time zone. | Must | Draft |
| PLT-015 | Text input and search shall handle Japanese (kanji, hiragana, katakana, full-/half-width characters) correctly. | Must | Draft |

## 3. Open questions
OQ-005 (UI languages), OQ-010 (hosting), OQ-013 (identity provider), OQ-019 (multiple legal entities).
