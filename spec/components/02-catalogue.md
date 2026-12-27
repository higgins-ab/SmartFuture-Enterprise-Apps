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
| CAT-003 | The system shall store prices per item, price type (sale price, rental rate per period, service rate per hour / per visit / fixed), price list (see 3.1) and currency. | Must | Draft |
| CAT-004 | Prices shall have valid-from / valid-to dates so that price changes apply only from their effective date and past invoices are unaffected. | Must | Draft |
| CAT-005 | The system shall assign each item a tax category per tax jurisdiction (Japan: standard 10%, reduced 8%, exempt / non-taxable) used to calculate tax on invoices. | Must | Draft |
| CAT-006 | The system shall indicate whether a product is serial-numbered (tracked as individual assets). | Must | Draft |
| CAT-007 | The system shall let items be deactivated so they can no longer be sold, while remaining visible on historical records. | Must | Draft |
| CAT-008 | The system shall support service bundles / maintenance plans with a recurring charge. | Should | Draft |
| CAT-009 | The system shall support client-specific prices, when the *client-specific prices* feature is switched on for the entity (CFG-030). | Could | Draft |
| CAT-010 | The system shall support import of the existing product/service list from CSV/XLSX. Not needed at launch: existing data will be entered by hand. | Could | Draft |
| CAT-011 | The system shall flag whether a product is stock-tracked and its unit of measure (each, box, metre…). | Must | Draft |
| CAT-013 | Catalogue items shall be shared across the group; each legal entity shall choose which items it offers. Prices follow the price lists in 3.1; tax categories are set per tax jurisdiction (CAT-005). | Must | Draft |
| CAT-012 | Prices shall be stated as tax-exclusive, with a per-item option to enter tax-inclusive prices (税込) that the system converts consistently. | Should | Draft |

### 3.1 Price lists and discounts
Prices are set in two layers, optionally overridden by client-specific prices (CAT-009), and
discounts are applied by the selling company:

1. **Core price list (group):** one shared list for the whole group, in the group pricing
   currency (JPY).
2. **Country price lists:** a country may have its own price for an item, in that country's
   currency. It overrides the core price for sales in that country.
3. **Discounts:** the selling company may give a discount when selling, within limits.

| ID | Requirement | Priority | Status |
|---|---|---|---|
| CAT-015 | The system shall hold one **core price list** for the group, maintained by catalogue administrators, in the group pricing currency (JPY). | Must | Draft |
| CAT-016 | The system shall hold **country price lists**: for a given country, an item may have its own price, in that country's currency, overriding the core price. Only users authorised for that country may maintain it. | Must | Draft |
| CAT-017 | When pricing a sale, rental or service line, the system shall use the price valid on the supply date from: (1) the client-specific price for that client and selling entity in the invoice currency, when that feature is on (CAT-009), else (2) the country price list of the selling entity's country, else (3) the core price list if its currency matches the invoice currency, else (4) require the user to enter a price, with the line flagged for review. | Must | Draft |
| CAT-018 | Selling entities shall be able to give **discounts** on a line (percentage or amount) or on a whole invoice (percentage or amount, allowed), with a mandatory reason. A whole-invoice discount shall be split across the invoice's tax rates in proportion to their amounts, so tax per rate stays correct. | Must | Draft |
| CAT-019 | When the *discount limits per role* setting is on for an entity (configurable at run time, see [Configuration](08-configuration.md)), each role has a maximum discount (e.g. Sales up to 10%, Sales manager up to 20%) and discounts above a user's limit require approval by a user with a higher limit before the invoice can be issued. If limits are on but the *discount approval above limit* setting is off, a discount above the user's limit is blocked. When limits are off, any user allowed to give discounts may give any discount, with a reason. | Must | Draft |
| CAT-020 | The list price, discount and net price shall each be recorded on the invoice line, so discount reports can be produced per entity, user, client and item. | Must | Draft |
| CAT-021 | Changes to core and country price lists shall take effect from a future or current date only, and be audited. | Must | Draft |

## 4. UI
- **Catalogue list:** search, filter by type/category/active.
- **Item detail:** description, flags, core and country prices with history, assets in the field using this item.
- **Price lists:** core list and one per country; bulk update with effective date; import/export.
- **Discount limits:** per entity and role.

## 5. Interfaces
**Provides:** item lookup/search API; price lookup for (item, client, price type, date, selling entity, invoice currency) returning the list price and its source (client-specific, country or core).
**Publishes:** CatalogueItemCreated, CatalogueItemPriceChanged, CatalogueItemDeactivated.
**Depends on:** Platform.

## 6. Data
Catalogue item, Price list (core / country), Price, Tax category, Discount limit. See [data model](../data-model.md).

## 7. Open questions
None.
