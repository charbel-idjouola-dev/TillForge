# Architecture overview

```
            SHOP (no internet needed)                           ONLINE
 ┌──────────────────────────────────────────┐        ┌───────────────────────────┐
 │  Main station (Windows PC)               │        │  Supabase (PostgreSQL)    │
 │  - Till application (Python + Qt)        │ ─────> │  - copy of the shop data  │
 │  - Reference SQLite database             │  when  │    (row level security)   │
 │  - Local sync service                    │ online │  - encrypted backups      │
 │  - Receipt printer, drawer, scanner      │        └─────────────┬─────────────┘
 └───────────────▲──────────────────────────┘                      │
                 │ local network                                    v
 ┌───────────────┴──────────┐  ┌──────────────────────┐  ┌───────────────────────────┐
 │ Till 2                   │  │ Till 3               │  │ Owner dashboard (Next.js) │
 │ local SQLite + outbox    │  │ (same)               │  │ phone or computer         │
 └──────────────────────────┘  └──────────────────────┘  └───────────────────────────┘
```

## Failure levels

1. **Internet down**: nothing changes in the shop; data is uploaded when the
   connection returns.
2. **Local network down**: a till keeps selling with its own database (known
   catalogue and prices); its sales wait in a local outbox and are sent to the
   main station automatically. Displayed stock may be late, and the screen says so.
3. **Power cut**: each sale is committed (SQLite WAL, `synchronous=FULL`) before
   the receipt is printed. An unpaid sale in progress is offered for recovery at
   restart.

## Distributed data model

- The **main station is the reference** for catalogue, prices, accounts and stock.
- Sales, payments, stock movements and audit entries are **immutable events**
  identified by a UUID created where they happen. Receiving the same event twice
  changes nothing (idempotent sync).
- **Stock is never copied**: it is computed from movements. Two tills selling the
  last item while disconnected produce a stock of -1, raising a "to check" alert
  instead of refusing a sale that already happened.
- **Reference data** (products, prices, users) flows down from the main station
  with a version number. A till never edits it offline.
- **The cloud is a copy**: the V1 dashboard is read-only, so there is no
  synchronization conflict to resolve.

## Desktop code layers

Same layering as SyncForge: `domain` (pure business rules), `application` (use
cases and contracts), `infrastructure` (SQLite, printers, network, cloud),
`interfaces` (Qt, command line). The domain knows nothing about Qt, SQLite or
Windows and is tested without any hardware.

## Money

Amounts are whole FCFA integers. Floating point numbers are never used for money,
and every rounding rule is explicit.

## Fiscal compliance (Benin)

Benin requires standardized invoices certified by the tax administration (MECeF
devices or the online e-MECeF service). Its offline rules are being researched.
TillForge isolates it behind a **fiscal module** contract with three modes: none,
local certified device, online service.
