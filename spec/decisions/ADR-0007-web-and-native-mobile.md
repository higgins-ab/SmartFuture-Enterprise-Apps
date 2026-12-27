# ADR-0007: Web app plus native mobile apps (iPhone first) on one API-first backend

- **Status:** Proposed
- **Date:** 2026-12-07

## Context
Staff need a full web application at the desk and mobile apps for field service, warehouse
work, client visits and approvals on the move. The iPhone is needed first; **iPad and Android
will follow later**, and SmartFuture prefers **native** apps over a cross-platform framework.

## Decision (proposed)
- **Backend first:** every function is exposed as a versioned backend API. All business
  rules (pricing, tax, permissions, approvals, validation) live in the backend, so every
  front end behaves the same.
- **Web app:** the complete front end, including the Configuration console.
- **Client portal:** a separate web front end for clients on the same APIs, limited to their
  own data ([spec](../components/10-client-portal.md)).
- **Native mobile apps**, each built with the platform's own tools:

  | App | When | Technology |
  |---|---|---|
  | Web app | **Phase 1** (first) | Web technologies ([ADR-0010](ADR-0010-swift-backend.md); to confirm in OQ-011) |
  | iPhone | **Phase 2** | Swift / SwiftUI |
  | iPad | Later | The same Apple app extended with iPad layouts (one app for iPhone and iPad) |
  | Android phone and tablet | Later | Kotlin / Jetpack Compose |

- **One mobile specification:** the [mobile apps spec](../components/09-mobile-apps.md)
  describes tasks independently of platform, so the Android and iPad apps implement the same
  requirements.
- **Shared design system** (NFR-044): same terms, statuses and flows across web, iOS and
  Android, following each platform's conventions.
- **Keep mobile code thin:** apps contain screens, device features and offline storage only.
  API contracts, test cases and translations (English/Japanese) are shared so the later apps
  are cheaper to build.

## Alternatives considered
- **Cross-platform framework (one codebase for iPhone and Android):** lower cost for two
  platforms, but SmartFuture prefers native apps for quality, device features (camera
  scanning, offline, Face ID / fingerprint) and long-term support. Rejected.
- **Mobile-friendly web app only:** cheapest, but weaker scanning, offline working and push
  notifications. Rejected.

## Consequences
- Two mobile codebases once Android is added, plus the web app; the thin-app rule and
  shared API contracts and tests keep this manageable.
- API changes must stay backward compatible for older app versions still installed (NFR-047, NFR-056).
- Apple Developer and Google Play developer accounts, and a distribution method for each, are
  needed (OQ-030).
