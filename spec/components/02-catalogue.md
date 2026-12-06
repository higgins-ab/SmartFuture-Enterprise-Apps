# Product and service catalogue

| | |
|---|---|
| **Status** | Draft |
| **Prefix** | CAT |

## 1. Purpose
Defines what SmartFuture sells, rents and services, and at what price. Does not track
individual units at clients ([Customer assets](03-customer-assets.md)) or stock
quantities ([Inventory](07-inventory.md)).

## 2. Users and use cases
| Role | Can do |
|---|---|
| Sales staff | Browse and search the catalogue; view prices |
| Catalogue administrator | Create and edit items and prices |

## 3. Functional requirements
| ID | Requirement | Priority | Status |
|---|---|---|---|
| CAT-001 | The system shall store catalogue items with a unique code, name, description, category and type: product, service, or rental plan. | Must | Draft |
| CAT-014 | Item names, descriptions and category names shall be held in both English and Japanese; documents and screens use the language in use. | Must | Draft |
| CAT-002 | The system shall flag whether a product can be sold, rented, serviced, or any combination. | Must | Draft |
| CAT-003 | The system shall store prices per item, price type (sale price, rental rate per period, service rate per hour / per visit / fixed) and currency. JPY prices are required; prices in other currencies are optional. | Must | Draft |
| CAT-004 | Prices shall have valid-from / valid-to dates so that price changes apply only from their effective date and past invoices are unaffected. | Must | Draft |
| CAT-005 | The system shall assign each item a tax category per tax jurisdiction (Japan: standard 10%, reduced 8%, exempt / non-taxable) used to calculate tax on invoices. | Must | Draft |
| CAT-006 | The system shall indicate whether a product is serial-numbered (tracked as individual assets). | Must | Draft |
| CAT-007 | The system shall let items be deactivated so they can no longer be sold, while remaining visible on historical records. | Must | Draft |
| CAT-008 | The system shall support service bundles / maintenance plans with a recurring charge. | Should | Draft |
| CAT-009 | The system shall support client-specific prices or discounts. | Could | Draft |
| CAT-010 | The system shall support import of the existing product/service list from CSV/XLSX. | Must | Draft |
| CAT-011 | The system shall flag whether a product is stock-tracked and its unit of measure (each, box, metre…). | Must | Draft |
| CAT-013 | Catalogue items shall be shared across the group; each legal entity shall choose which items it offers and hold its own prices and tax categories for them. | Must | Draft |
| CAT-012 | Prices shall be stated as tax-exclusive, with a per-item option to enter tax-inclusive prices (税込) that the system converts consistently. | Should | Draft |

## 4. UI
- **Catalogue list:** search, filter by type/category/active.
- **Item detail:** description, flags, price history, assets in the field using this item.

## 5. Interfaces
**Provides:** item lookup/search API; price lookup for (item, price type, date, client).
**Publishes:** CatalogueItemCreated, CatalogueItemPriceChanged, CatalogueItemDeactivated.
**Depends on:** Platform.

## 6. Data
Catalogue item, Price, Tax category. See [data model](../data-model.md).

## 7. Open questions
OQ-021 (confirm catalogue shared across entities).
