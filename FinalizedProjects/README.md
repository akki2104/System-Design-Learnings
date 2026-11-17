# Finalized Projects

Backend projects chosen to turn the system design theory in this repository into working code.
Each document is a design and build plan written before any code: requirements, estimation, API,
data model, high-level design, deep dives, failure handling, tradeoffs, an LLD plan and milestones.

**Decided:** 2026-11-17 · **Status:** designs finalized, nothing built yet · **Order:** build 1, then 2, then 3.

| # | Project | Core problem | Main topics exercised |
|---|---------|--------------|-----------------------|
| 1 | [Ticket Booking / Flash Sale](P01_Ticket_Booking_Flash_Sale.md) | 10,000 users, 100 seats, zero oversells | Locking strategies, seat holds with expiry, idempotent confirm, Redis fast path |
| 2 | [Wallet / Payment Ledger](P02_Wallet_Payment_Ledger.md) | Money never created, lost or moved twice | ACID transactions, double-entry ledger, deadlock avoidance, idempotency keys |
| 3 | [Webhook Delivery Service](P03_Webhook_Delivery_Service.md) | Deliver every event at least once to servers you don't control | Durable queue, retries with backoff, dead-letter and replay, rate limiting, signatures |

## Why this order
1. **Ticket booking** has the clearest result to demonstrate and uses topics already studied.
2. **Wallet ledger** reuses the same locking skills and adds a stricter correctness bar.
3. **Webhook delivery** needs retries, backoff and delivery guarantees, which are still ahead in the curriculum.

## Ground rules
- Every project starts by building the broken version and a test that reproduces the bug.
- Resume bullets use only numbers measured by a reproducible test in the project's own repository.
- The stack in each document (Python, FastAPI, PostgreSQL, Redis) is an assumption to confirm before building.
- LLD sections are plans. They get revisited after the LLD pattern sessions.
