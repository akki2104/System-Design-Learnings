# Project 1: Ticket Booking / Flash Sale System

**Status:** Design finalized 2026-11-17. Not built yet.
**Build order:** 1 of 3
**One-line pitch:** 10,000 users compete for 100 seats at the same instant and exactly 100 bookings are created, with zero seats sold twice.
**Assumed stack (confirm before building):** Python + FastAPI, PostgreSQL, Redis, Docker Compose, pytest, k6 or Locust for load tests, Prometheus metrics.

> This document follows the 7-step interview framework from Topic 002: requirements, estimation, API,
> data model, high-level design, deep dives, then failure handling and tradeoffs. The LLD section at
> the end is a plan to revisit after the LLD pattern sessions (only L001 OOP and L002 SOLID are done).

---

## 1. Requirements

### Functional
- List events and show a seat map with each seat's status.
- **Hold** one or more seats for a user for a fixed time (default 5 minutes).
- **Confirm** a hold into a booking after a mock payment succeeds.
- Release a hold when it expires or the user cancels.
- A seat is never booked by two users.
- A retried confirm request never creates two bookings.

### Non-functional
- **Correctness is the hard requirement:** zero oversells, proven by a load test.
- Hold request latency: target p99 under 200 ms at the test load (a target to measure, not a claim).
- The seat map may be a few seconds stale. The hold and confirm paths may not be stale.
- The system stays correct if Redis is down (slower is acceptable).

### Out of scope
Real payment gateway, seat pricing tiers, refunds beyond one mock path, user accounts beyond a user id, a UI.

---

## 2. Estimation (project scale)

These are test targets for a laptop or one small cloud box, not production claims.

```
Flash-sale test:  10,000 virtual users, 100 seats, all arriving within ~10 seconds
Peak hold QPS:    ~1,000/s for a few seconds
Expected result:  exactly 100 successful holds, ~9,900 fast rejections
Seat-map reads:   ~10x hold traffic (read-heavy, cacheable)
Data volume:      tiny (thousands of rows). The hard part is contention, not storage.
```
The lesson in the numbers: this system is small in data and extreme in contention on a few rows. Sharding and replication don't help. Locking strategy does.

---

## 3. API

```
GET  /events/{event_id}/seats                  seat map (may be cached, a few seconds stale)

POST /events/{event_id}/holds                  body: { user_id, seat_ids: [..] }
     201 { hold_id, expires_at }
     409 { error: "SEAT_UNAVAILABLE", seat_ids: [..] }
     429 rate limited

POST /holds/{hold_id}/confirm                  header: Idempotency-Key
     201 { booking_id }
     410 hold expired
     409 hold already confirmed by a different request

DELETE /holds/{hold_id}                        release early, 204
GET  /bookings/{booking_id}
```
Holding several seats is all-or-nothing: either every seat in the request is held or none is.

---

## 4. Data model (PostgreSQL)

```
events        (id, name, starts_at)
seats         (id, event_id, label, status, hold_id, hold_expires_at, version)
                status: AVAILABLE | HELD | BOOKED
holds         (id, user_id, event_id, status, expires_at, created_at)
                status: ACTIVE | CONFIRMED | EXPIRED | RELEASED
hold_seats    (hold_id, seat_id)
bookings      (id, hold_id UNIQUE, user_id, idempotency_key UNIQUE, status, created_at)
booked_seats  (seat_id PRIMARY KEY, booking_id)
```
- `booked_seats.seat_id` as a primary key is the last line of defence. Even if every application check has a bug, the database refuses a second booking row for the same seat.
- `bookings.idempotency_key UNIQUE` makes a retried confirm return the first result instead of creating a second booking.
- Why PostgreSQL: the core operation needs multi-row ACID transactions and row locks (Topics 024-026). Write volume is small, so nothing forces a NoSQL choice.

---

## 5. High-level design

