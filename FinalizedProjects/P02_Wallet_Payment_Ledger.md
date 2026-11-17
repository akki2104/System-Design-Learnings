# Project 2: Wallet / Payment Ledger

**Status:** Design finalized 2026-11-17. Not built yet.
**Build order:** 2 of 3
**One-line pitch:** A wallet service where money is never created, lost or moved twice, even under concurrent transfers, client retries and server crashes.
**Assumed stack (confirm before building):** Python + FastAPI, PostgreSQL, Docker Compose, pytest, k6 or Locust, Prometheus metrics. Redis is optional here.

> Follows the 7-step framework from Topic 002. The LLD section is a plan to revisit after the LLD
> pattern sessions (only L001 OOP and L002 SOLID are done).

---

## 1. Requirements

### Functional
- Create a wallet account for a user.
- Deposit money (mock top-up).
- Transfer money between two wallets.
- Get a balance and a paginated statement.
- Reverse a transfer (as a new transaction, never by editing history).

### Non-functional
- **Money is conserved:** the sum of all ledger entries is always zero.
- **No negative balances** on user wallets.
- **Exactly-once effect:** a request retried with the same idempotency key moves money once.
- **Auditability:** the ledger is append-only. Nothing is updated or deleted.
- Balance reads right after a transfer must reflect it (read-your-writes).

### Out of scope
Real payment gateway, multiple currencies and FX, KYC, interest, fraud detection, a UI.

---

## 2. Estimation (project scale)

Test targets for a laptop or one small cloud box, not production claims.

```
Accounts:          10,000
Load test:         200 concurrent clients, random transfers between random accounts
Retry storm test:  every request sent 3 times with the same idempotency key
Invariants checked after every run:
   total money before == total money after
   no user balance < 0
   each idempotency key applied exactly once
Storage:           2 entries per transfer, ~100 bytes each. Small.
```
As with the ticket system, the difficulty is correctness under concurrency on shared rows, not data volume.

---

## 3. API

```
POST /accounts                         { owner_id }                      201 { account_id }

POST /deposits                         header: Idempotency-Key
                                       { account_id, amount }            201 { transaction_id }

POST /transfers                        header: Idempotency-Key
                                       { from_account, to_account, amount }
     201 { transaction_id }
     422 { error: "INSUFFICIENT_FUNDS" }
     422 key reused with a different request body
     409 a request with this key is still in progress

POST /transfers/{id}/reversals         header: Idempotency-Key           201 { transaction_id }

GET  /accounts/{id}/balance            reads from the primary
GET  /accounts/{id}/entries?cursor=    newest first, keyset pagination
```
All amounts are integers in the smallest unit (paise). Floats are never used for money.

---

## 4. Data model (PostgreSQL)

```
accounts          (id, owner_id, type, balance, allow_negative, created_at)
                    type: USER | SYSTEM
                    CHECK (allow_negative OR balance >= 0)
transactions      (id, type, status, reverses_transaction_id, created_at)
                    type: DEPOSIT | TRANSFER | REVERSAL
entries           (id, transaction_id, account_id, direction, amount, created_at)
                    direction: DEBIT | CREDIT     amount > 0     append-only
idempotency_keys  (key PRIMARY KEY, request_hash, response_body, created_at)
```
- **Double-entry:** every transaction writes at least two entries, and its debits equal its credits. A deposit debits a SYSTEM "external funding" account and credits the user, so deposits obey the same rule.
- `accounts.balance` is a cached running total, updated in the same transaction as the entries. The entries are the truth; the balance can always be rebuilt from them.
- The `CHECK` constraint is the last line of defence against a negative balance, below every application check.
- Why PostgreSQL: this is the textbook case for ACID transactions (Topic 024). Eventual consistency is not acceptable for money.

---

## 5. High-level design

```
   Client ──► Load Balancer ──► API servers (stateless)
                                     │
                                     ▼
                           ┌───────────────────┐
                           │ PostgreSQL primary │  all writes + balance reads
                           └─────────┬─────────┘
                                     │ replication
                                     ▼
                           ┌───────────────────┐
                           │ Read replica       │  statements only (optional stretch)
                           └───────────────────┘

   Background: reconciliation job
     - per account: sum(entries) == accounts.balance
     - globally:    sum(all credits) == sum(all debits)
```

**Transfer flow, one database transaction:**
```
BEGIN
 1. INSERT idempotency key            (conflict → return stored response, stop)
 2. SELECT ... FROM accounts
      WHERE id IN (from, to) ORDER BY id FOR UPDATE      -- lock both, fixed order
 3. check from.balance >= amount      (else ROLLBACK, 422)
 4. INSERT transaction
 5. INSERT entries: DEBIT from, CREDIT to
 6. UPDATE both account balances
 7. store the response on the idempotency key row
COMMIT
```

---

## 6. Deep dives

### 6.1 Why the two account rows are locked in sorted order
Transfer A→B and transfer B→A arriving together would each lock one row and wait for the other: a deadlock (Topic 026). Always locking the lower account id first removes the cycle.

### 6.2 The lost-update bug, reproduced on purpose
Milestone 1 builds the naive version (read balance, compute, write) and a test that runs two concurrent withdrawals from one account and shows money appearing from nowhere. The fix is then shown two ways:
- **Row lock:** `SELECT ... FOR UPDATE` before reading the balance.
- **Conditional update:** `UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1`, then check one row was updated.

