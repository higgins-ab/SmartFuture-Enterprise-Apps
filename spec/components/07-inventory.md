# Warehouse stock (inventory)

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | STK |

## 1. Purpose
Tracks SmartFuture's **own** stock: what is held, where, in what quantity and condition, and
every movement in and out. This covers products for sale, the **rental fleet** while it is in
a warehouse, and spare parts used in servicing. Once a unit is at a client, the
[Customer assets](03-customer-assets.md) component tracks it; the two are linked by
serial number.

Purchasing from suppliers (purchase orders, supplier invoices) is not in scope: the system only tracks stock (OQ-016);
stock arriving is recorded as a goods receipt.

## 2. Users and use cases
| Role | Can do |
|---|---|
| Warehouse staff | Receive stock, move it between locations, pick and dispatch, process returns, count stock |
| Service staff | Take parts from stock (including van stock) for service work |
| Sales / account staff | See availability before promising a sale or rental; reserve stock |
| Finance staff | See stock value and average costs; approve write-offs, count adjustments and cost corrections |
| Administrator | Manage locations and reorder settings |

## 3. Functional requirements

### 3.1 Locations
| ID | Requirement | Priority | Status |
|---|---|---|---|
| STK-001 | The system shall support any number of stock locations per entity, each with a type (warehouse, office, service van, repair centre), an address and a country, added and deactivated at run time in the Configuration console (CFG-023). | Must | Draft |
| STK-002 | Locations may optionally be divided into bins/shelves for picking. | Could | Draft |
| STK-003 | Each stock location shall belong to one legal entity, which owns the stock held there. | Must | Draft |

### 3.2 Stock records
| ID | Requirement | Priority | Status |
|---|---|---|---|
| STK-010 | The system shall hold on-hand quantity per catalogue product per location for products that are not serial-numbered (e.g. consumables, parts). | Must | Draft |
| STK-011 | The system shall track each serial-numbered unit individually, with its current location and status: in stock, reserved, at client (sold), at client (rented), in repair, in transit, written off. | Must | Draft |
| STK-012 | The system shall show available quantity = on hand − reserved, per product and location, and in total. | Must | Draft |
| STK-013 | The system shall record unit condition (new, refurbished, used, faulty) for serial-numbered units, notably rental units returned to stock. | Should | Draft |
| STK-014 | The system shall record the unit cost of stock on receipt (in the currency paid and converted to the owning entity's functional currency at the receipt date's exchange rate). | Must | Draft |

