# ADR-0007: Two front ends (web and native iPhone) on one API-first backend

- **Status:** Proposed
- **Date:** 2026-12-07

## Context
Staff need a full web application at the desk and a native iPhone app for field service,
warehouse work, client visits and approvals on the move.

## Decision (proposed)
- **Backend first:** every function is exposed as a versioned backend API. All business
  rules (pricing, tax, permissions, approvals, validation) live in the backend.
- **Web app:** the complete front end, including the Configuration console.
- **iPhone app:** a native app built with Apple's own tools (Swift/SwiftUI), covering the
  mobile tasks in [the iPhone app spec](../components/09-iphone-app.md). It uses the same APIs
  as the web app; it adds device features (camera scanning, photos, signature, push
  notifications, Face ID, offline working).
- **Shared design system** (NFR-044): same terms, statuses and layouts where possible, adapted
  to iOS conventions.
- **Android and iPad:** not in scope now; the API-first design allows them later (OQ-029).

## Alternatives considered
- **Mobile-friendly web app only:** cheapest, but weaker camera scanning, offline working
  and push notifications, and not what was asked for.
- **Cross-platform framework (one codebase for iPhone and Android):** cheaper if Android is
  needed later, but the request is for a native iPhone app. Revisit if Android becomes a
  requirement.

## Consequences
- Two front-end codebases to build and test; API changes must stay backward compatible
  for older app versions still installed (NFR-047, NFR-056).
- An Apple Developer account and a distribution method are needed (OQ-030).
