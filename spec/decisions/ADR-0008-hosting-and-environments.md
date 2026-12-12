# ADR-0008: Develop and test on the Macs; run production in a Japan cloud region

- **Status:** Proposed
- **Date:** 2026-12-12

## Context
SmartFuture has Apple hardware available: a **Mac mini (M4)** and a **Mac Studio (M1)**. There
is also a PC, which is not to be used because it is too noisy. The web app is built first
and the iPhone app later.

The production system will hold client personal data (APPI) and bank transactions, connect to
Mizuho's API and Odoo Online, and must meet the non-functional requirements: 99.5%
availability in business hours (NFR-004), at most 1 hour of data loss (NFR-005), encrypted
backups in a second location in Japan (NFR-028), data in Japan (NFR-015), and security testing
(NFR-031, NFR-032). Later, the iPhone app must reach the backend from anywhere.

## Options
| Option | Pros | Cons |
|---|---|---|
| **A. Production on the Mac mini at home** | No hosting bill; the M4 is more than powerful enough for 50 users | A home broadband or power cut stops the business. There's no second location for backups or recovery, so NFR-004, NFR-005 and NFR-028 are hard to meet. Exposing a home network to the internet is a security risk. A bank may not accept a home connection during API onboarding (often fixed IP addresses and a security review). You become the on-call operator |
| **B. Production in a cloud region in Japan** | Managed database with automatic backups and point-in-time recovery; second-location backups; fixed IP addresses for the bank; standard security; reachable by the iPhone app | Monthly running cost (OQ-010); needs cloud set-up skills |
| **C. Hybrid (proposed)** | The Macs are used for what they're good at: development, testing, and the iPhone app (Apple's tools require a Mac). Production gets the reliability and security it needs | Running cost of B |

## Decision (proposed): option C
| Environment | Runs on | Purpose | Data |
|---|---|---|---|
| **Development** | **Mac mini M4** | Writing and running the code; later, building the iPhone app with Xcode | Test data only |
| **Test / staging** | **Mac Studio M1** (always on), reached privately over a VPN-style network such as Tailscale, not opened to the internet | Trying new versions with realistic, anonymised data; user acceptance testing; test connections to the Mizuho sandbox and an Odoo test database | Masked or test data only (NFR-036) |
| **Production** | **Cloud provider, Japan region** (Tokyo or Osaka; provider in OQ-010) | Live system for staff | Real data |
| Backups | Cloud: a second Japan region or zone (NFR-028) | | |

- The application is packaged as **containers** (NFR-051), built for both Apple Silicon (Macs) and
  the cloud servers, so the same version runs in every environment.
- Before go-live, the production environment and its backup and restore must be tested.
- **Early pilot exception:** a short pilot on the Mac Studio with a few internal users and
  **no real bank connection or real client data** is acceptable, to try the web app before
  cloud costs start.

## Consequences
- Monthly cloud cost from go-live (to estimate per provider in OQ-010).
- The Macs need to stay on and updated; the Mac Studio is a test server, not a backup of
  production.
- Tech stack choice (OQ-011) should favour tools that run well on Apple Silicon and in containers.
