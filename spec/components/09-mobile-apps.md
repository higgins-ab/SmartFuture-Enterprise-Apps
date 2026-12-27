# Mobile apps (native: iPhone first, then iPad and Android)

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | MOB |

## 1. Purpose
**Native mobile apps** for staff who work away from a desk: service engineers at client
sites, warehouse staff, and sales staff visiting clients. They also let managers deal with
approvals wherever they are. They are additional front ends to the same backend as the web
app ([ADR-0007](../decisions/ADR-0007-web-and-native-mobile.md)) and hold no business rules
of their own.

| Release | Platform |
|---|---|
| Phase 2 (after the web app) | **iPhone** (native, Swift/SwiftUI) |
| Later | **iPad** (same Apple app, iPad layouts) |
| Later | **Android** phones and tablets (native, Kotlin/Jetpack Compose) |

The requirements below are written for every mobile app, whatever the platform, unless
marked otherwise. "Mobile app" means each of these apps. The web app remains the complete
front end; the mobile apps cover the tasks in section 3 (further tasks: OQ-029). The
Configuration console is web only.

## 2. Users
| Role | Main uses on mobile |
|---|---|
| Service staff | Look up assets, record service visits and parts used, take photos, get client sign-off |
| Warehouse staff | Receive, move, pick and count stock using the camera to scan barcodes |
| Sales / account staff | Look up clients and contacts, check stock availability, record sales and rentals |
| Managers / Finance | Approve discounts, invoices, client change proposals and AI match suggestions |

## 3. Functional requirements

### 3.1 General
| ID | Requirement | Priority | Status |
|---|---|---|---|
| MOB-001 | The first mobile app shall be a native iPhone app, supporting the current and previous major iOS versions. | Must | Draft |
| MOB-010 | The iPhone app shall be built so iPad support can be added later as the same app with layouts for the larger screen, without a rewrite. | Must | Draft |
| MOB-011 | A native Android app (phones and tablets) shall later provide the same tasks as the iPhone app, supporting Android versions covering at least 90% of active devices at the time of release. | Should | Draft |
| MOB-012 | Requirements, API contracts, acceptance tests and English/Japanese texts shall be shared between the mobile apps, so each platform implements the same behaviour. | Must | Draft |
| MOB-002 | The app shall use only the same backend APIs as the web app; all validation, pricing, tax, permission and workflow rules are applied by the backend. | Must | Draft |
| MOB-003 | Sign-in shall use the staff identity provider (Sign in with Apple at launch) with multi-factor authentication (PLT-001); after sign-in, the app may be unlocked with the device's biometrics (Face ID / Touch ID on Apple; fingerprint or face unlock on Android) or passcode for a configurable period. | Must | Draft |
| MOB-004 | The app shall respect the same per-entity roles and permissions as the web app (PLT-016) and offer the same entity switch (PLT-017). | Must | Draft |
| MOB-005 | The app shall be available in English and Japanese, following the user's language setting (PLT-020). | Must | Draft |
| MOB-006 | Features switched off in the Configuration console shall be hidden in the app as in the web app (CFG-031). | Must | Draft |
| MOB-007 | The app shall support push notifications for approvals waiting, change proposals, low-stock alerts, failed bank or accounting connections (for administrators), and assigned service work. Users choose which notifications they receive. | Should | Draft |
| MOB-008 | Links in notifications and emails shall open the relevant record in the app if installed, otherwise in the web app. | Should | Draft |
| MOB-009 | Global search (clients, assets by serial number, invoices, products) shall be available, as in the web app (PLT-009). | Must | Draft |

### 3.2 Field service
| ID | Requirement | Priority | Status |
|---|---|---|---|
| MOB-020 | Look up a customer asset by scanning its barcode/QR code or entering its serial number, and see its client, site, rental status, warranty and service history. | Must | Draft |
| MOB-021 | Record a service visit (AST-007): work done, time spent, parts used from the engineer's van or a warehouse, billable or not. | Must | Draft |
| MOB-022 | Attach photos taken with the camera to a service record. | Should | Draft |
| MOB-023 | Capture the client's on-screen signature and name to confirm the service visit. | Could | Draft |
| MOB-024 | Open the site address in the device's maps app and call or email a client contact from the app. | Should | Draft |

### 3.3 Warehouse
| ID | Requirement | Priority | Status |
|---|---|---|---|
| MOB-030 | Scan product barcodes and serial numbers with the device camera (STK-033). | Must | Draft |
| MOB-031 | Record goods receipts, transfers, rental returns (with condition) and adjustments (STK-020–025). | Must | Draft |
| MOB-032 | Carry out stocktake counts by scanning (STK-026). | Should | Draft |
| MOB-033 | Check stock availability by product and location. | Must | Draft |

### 3.4 Sales and approvals
| ID | Requirement | Priority | Status |
|---|---|---|---|
| MOB-040 | View and edit clients and contacts within the user's permissions, including proposing changes to controlled attributes (CLI-021–022). | Must | Draft |
| MOB-041 | Record a sale or start a rental (AST-003–004), with prices from the price lists and discounts within the user's limits (CAT-017–019). | Should | Draft |
| MOB-042 | Approve or reject discounts above limit, invoices awaiting approval, client change proposals and AI match suggestions, with the same information shown as on the web. | Must | Draft |
| MOB-043 | View a client's open invoices and payment status. | Should | Draft |

### 3.5 Offline working
| ID | Requirement | Priority | Status |
|---|---|---|---|
| MOB-050 | Service and warehouse tasks (MOB-020–022, MOB-030–032) shall work without a network connection, using recently synchronised data, and send the recorded work when the connection returns. | Should | Draft |
| MOB-051 | When offline work conflicts with changes made meanwhile (e.g. stock already moved), the backend shall reject or flag it and the user shall be shown what to resolve; nothing is silently overwritten. | Must | Draft |
| MOB-052 | The app shall show clearly when it is offline and how many changes are waiting to be sent. | Must | Draft |

### 3.6 Device security
| ID | Requirement | Priority | Status |
|---|---|---|---|
| MOB-060 | Data stored on the device shall be encrypted and limited to what the user's tasks need; bank account details and bank transactions shall not be stored on the device. | Must | Draft |
| MOB-061 | Administrators shall be able to sign a user out of all devices and remove the app's stored data remotely (e.g. lost phone, staff leaving). | Must | Draft |
| MOB-062 | The app shall support management through a mobile device management (MDM) service if SmartFuture uses one (OQ-030). | Should | Draft |
| MOB-063 | Screenshots and copying of sensitive screens may be restricted by a run-time setting. | Could | Draft |

## 4. Distribution and accounts
| ID | Requirement | Priority | Status |
|---|---|---|---|
| MOB-070 | The Apple Developer account is held by the SmartFuture project owner; it should be enrolled as an organisation in SmartFuture's legal name, with at least one other administrator, and app signing credentials held in the secrets manager. | Must | Draft |
| MOB-071 | The app shall be distributed privately to SmartFuture staff (method in OQ-030), with a test channel (e.g. TestFlight) for pilot users before each release. | Must | Draft |

## 5. Interfaces
**Uses:** the backend component APIs (versioned, NFR-047) and the notification service.
Push notifications are sent through each platform's push service (Apple Push Notification
service; Firebase Cloud Messaging for Android later) behind a notification connector
(architecture §2).

## 6. Open questions
OQ-029 (further tasks; offline need), OQ-030 (distribution and device management).
