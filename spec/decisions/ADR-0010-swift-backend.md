# ADR-0010: Build the backend in Swift

- **Status:** Accepted (Swift for the backend and Apple apps); the rest Proposed
- **Date:** 2026-12-27

## Context
The system runs on SmartFuture's own Macs (ADR-0008) and is built with Claude Code, using
Xcode where possible. The web app comes first and the iPhone app second (ADR-0007). Swift,
TypeScript and Python were compared for the backend (OQ-011).

## Decision
- The **backend** is written in **Swift**, developed in Xcode.
- The **iPhone app**, and later the iPad app, are written in Swift / SwiftUI, as in ADR-0007.

### Proposed, to confirm (OQ-011)
- **Web screens:** the staff web app and client portal run in a browser, so they are written
  in web technologies, not SwiftUI. TypeScript is proposed.
- **Web framework:** Vapor or Hummingbird, the two frameworks Swift.org names. Choose with a
  small prototype that covers sign-in, a database transaction and an invoice PDF in
  English and Japanese.
- **Database:** PostgreSQL.
- **Shared code:** API request and response types are held in one Swift package used by the
  backend and the Apple apps. Business rules stay in the backend only (ADR-0007). Web and
  Android clients use the published API description (NFR-047).
- **Packaging:** the backend is built for Linux and runs in containers (NFR-051), so it can
  move to another host. Backend code therefore must not use Apple-only frameworks.

## Alternatives considered
- **TypeScript for backend and web:** one language for all of phase 1 and more ready-made
  libraries, but no code shared with the Apple apps. Not chosen.
- **Python (Django):** ready-made admin screens, but a further language beside Swift and the
  web code. Not chosen.

## Consequences
- Xcode is used from phase 1, and the Apple apps share API types with the backend.
- Two languages are needed in phase 1: Swift for the backend and web code for the screens.
- Swift has fewer ready-made server libraries. PDF generation with Japanese text, single
  sign-on and the Mizuho and Odoo connections should be proved early.
