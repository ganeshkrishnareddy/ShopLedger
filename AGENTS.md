# ShopLedger

## Stack

- Node.js application using Express and `body-parser` for JSON request bodies.
- Static browser UI in `public/` (HTML, CSS, and JavaScript).
- File-backed JSON data store at `data/db.json`.

## Module map

- `routes/customers.js` — customer list and Khata settlement endpoints.
- `routes/orders.js` — order list/detail, order placement, and cancellation endpoints.
- `routes/products.js` — product catalog and active coupon endpoints.
- `routes/reports.js` — dashboard, GST reconciliation, price preview, and admin export endpoints.
- `lib/coupons.js` — coupon normalization, validation, calculation, and listing.
- `lib/dates.js` — date formatting, normalization, and financial-year helpers.
- `lib/inventory.js` — product lookup, stock availability, reservation/release, and inventory summary.
- `lib/invoice.js` — invoice figure calculation and printable HTML rendering.
- `lib/ledger.js` — customer lookup, Khata charges/reversals, and settlements.
- `lib/orders.js` — order creation, retrieval, cancellation, and filtering.
- `lib/pricing.js` — subtotal, discount, and checkout total calculation.
- `lib/reports.js` — dashboard summary and GST reconciliation calculation.
- `lib/store.js` — JSON database read, write, and audit-log append operations.
- `lib/tax.js` — GST rate lookup, slab percentage, and CGST/SGST split.

## Commands

- Start the app: `node server.js` (the `npm start` script runs the same command).
- Run tests: `node --test`.

## Rules

1. Write characterization tests before changing behaviour.
2. Change only the module(s) the ticket is about.
3. Tests never read or write `data/db.json`; use in-memory data.
4. Add no dependencies.
5. Make the smallest fix that works.

## Current ticket

Invoice total and GST breakdown do not match what the customer was billed.

Allowed files: `lib/invoice.js` (`lib/tax.js` only if truly needed).
