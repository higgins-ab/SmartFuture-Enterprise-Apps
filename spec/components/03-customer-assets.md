# Customer assets (products bought, rented or serviced)

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | AST |

## 1. Purpose
Tracks each product unit a client holds, how they got it (bought or rented from SmartFuture,
or a third-party unit SmartFuture services), where it is, rental terms, and its service history.
It is the source of billable events for rentals and service work.

## 2. Users and use cases
| Role | Can do |
|---|---|
| Sales / account staff | Record sales and rentals; end or renew rentals |
| Service staff | Record service visits, parts used, and whether billable |
| Finance staff | View rental schedules and billable service not yet invoiced |

## 3. Functional requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| AST-001 | The system shall record a customer asset linked to a client and a catalogue item, with serial number (where the item is serial-numbered), site address and start date. | Must | Draft |
| AST-013 | When an asset is sold or rented from SmartFuture stock, staff shall pick the unit from available stock (Inventory), and the serial number shall carry over. | Must | Draft |
| AST-002 | Each asset shall have an acquisition type: bought, rented, or client-owned (serviced only). | Must | Draft |
| AST-003 | Recording a sale shall make the sale available to Invoicing as a billable item. | Must | Draft |
| AST-004 | The system shall record rental agreements: asset(s), rate, billing frequency (monthly, quarterly, annual), start date, minimum term, end date or auto-renew. | Must | Draft |
| AST-005 | The system shall generate the rental billing schedule and pass each due period to Invoicing. | Must | Draft |
| AST-006 | The system shall let staff end a rental (return), recording return date, condition and the stock location it returns to, and stop future billing. | Must | Draft |
| AST-007 | The system shall record service records against an asset: date, engineer, work performed, parts used (from a stock location), time spent, billable or not (e.g. warranty / maintenance plan). | Must | Draft |
| AST-008 | Billable service records shall be passed to Invoicing with the applicable service rate. | Must | Draft |
| AST-009 | The system shall track warranty end dates and maintenance plan coverage per asset. | Should | Draft |
| AST-010 | The system shall show upcoming events: rentals ending, warranties expiring, scheduled services due. | Should | Draft |
| AST-011 | The system shall allow an asset to be transferred between clients or sites, keeping history. | Could | Draft |
| AST-014 | Each customer asset, rental agreement and service record shall belong to the legal entity that sold, rents or services it, and billing shall go to that entity's invoicing. | Must | Draft |
| AST-015 | The system shall hold service requests raised by clients in the client portal (POR-007) against an asset, with a status, and let staff link each to the service record that resolves it. Not wanted (OQ-034). | Should | Withdrawn |
| AST-012 | The system shall keep a full status history per asset (active, under service, returned, retired). | Should | Draft |

## 4. UI
- **Asset list:** filter by client, item, acquisition type, status; upcoming events view.
- **Asset detail:** details, rental agreement, service history, related invoices.
- **Record sale / start rental / record service** forms.

## 5. Interfaces
**Provides:** asset lookup by client / serial number; rental schedule API; unbilled items API.
**Publishes:** AssetSold, RentalStarted, RentalPeriodDue, RentalEnded, ServiceRecorded.
**Depends on:** Client service, Catalogue service, Inventory service, Platform.

## 6. Data
Customer asset, Rental agreement, Service record. See [data model](../data-model.md).

## 7. Open questions
None. Planning of service work is in [Scheduling](11-scheduling.md).
