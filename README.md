# TillForge

**The point of sale that keeps selling when the internet stops.**

TillForge is an offline-first point of sale for small shops in West Africa
(mini-markets, hardware stores, cosmetics shops, bookshops, drinks depots), with a
web dashboard that lets the owner follow the shop remotely once the connection is back.

> **Status: specification stage.** No usable software yet. Do not use in a real shop.

## Why

Most small shops track sales in a notebook or a spreadsheet: the real stock is
unknown, the till rarely balances, credit sales are poorly followed and the absent
owner sees nothing. Internet and electricity are unreliable, so cloud-only tools
stop selling when the connection drops.

## Principles

1. **Offline first**: selling, stock and reports never need the internet.
2. **No recorded sale is ever lost**, even on a power cut during checkout.
3. **Nothing is erased**: sales are cancelled or refunded, never edited or deleted.
4. **Every sensitive action is traced** in a tamper-evident audit log.
5. **Simple for a cashier** with little computer experience.
6. **The data belongs to the shop**: full export at any time.

## Version 1 scope

- One shop, **1 to 3 tills** on the local network (no internet needed).
- Sales with barcode scanner, wholesale pricing, discounts with manager approval,
  cash / **Mobile Money** / customer credit / mixed payments, ESC/POS receipts.
- Cash sessions with opening float, counted closing and end-of-day report.
- Stock computed from movements, goods receipts with weighted average cost,
  inventory counts, low-stock alerts.
- Customers and credit limits, expenses, sales and margin reports, Excel export.
- Owner web dashboard (read-only in V1), mobile first.
- Prices in whole **FCFA** (XOF).

## Architecture

| Part | Technology |
|---|---|
| Till application | Python 3.14, PySide6 (Qt 6), SQLite, Windows 10/11 |
| Tills ↔ main station | Local HTTP API, immutable events with UUIDs, idempotent sync |
| Receipts | ESC/POS thermal printers, cash drawer through the printer |
| Owner dashboard | Next.js, Supabase (PostgreSQL, row level security) |
| Cloud upload | Supabase Edge Function receiving signed event batches |

See [docs/architecture/overview.md](docs/architecture/overview.md) and the
[decision log](docs/decisions/README.md).

## Repository layout

```
desktop/    till application (Python)
web/        owner dashboard (Next.js)
supabase/   database migrations, row level security, edge functions
hardware/   tested printers, drawers and scanners
docs/       architecture, decisions, guides
```

## License

Copyright (C) 2026 Idjouola Charbel A.A.
Licensed under the **GNU Affero General Public License, version 3 only**
([LICENSE](LICENSE)). Contributions are currently closed: see
[CONTRIBUTING.md](CONTRIBUTING.md).
