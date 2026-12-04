# Integration: Mizuho Bank

| | |
|---|---|
| **Status** | Draft — depends on OQ-009 |
| **Prefix** | INT |

## 1. Goal
Get SmartFuture's bank account transactions into the Reconciliation service with as little
manual effort as possible, and as soon as possible after the money arrives.

## 2. Options (to be confirmed with Mizuho)
API availability and file formats depend on which Mizuho entity holds the account (e.g.
Mizuho Bank in Japan or another regional entity), the banking service SmartFuture is
contracted for, and any onboarding/contract Mizuho requires for API access. None of the
options below are confirmed yet.

| Option | How it works | Pros | Cons |
|---|---|---|---|
| A. Direct bank API | Scheduled job calls Mizuho's corporate API for account transactions | Automatic, near real-time | Needs Mizuho contract/approval, security review, possibly certificates |
| B. Statement file import | Staff download statements from Mizuho online banking and upload them | Works from day one, no contract change | Manual step; delay between payment and reconciliation |
| C. Third-party aggregator | A licensed aggregator connects to Mizuho and provides an API | One API, may be quicker than A | Extra vendor, cost, data passes through a third party |

**Proposal:** build **B first** (always needed as a fallback, REC-002), and add **A** (or C)
once access is confirmed. Both feed the same import pipeline, so matching is unaffected.

## 3. Requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| INT-001 | The import pipeline shall normalise transactions from any source into one internal format (account, booking date, value date, amount, currency, counterparty name, reference text, bank transaction ID). | Must | Draft |
| INT-002 | The system shall parse the statement file formats Mizuho provides for SmartFuture's accounts (candidates: CSV, Zengin-format transaction detail, ISO 20022 camt.053, MT940 — to be confirmed). | Must | Draft |
| INT-003 | If an API is available, the system shall fetch new transactions on a schedule (frequency TBD) and on demand. | Should | Draft |
| INT-004 | Bank API credentials/certificates shall be stored in a secrets manager, never in code or configuration files. | Must | Draft |
| INT-005 | The integration shall be read-only: the system shall not initiate payments or transfers. | Must | Draft |
| INT-006 | Failed fetches shall be retried and, if still failing, alert finance staff and the administrator. | Should | Draft |
| INT-007 | Payer names in Japanese full-width / half-width kana shall be normalised before matching, if the account is a Japanese account. | Should | Draft |

## 4. Actions to resolve
1. Confirm which Mizuho entity and account type(s) SmartFuture uses.
2. Ask Mizuho relationship manager about API access for account information, its
   requirements and cost.
3. Obtain sample statement exports (anonymised) in every available format.
