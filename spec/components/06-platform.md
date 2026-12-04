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
| PLT-002 | Access shall be role-based; initial roles: Sales/Account, Service, Finance, Administrator, Read-only. | Must | Draft |
| PLT-003 | Finance functions (issue/credit invoices, approve matches, bank configuration) shall require the Finance or Administrator role. | Must | Draft |
| PLT-004 | Every create, update, delete, issue, approve and reverse action shall be written to an audit log with user, time, before and after values. | Must | Draft |
| PLT-005 | Administrators shall be able to view and filter the audit log. | Should | Draft |
| PLT-006 | The platform shall generate PDFs from templates (invoices, credit notes, statements). | Must | Draft |
| PLT-007 | The platform shall send email from a SmartFuture address and record delivery status. | Should | Draft |
| PLT-008 | The platform shall run scheduled jobs (bank fetch, rental billing reminders, overdue reminders) with a visible job history. | Should | Draft |
| PLT-009 | The web UI shall be a single application with navigation across all areas and a global search (clients, invoices, serial numbers). | Should | Draft |
| PLT-010 | All lists shall support export to CSV. | Should | Draft |
| PLT-011 | The UI language(s) and date/number/currency formats shall follow OQ-005. | Must | Draft |

## 3. Open questions
OQ-004 (privacy regime), OQ-005 (locale), OQ-010 (hosting), OQ-013 (identity provider).