```
              ┌────────┐
   Client ───►│  Load  │
              │Balancer│
              └───┬────┘
          ┌───────┼────────┐
          ▼       ▼        ▼
      ┌──────┐┌──────┐┌──────┐        ┌───────────────────────────┐
      │ API 1││ API 2││ API 3│ ──────►│ Redis                     │
      └──┬───┘└──┬───┘└──┬───┘        │  - seat-map cache          │
         │       │       │            │  - per-user rate limit      │
         └───────┼───────┘            │  - optional fast hold (NX)  │
                 ▼                    └───────────────────────────┘
         ┌───────────────┐
         │  PostgreSQL   │◄──── Expiry sweeper (background job:
         │ source of     │      frees holds past expires_at)
         │ truth         │
         └───────────────┘
```

**Hold flow:** rate-limit check, then one database transaction tries to move every requested seat from AVAILABLE to HELD. If any seat fails, the transaction rolls back and the client gets 409.

**Confirm flow:** one transaction checks the hold is ACTIVE and not expired, inserts the booking (idempotency key), inserts `booked_seats` rows, marks seats BOOKED and the hold CONFIRMED.

**Read flow:** seat map served cache-aside from Redis with a short TTL. A stale seat map is cosmetic: the user clicks a seat that just went, and the hold request correctly returns 409.

---

## 6. Deep dives

### 6.1 The bug this project exists to demonstrate
The naive version reads a seat, sees AVAILABLE, then writes HELD as two steps. Two requests can both read AVAILABLE before either writes, and both succeed. This is the lost-update race from Topic 026. **Milestone 1 builds this broken version on purpose and writes a test that reproduces the oversell**, so every fix can be shown to close it.

### 6.2 Three hold strategies, built behind one interface and compared

**A. Pessimistic lock**
```sql
BEGIN;
SELECT id FROM seats WHERE id = ANY($1) ORDER BY id FOR UPDATE;   -- lock rows, fixed order
-- check all are AVAILABLE (or HELD with hold_expires_at < now())
UPDATE seats SET status='HELD', hold_id=$2, hold_expires_at=$3 WHERE id = ANY($1);
COMMIT;
```
Correct and simple. Requests for the same seat queue up behind the row lock. Locking in sorted id order prevents deadlocks when two users request overlapping seats.

**B. Conditional update (optimistic)**
```sql
UPDATE seats
   SET status='HELD', hold_id=$2, hold_expires_at=$3, version=version+1
 WHERE id = ANY($1)
   AND (status='AVAILABLE' OR (status='HELD' AND hold_expires_at < now()));
-- if rows updated < seats requested: ROLLBACK and return 409
```
The check and the write are one statement. A concurrent updater waits for the row, then re-evaluates the WHERE clause against the new row and matches nothing. No explicit lock step.

**C. Redis fast hold in front of the database**
```
SET hold:seat:{id} {hold_id} NX PX 300000      -- atomic "set if absent" with expiry
```
Most of the 9,900 losers are rejected by Redis without touching PostgreSQL. The database stays the source of truth at confirm time, and `booked_seats` still guards against any disagreement between Redis and the database.

The write-up compares A, B and C on throughput, p99 latency and database load from the same load test.

### 6.3 Hold expiry
- **Lazy expiry:** the hold query treats `HELD AND hold_expires_at < now()` as available, so an expired hold frees the seat the moment someone else asks for it. No timer accuracy is needed for correctness.
- **Sweeper:** a background job marks expired holds EXPIRED and resets seats, so the seat map looks right.
- **Late payment:** a confirm that arrives after expiry returns 410 and the mock payment is marked for refund.

### 6.4 General-admission variant (flash sale of N identical items)
```sql
UPDATE inventory SET remaining = remaining - 1 WHERE item_id = $1 AND remaining > 0;
```
One atomic statement, or the same logic as a Redis Lua script for a faster front line. Zero rows updated means sold out.

### 6.5 Surge protection
- Per-user rate limit with the token bucket from the Rate Limiter case study (Redis Lua).
- Stretch goal: a waiting room that admits users in batches.

---

## 7. Failure handling, monitoring, security