### 3.2a Valuation: weighted average cost
Stock is valued at **moving weighted average cost**, calculated **per product per legal
entity** (all of that entity's locations share one average).

| ID | Requirement | Priority | Status |
|---|---|---|---|
| STK-040 | On each goods receipt, the system shall recalculate the product's average cost for the entity: (quantity on hand × current average cost + quantity received × receipt unit cost) ÷ (quantity on hand + quantity received). | Must | Draft |
| STK-041 | Every outbound movement (sale dispatch, parts used, write-off, negative adjustment) shall be valued at the average cost at the time of the movement and record that cost on the movement. | Must | Draft |
| STK-042 | Transfers between locations of the same entity shall not change the average cost. | Must | Draft |
| STK-043 | A rental unit going out to a client shall record its cost at that time; when it returns to stock it shall re-enter at that recorded cost (and the average recalculated as for a receipt). Rental units are not depreciated in this system. | Must | Draft |
| STK-044 | Positive adjustments and stocktake gains shall enter at the current average cost unless Finance enters a different cost. | Must | Draft |
| STK-045 | Average unit cost shall be held to at least 4 decimal places of the functional currency (even for JPY) to avoid rounding drift; movement values shall be rounded to the currency's minor unit (¥1). | Must | Draft |
| STK-046 | If a receipt's cost is corrected after stock has already been issued, the system shall recalculate the average from that point and post the difference as a cost adjustment, with Finance approval and audit. | Should | Draft |
| STK-047 | If quantity on hand reaches zero, the last average cost shall be kept as the starting cost for the next receipt; negative stock shall not be allowed. | Must | Draft |
| STK-049 | Depreciation of rental fleet units is done only in the accounting system. This system shall export, per rental unit, the data the accounting system's fixed-asset register needs: serial number, product, owning entity, cost, date first rented, current status, and date retired or written off. | Should | Draft |
| STK-048 | The system shall report, per product and entity, the average cost history and the cost of goods issued in a period, for export to the accounting system. | Should | Draft |

### 3.3 Movements
Every change to stock is a **movement** with a type, quantity, from/to location, user, time and reason; on-hand figures are derived from movements and never edited directly.

| ID | Requirement | Priority | Status |
|---|---|---|---|
| STK-020 | **Goods receipt:** staff shall record stock arriving at a location (product, quantity, serial numbers where applicable, supplier name, unit cost, delivery reference). | Must | Draft |
| STK-021 | **Transfer:** staff shall move stock between locations, optionally with an "in transit" state until received. | Must | Draft |
| STK-022 | **Sale dispatch:** recording a sale in Customer assets shall take the unit/quantity out of the chosen location, and for serial-numbered units create the customer asset with that serial number. | Must | Draft |
| STK-023 | **Rental out / return:** starting a rental shall move the unit to "at client (rented)"; ending it shall return the unit to a chosen location with its condition. | Must | Draft |
| STK-024 | **Parts used in service:** parts recorded on a service record shall be taken from the location the engineer used (warehouse or van). | Should | Draft |
| STK-025 | **Adjustment / write-off:** staff shall adjust stock with a mandatory reason; adjustments above a configurable value need Finance approval. | Must | Draft |
| STK-026 | **Stocktake:** the system shall support full and partial (cycle) counts, show differences against the system figure, and post approved differences as adjustments. | Should | Draft |
| STK-027 | **Reservation:** staff shall reserve stock for a client for a planned sale or rental, with an expiry date. | Should | Draft |
| STK-028 | A movement history shall be viewable per product, per serial number and per location. | Must | Draft |

### 3.4 Replenishment and reporting
| ID | Requirement | Priority | Status |
|---|---|---|---|
| STK-030 | The system shall let a minimum (reorder) level be set per product per location, and alert warehouse staff when available stock falls below it. | Should | Draft |
| STK-031 | The system shall report stock on hand and stock value (in the entity's functional currency) by entity, location and product, at today's date or a past date. | Should | Draft |
| STK-032 | The system shall report rental fleet utilisation: units rented vs in stock vs in repair, per product. | Could | Draft |
| STK-033 | The system shall support barcode/QR scanning of product codes and serial numbers on a mobile device or tablet. | Could | Draft |
| STK-035 | Transfers between locations of **different** legal entities shall be blocked until intercompany transactions are supported (OQ-020). | Must | Draft |
| STK-034 | The system shall support initial stock import from CSV/XLSX (quantities per location, serial numbers). Not needed at launch: opening stock will be entered by hand. | Could | Draft |

## 4. UI
- **Stock overview:** products with on hand / reserved / available per location; low-stock filter.
- **Unit lookup:** search by serial number → current location/status and full history.
- **Movement forms:** receive, transfer, adjust, reserve; dispatch and return are mostly
  triggered from Customer assets.
- **Stocktake:** create count, enter counted quantities, review and post differences.

## 5. Interfaces
**Provides:** availability API (product, location); unit lookup API; movement API.
**Publishes:** StockReceived, StockMoved, StockAdjusted, StockBelowReorderLevel, UnitStatusChanged.
**Consumes:** AssetSold, RentalStarted, RentalEnded, ServiceRecorded (parts).
**Depends on:** Catalogue (products), Platform (locations, auth, audit).

## 6. Data
Stock location, Stock unit (serialised), Stock balance (derived), Stock movement,
Reservation, Stocktake. See [data model](../data-model.md).

## 7. Open questions
None. Van stock, bins, barcode scanning and thresholds are run-time settings (CFG registry).
