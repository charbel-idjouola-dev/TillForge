# Decision log

| # | Date | Decision |
|---|---|---|
| T01 | 2026-12-07 | Name: TillForge |
| T02 | 2026-12-07 | Public repository, AGPL-3.0-only, contributions closed by default |
| T03 | 2026-12-07 | V1: one shop, 1 to 3 tills on the local network, owner web dashboard |
| T05 | 2026-12-07 | Desktop: Python 3.14, PySide6, SQLite on Windows 10/11; web: Next.js and Supabase; single repository |
| T06 | 2026-12-07 | Main station is the reference; sales, payments, stock movements and audit entries are immutable UUID events synced idempotently; stock is computed from movements; V1 cloud is read-only |
| T07 | 2026-12-07 | Money as whole FCFA integers, never floating point |
| T08 | 2026-12-07 | Standardized invoicing isolated in a fiscal module with three modes; regulatory study before any fiscal code |
| T09 | 2026-12-07 | Cloud upload through a Supabase Edge Function receiving signed batches; no server secret in the desktop app |