| Failure | Behaviour |
|---|---|
| API server dies mid-hold | The transaction rolls back. No seat is left half-held. |
| Client retries confirm after a timeout | Idempotency key returns the original booking. |
| Redis down | Skip the Redis fast path, fall back to strategy B on PostgreSQL. Rate limiting fails open. |
| Sweeper down | Lazy expiry keeps the system correct. Only the seat map looks stale. |
| Two users, overlapping multi-seat holds | Sorted lock order prevents deadlock. One wins, one gets 409. |

**Monitoring:** the four baseline signals first (latency p50/p99, request rate, error rate, saturation: DB connections and lock wait time). Then project-specific ones: holds granted vs rejected, expired holds, oversell count (must always be 0, alert if not).

**Security:** validate seat ids belong to the event, a user can only confirm or release their own hold, rate limit by user and IP.

---

## 8. Tradeoffs

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Source of truth | PostgreSQL | Redis only | Bookings need durability and transactions. Redis is the fast filter, not the record. |
| Default strategy | Conditional update (B) | Pessimistic lock everywhere | Fewer round trips and no lock queue for the losers. A is kept for comparison. |
| Expiry | Lazy + sweeper | Timers per hold | Correctness without depending on a timer firing on time. |
| Seat map | Cached, stale allowed | Always fresh | Display staleness is harmless. The hold path is where correctness lives. |

---

## 9. LLD plan (revisit after pattern sessions)

```
api/            routers, request/response schemas (validation at the boundary)
services/       HoldService, BookingService, SeatMapService
domain/         Seat, Hold, Booking + their state transitions
strategies/     SeatHoldStrategy (interface)
                  PessimisticLockStrategy | ConditionalUpdateStrategy | RedisNxStrategy
repositories/   SeatRepository, HoldRepository, BookingRepository
infra/          db session, redis client, metrics, rate limiter
workers/        expiry_sweeper
```
- **Strategy pattern** for the three hold strategies. Adding a fourth means a new class, not an edited `if` chain (Open/Closed from L002).
- **State machine** for Seat (AVAILABLE → HELD → BOOKED, HELD → AVAILABLE) and Hold (ACTIVE → CONFIRMED / EXPIRED / RELEASED). Illegal transitions raise a domain error.
- **Dependency injection:** services receive repositories and the strategy; nothing constructs its own database client.
- **One error-translation point:** domain errors (`SeatUnavailable`, `HoldExpired`) map to HTTP codes in one handler.

---

## 10. Build plan

| Milestone | Deliverable |
|---|---|
| M1 | Schema, seat map, the naive hold, and a test that reproduces the oversell |
| M2 | Strategies A and B behind one interface. The oversell test now passes. |
| M3 | Hold expiry (lazy + sweeper), idempotent confirm, mock payment, late-payment path |
| M4 | Redis: seat-map cache, rate limit, strategy C, Redis-down fallback |
| M5 | Load test (10,000 users, 100 seats), metrics, README with measured results and a strategy comparison |

**Proof to publish:** the load-test script, the assertion `bookings == seats and duplicates == 0`, and a table of throughput and p99 per strategy.

---

## 11. Resume bullets (fill in only measured numbers)

- Built a ticket-booking backend that sold `<N>` seats to `<M>` concurrent users with zero oversells, verified by a reproducible load test.
- Implemented and benchmarked three concurrency strategies (row locks, conditional updates, Redis `SET NX`); `<strategy>` reached `<X>` req/s at p99 `<Y>` ms.
- Made booking confirmation idempotent and holds self-expiring, so client retries and crashed servers cannot double-book or leak seats.

---

## 12. Topics this uses

| Already studied | Not studied yet (learn while building) |
|---|---|
| 024 Transactions, 025 Isolation levels, 026 Locks and deadlocks, 027 MVCC | 076 Monitoring (four golden signals) |
| 032-037 Caching, cache-aside, staleness | 069 Retries and backoff (client side) |
| 056 Idempotency | 099 Distributed locks (only if strategy C grows) |
| 071 Rate limiting + Rate Limiter case study, Redis atomics (R01 partial) | |

**Interview questions it prepares:** BookMyShow / ticketing (case study #14), flash sale, inventory under contention, "how do you prevent double booking?"
