# ShopLedger

## Stack

- Node.js with CommonJS, Express 4, and body-parser. Browser UI uses plain HTML, CSS, and JavaScript.
- `server.js` serves `public/`, mounts API routers under `/api`, and serves printable HTML invoices.
- `config.js` holds shop, tax, and coupon settings. `data/db.json` is the app's JSON datastore.

## Module map

- `routes/customers.js` — Lists customers and records Khata settlements.
- `routes/orders.js` — Lists, fetches, places, and cancels orders.
- `routes/products.js` — Lists products and active coupons.
- `routes/reports.js` — Serves the dashboard, GST reconciliation, cart pricing preview, and admin export.
- `lib/coupons.js` — Normalizes codes, validates eligibility, and calculates discounts.
- `lib/dates.js` — Formats dates, normalizes date keys, and derives fiscal years.
- `lib/inventory.js` — Looks up products, checks sellable stock, handles stock updates, and summarizes inventory.
- `lib/invoice.js` — Recalculates invoice figures and renders printable HTML.
- `lib/ledger.js` — Manages Khata charges, reversals, balances, and settlements.
- `lib/orders.js` — Adds, fetches, filters, and cancels order records.
- `lib/pricing.js` — Calculates checkout subtotals, coupon discounts, line GST, and totals.
- `lib/reports.js` — Builds dashboard summaries and compares invoice figures with saved order totals and tax.
- `lib/store.js` — Reads and rewrites the JSON datastore and maintains its audit log.
- `lib/tax.js` — Resolves item GST rates and splits GST into CGST and SGST.

## Commands

- Start the app with `node server.js` or `npm start`.
- Run tests with `node --test`. There are currently no test files, and the package's test script is a placeholder.

## Rules

1. Write characterization tests before changing behavior.
2. Change only the modules the ticket is about.
3. Tests must use in-memory data and must never read or write `data/db.json`.
4. Add no dependencies.
5. Make the smallest fix that works.

## Current ticket

The printable invoice total and GST breakdown do not match what the customer was billed. Checkout saves totals from `pricing.computeTotals()`, while the invoice recalculates them with `computeInvoiceFigures()`.

Allowed files: `lib/invoice.js`; `lib/tax.js` only if truly needed.
