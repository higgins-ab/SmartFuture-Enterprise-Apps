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
| PLT-001 | Staff shall sign in through an external identity provider with multi-factor authentication, reached through an identity connector so it can be replaced. **Sign in with Apple** is the provider at launch. | Must | Draft |
| PLT-026 | Only staff invited by an administrator shall be able to sign in; an Apple Account without an invitation is refused. Access shall be tied to the provider's permanent user identifier, not the email address, which may be a private relay address. | Must | Draft |
| PLT-027 | Because staff may use personal Apple Accounts that SmartFuture does not control, administrators shall be able to remove a person's access and end all their sessions in this system at once. | Must | Draft |
| PLT-002 | Access shall be role-based; initial roles: Sales/Account, Service, Warehouse, Finance, Administrator, Read-only, plus the Configuration administrator roles ([Configuration](08-configuration.md)). Roles themselves are maintained at run time. Roles are granted per legal entity (PLT-016) and may be further limited to specific stock locations. | Must | Draft |
| PLT-003 | Finance functions (issue/credit invoices, approve matches, bank configuration) shall require the Finance or Administrator role. | Must | Draft |
| PLT-004 | Every create, update, delete, issue, approve and reverse action shall be written to an audit log with user, time, before and after values. | Must | Draft |
| PLT-005 | Administrators shall be able to view and filter the audit log. | Should | Draft |
| PLT-006 | The platform shall generate PDFs from templates (invoices, credit notes, statements). | Must | Draft |
| PLT-007 | The platform shall send email from the entity's address, using English or Japanese templates, and record delivery status. | Should | Draft |
| PLT-008 | The platform shall run scheduled jobs (bank fetch, rental billing reminders, overdue reminders) with a visible job history. | Should | Draft |
| PLT-009 | The web app shall be a single application with navigation across all areas and a global search (clients, invoices, serial numbers). The native mobile apps ([spec](09-mobile-apps.md)), iPhone first and iPad and Android later, provide the mobile tasks using the same backend APIs. | Must | Draft |
| PLT-024 | The platform shall send push notifications to the mobile apps through a notification connector (Apple Push Notification service first; Android's push service when the Android app is added), honouring each user's notification preferences. | Should | Draft |
| PLT-025 | The platform shall hold portal user accounts for clients separately from staff accounts; a portal account can never be granted a staff role (POR-002 to POR-004). | Must | Draft |
| PLT-010 | All lists shall support export to CSV. | Should | Draft |
| PLT-011 | The whole UI shall be available in **English and Japanese** at launch, and be able to add languages later. Dates, numbers and currency amounts shall be formatted for the user's locale (Japan: YYYY/MM/DD, ¥ with no decimals; Japanese era (和暦) display optional). | Must | Draft |
| PLT-012 | The platform shall hold **legal entities** (see [ADR-0004](../decisions/ADR-0004-multi-entity.md)): legal name(s), registered address, country, functional currency, tax jurisdiction and registration numbers, time zone, locale, invoice number series, letterhead/logo and sender email. SmartFuture Japan (Asia/Tokyo, JPY) is the only entity at launch; adding another must be configuration plus country-specific rules, not a redesign. | Must | Draft |
| PLT-013 | The platform shall hold the list of enabled currencies (ISO 4217, with minor units) and a dated exchange-rate table between currencies (at least to each entity's functional currency and the group reporting currency), maintained manually or by import. | Must | Draft |
| PLT-014 | All timestamps shall be stored in UTC and displayed in the relevant legal entity's time zone (or the user's own, where set). | Must | Draft |
| PLT-016 | Users shall be granted roles **per legal entity**; a user only sees and changes data of entities where they have a role. | Must | Draft |
| PLT-017 | Users with roles in several entities shall be able to switch the active entity, and see combined lists where their roles allow. The entity selector may be hidden while only one entity exists. | Must | Draft |
| PLT-018 | Every transactional record (asset, rental, stock, invoice, expected payment, bank transaction, match) shall carry the ID of the legal entity it belongs to, set on creation and never changed. | Must | Draft |
| PLT-019 | Configuration administrators shall be able to add any number of legal entities at run time, without code changes, using the new entity wizard (CFG-021), provided the country's tax and invoice rules are already supported. | Must | Draft |
| PLT-020 | Each user shall choose their language (English or Japanese), defaulting from their entity; they can switch at any time. | Must | Draft |
| PLT-021 | Reference data shown to users (statuses, categories, roles, tax category names, email and document templates, error messages) shall be held in English and Japanese. | Must | Draft |
| PLT-022 | Legal entity names and addresses shall be held in English and Japanese for use on documents. | Must | Draft |
| PLT-023 | The permission model shall support field-level rules that depend on the record's owning or originating entity (needed for CLI-021), not only per-screen or per-record rules. | Must | Draft |
| PLT-015 | Text input and search shall handle Japanese (kanji, hiragana, katakana, full-/half-width characters) correctly. | Must | Draft |

## 3. Open questions
OQ-020 (intercompany, deferred).
