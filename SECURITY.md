# Security Policy

TillForge is at the specification stage and **must not be used in a real shop
yet**.

## Reporting a vulnerability

Please do not disclose vulnerability details in a public issue. Use GitHub's
private vulnerability reporting ("Report a vulnerability" in the Security tab).

Do not attach sales databases, customer data, credentials or receipts.

## Supported versions

Until the first stable release, only the latest development version receives
fixes.

## Security principles

- Offline-first: selling never depends on the internet.
- Recorded sales are never edited or deleted; corrections are new, traced records.
- Every sensitive action (discount, cancellation, refund, stock correction,
  drawer opening) is recorded in a tamper-evident audit log.
- No server secret is ever stored in the desktop application.
- Each shop only sees its own data in the cloud (PostgreSQL row level security).