### 6.3 Isolation level
Default is READ COMMITTED with explicit row locks, which is enough because every balance read that leads to a write is locked. The alternative is SERIALIZABLE with a retry on serialization failure. The write-up explains both and measures the retry rate under load (Topic 025).

### 6.4 Idempotency done properly
- The key row is inserted **in the same transaction** as the ledger rows. They commit together, so a retry sees either the finished result or nothing at all. There is no window where the money moved but the key was not recorded.
- A second request with the same key blocks on the primary key until the first commits, then finds the row and returns the stored response.
- The row stores a hash of the request body. The same key with a different body is rejected with 422, because that is a client bug, not a retry.
- Keys are kept for 24 hours, then cleaned up.

### 6.5 Append-only ledger and reversals
A wrong transfer is fixed by a new REVERSAL transaction with the opposite entries, linked by `reverses_transaction_id`. History is never edited, so the audit trail always explains the current balance.

### 6.6 Reads
- Balance reads go to the primary, because a user who just sent money must see it (read-your-writes, Topic 040).
- Statements use keyset pagination: `WHERE (created_at, id) < ($cursor) ORDER BY created_at DESC, id DESC LIMIT 50`, backed by an index on `(account_id, created_at, id)` (Topic 022). Offset pagination gets slower as the page number grows.

---

## 7. Failure handling, monitoring, security

| Failure | Behaviour |
|---|---|
| Server crashes mid-transfer | The transaction rolls back. No partial debit. |
| Client times out and retries | Same idempotency key returns the first result. Money moves once. |
| Two transfers drain one account at once | Row lock serializes them. The second sees the new balance and gets 422. |
| Deadlock anyway (a bug) | PostgreSQL aborts one transaction. The service retries it once and logs it. |
| Cached balance drifts from entries | Reconciliation job detects it and alerts. |

**Monitoring:** the four baseline signals (latency, request rate, error rate, saturation: DB connections and lock wait). Then: transfers per second, insufficient-funds rate, idempotent replays, deadlock count, reconciliation mismatches (must be 0, alert if not).

**Security:** a caller may only move money out of an account they own, amounts validated as positive integers with an upper bound, no balances or payloads in logs (log ids and statuses only).

---

## 8. Tradeoffs

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Money representation | Integer minor units | Float / decimal string | Floats lose precision. Integers are exact. |
| Balance | Cached column + entries | Sum entries on every read | Fast reads. Entries remain the truth and reconciliation checks the cache. |
| Concurrency | Row locks, sorted order | SERIALIZABLE everywhere | Simpler to reason about and no retry loop. SERIALIZABLE kept as a measured comparison. |
| Corrections | Reversal transaction | Update or delete rows | Keeps the audit trail intact. |
| Idempotency store | Same database, same transaction | Redis | Atomic with the ledger write. A separate store can disagree with the ledger. |

---

## 9. LLD plan (revisit after pattern sessions)

```
api/            routers, schemas (validation at the boundary)
services/       TransferService, DepositService, ReversalService, StatementService
domain/         Money (value object), Account, Transaction, LedgerEntry
                errors: InsufficientFunds, IdempotencyConflict, AccountNotFound
repositories/   AccountRepository, LedgerRepository, IdempotencyRepository
infra/          UnitOfWork (one transaction per use case), db session, metrics
workers/        reconciliation_job, idempotency_key_cleanup
```
- **Money value object:** immutable, integer amount, refuses negative or mixed-currency arithmetic. Bare integers never travel through the service layer.
- **Unit of Work:** each service method runs inside one transaction boundary, so "all or nothing" is enforced in one place.
- **Single Responsibility:** `TransferService` decides the business rule; repositories only persist.
- **Dependency inversion:** services depend on repository interfaces, which lets tests run against in-memory fakes.
- **One error-translation point:** domain errors map to HTTP codes in a single handler.

---

## 10. Build plan

| Milestone | Deliverable |
|---|---|
| M1 | Schema, accounts, deposits, the naive transfer, and a test that reproduces the lost update |
| M2 | Correct transfer: row locks in sorted order, double-entry writes, `CHECK` constraint |
| M3 | Idempotency keys (same transaction), request-hash check, retry-storm test |
| M4 | Reversals, statements with keyset pagination, reconciliation job |
| M5 | Load test with invariant checks, metrics, README with measured results and the isolation-level comparison |

**Proof to publish:** the invariant checker script and its output after a concurrent load test: money conserved, zero negative balances, zero duplicate applications.

---

## 11. Resume bullets (fill in only measured numbers)

- Built a double-entry wallet ledger that conserved every unit of money across `<N>` concurrent transfers, verified by automated invariant checks.
- Made transfers idempotent with keys committed atomically with the ledger write; `<K>` duplicate requests in a retry-storm test moved money exactly once each.
- Eliminated deadlocks with ordered row locking and compared it against SERIALIZABLE isolation (`<X>` vs `<Y>` transfers/s, `<Z>`% retries).

---

## 12. Topics this uses

| Already studied | Not studied yet (learn while building) |
|---|---|
| 021 Relational modelling, 022 Indexing | 055 Sagas (only if a multi-service version is attempted) |
| 024 ACID, 025 Isolation levels, 026 Locks and deadlocks, 027 MVCC | 048 Consistency models |
| 039-040 Replication and read-your-writes | 076 Monitoring |
| 056 Idempotency and exactly-once effect | 081-082 Authentication |

**Interview questions it prepares:** Payment gateway (case study #10), digital wallet, "how do you prevent double spending?", "walk me through an idempotent API."
