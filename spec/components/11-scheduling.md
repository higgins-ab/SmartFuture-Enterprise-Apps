# Work scheduling and calendar

| | |
|---|---|
| **Status** | Draft. In scope (OQ-006) |
| **Prefix** | SCH |

## 1. Purpose
One calendar showing **scheduled work** for clients (such as installations, repairs and
regular maintenance), **national holidays** and **staff holidays**, so work is planned for
days when people are available. It plans work; the work done is recorded as a service record
in [Customer assets](03-customer-assets.md). It is not a payroll or leave-balance system.

## 2. Users and use cases
| Role | Can do |
|---|---|
| All staff | See the calendar; enter, change and cancel their own holidays |
| Service staff | See their own jobs; mark jobs done |
| Sales / account staff | Schedule work for clients |
| Administrator | Maintain national holidays; correct staff holidays |

## 3. Functional requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| SCH-001 | The system shall let staff schedule a job with a client, type of work, date, optional start and end time, site address, assigned person or people, optional customer asset, notes and status (planned, done, cancelled). | Must | Draft |
| SCH-002 | The system shall show scheduled jobs, national holidays and staff holidays together in a calendar with month, week and list views, filterable by person and type. | Must | Draft |
| SCH-003 | The system shall hold national holidays per country, loaded from an official published list or entered by hand, with names in English and Japanese. Japan is loaded at launch. | Must | Draft |
| SCH-004 | The system shall hold staff holidays per person as whole or half days. Other staff shall see only that the person is away, not the reason. | Must | Draft |
| SCH-011 | Staff shall be able to enter, change and cancel their own holidays. Only administrators can change another person's. | Must | Draft |
| SCH-012 | When the *staff holiday approval* setting is on (CFG registry), a holiday entered by staff shall be shown as requested until an administrator approves it. When off (the default, assumed), it takes effect at once. | Could | Draft |
| SCH-005 | The system shall warn when a job is scheduled on a national holiday of the entity's country, on an assigned person's holiday, or overlapping another of their timed jobs. Staff may continue after the warning. | Must | Draft |
| SCH-006 | When a staff holiday is added on a day when that person already has jobs, the system shall list those jobs so they can be moved or reassigned. | Should | Draft |
| SCH-007 | Marking a job for a customer asset as done shall let staff create its service record (AST-007) with the client, asset, date and person filled in. | Should | Draft |
| SCH-008 | The system shall support repeating jobs (e.g. maintenance every 6 months), created from a maintenance plan (AST-009) or by hand. | Could | Draft |
| SCH-009 | The system shall notify a person when a job is assigned to them, moved or cancelled. | Should | Draft |
| SCH-010 | Each job shall belong to one legal entity. National holidays are held per country, and staff holidays per person across the group. | Must | Draft |

Automatic assignment and route planning are not included.

## 4. UI
- **Calendar:** month, week and list views; national holidays and staff away shown on each day.
- **Job form** with availability warnings.
- **Holidays:** national holidays per country; staff holidays per person.

## 5. Interfaces
**Provides:** calendar API; working-day lookup (country, date).
**Publishes:** JobScheduled, JobChanged, JobCompleted, JobCancelled.
**Depends on:** Client, Asset, Platform (users, notifications), Configuration.

## 6. Data
Scheduled job, National holiday, Staff holiday. See [data model](../data-model.md).

## 7. Open questions
None.
