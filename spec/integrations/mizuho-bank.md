# Integration: Mizuho Bank

| | |
|---|---|
| **Status** | Draft. Decision: **API route** (Option A); details depend on OQ-009 |
| **Prefix** | INT |

## 1. Goal
Get SmartFuture's bank account transactions into the Reconciliation service with as little
manual effort as possible, and as soon as possible after the money arrives.

## 2. Options (to be confirmed with Mizuho)
SmartFuture Japan's account(s) are with Mizuho Bank in Japan, in JPY. Future entities may bank elsewhere (INT-008), and each bank connection belongs to one entity. API availability and
file formats depend on the corporate banking service SmartFuture is contracted for and any
onboarding/contract Mizuho requires for API access. None of the options below are
confirmed yet.

| Option | How it works | Pros | Cons |
|---|---|---|---|
| A. Direct bank API | Scheduled job calls Mizuho's corporate API for account transactions | Automatic, near real-time | Needs Mizuho contract/approval, security review, possibly certificates |
| B. Statement file import | Staff download statements from Mizuho online banking and upload them | Works from day one, no contract change | Manual step; delay between payment and reconciliation |
| C. Third-party aggregator | A licensed aggregator connects to Mizuho and provides an API | One API, may be quicker than A | Extra vendor, cost, data passes through a third party |

**Decision:** use **Option A, Mizuho's API** (2026-12-07). File import (B) is kept as a
fallback for API outages and loading historical statements (REC-002). Both feed the same
import pipeline, so matching is unaffected. If Mizuho cannot provide API access on acceptable
terms, C is the next option.

## 3. Requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| INT-001 | The import pipeline shall normalise transactions from any source into one internal format (account, booking date, value date, amount, currency, counterparty name, reference text, bank transaction ID). | Must | Draft |
| INT-002 | The system shall parse the statement file formats Mizuho provides for SmartFuture's accounts (most likely the Zengin-format deposit/withdrawal detail (入出金明細) file and/or CSV; ISO 20022 camt.053 or MT940 if offered; to be confirmed). | Must | Draft |
| INT-003 | The system shall fetch new transactions from the Mizuho API on a schedule (frequency to set once Mizuho's limits are known; target at least hourly in business hours) and on demand. | Must | Draft |
| INT-004 | Bank API credentials/certificates shall be stored in a secrets manager, never in code or configuration files. | Must | Draft |
| INT-005 | The integration shall be read-only: the system shall not initiate payments or transfers. | Must | Draft |
| INT-006 | Failed fetches shall be retried and, if still failing, alert finance staff and the administrator. | Should | Draft |
| INT-007 | Payer names, which Japanese bank transfers carry in half-width katakana, shall be stored as received and also normalised (see REC-024) for matching. | Must | Draft |
| INT-008 | The pipeline shall be bank-agnostic so other banks or accounts in other currencies/countries can be added with a new parser or connector. | Should | Draft |

## 4. Actions to resolve
1. Confirm which Mizuho account(s) and corporate banking service (e.g. Mizuho Business WEB or similar) SmartFuture uses.
2. Ask the Mizuho relationship manager for API access to account information and
   transaction details: contract, cost, onboarding steps, authentication method, sandbox
   access, rate limits and how far back history is available.
3. Confirm with Mizuho whether connecting through a software vendor or an in-house system
   needs any registration on SmartFuture's or the vendor's side (e.g. under the Banking Act
   rules for electronic payment intermediaries).
4. Obtain a sample statement export (anonymised) for the file fallback.
