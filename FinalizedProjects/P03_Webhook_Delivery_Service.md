# Project 3: Webhook Delivery Service

**Status:** Design finalized 2026-11-17. **Revised 2026-12-07** after Module 6 (Kafka, Delivery Guarantees, Stream Processing, Event-Driven Architecture, CQRS, CDC/Outbox, Object Storage). Not built yet.
**Build order:** 3 of 3
**One-line pitch:** Accept an event once and deliver it to every subscribed URL at least once, surviving slow receivers, failing receivers and crashed workers.
**Assumed stack (confirm before building):** Python + FastAPI, PostgreSQL, Redis, MinIO (S3-compatible, only for the stretch goals), Docker Compose, pytest, k6 or Locust, Prometheus metrics.

> Follows the 7-step framework from Topic 002. The LLD section is a plan to revisit after the LLD
> pattern sessions (only L001 OOP and L002 SOLID are done).

**What a webhook is:** an HTTP POST one system sends to another to say "something happened", for example a payment provider telling a shop that a payment succeeded. Sending the request is easy. Guaranteeing it arrives at a server you don't control is the project.

---

## 0. What changed in this revision

| Area | v1 (2026-11-17) | v2 (2026-12-07) | Topic behind it |
|---|---|---|---|
| Ingest | Event and every delivery row inserted in one transaction | Event is stored with a "not yet fanned out" marker in one transaction. A separate fan-out worker creates the delivery rows. Ingest latency no longer grows with the number of subscribed endpoints. | 066 Outbox |
| Guarantee wording | "At-least-once plus dedupe" | The exact crash windows are named, acknowledgement happens only after the attempt is recorded, and idempotency is layered: producer key, event id, delivery id. | 061 Delivery Guarantees |
| Replay | One delivery at a time | Plus replay from an event cursor or time range to one endpoint (the log idea from Kafka, on a Postgres table). | 060 Kafka |
| Circuit breaker | Trips after N consecutive failures | Trips on failure rate over a rolling time window. | 062 Stream Processing |
| Delivery log | One attempts table | Attempts are append-only and partitioned by month. The `deliveries` row is the read model for status queries. Old partitions are exported to object storage. | 065 CQRS, 096 Object Storage |
| Kafka | One line: "documented upgrade path" | Evaluated properly in section 8, including why Postgres stays the queue and what would trigger a switch. | 060, 063 |
| Estimation | Fan-out per event was left vague | Fan-out is stated (3 endpoints per event on average) and the delivery count is derived from it. | 003 |

---

## 1. Requirements

### Functional
- Register an endpoint: a URL, a signing secret and the event types it wants.
- Ingest an event through an API.
- Deliver the event to every matching endpoint with an HTTP POST.
- Retry failed deliveries with increasing delays, then give up into a dead-letter state.
- Replay a single dead or past delivery on request.
- Replay a range of past events to one endpoint (stretch goal, see 6.9).
- Show a delivery log: every attempt, status code and duration.

### Non-functional
- **At-least-once delivery:** an accepted event is never silently lost. Duplicates are possible and expected.
- **Durability:** an event is stored before the API says "accepted".
- **Isolation:** one slow or dead endpoint must not delay deliveries to others.
- Ingest latency: target p99 under 100 ms (a target to measure). Delivery is asynchronous.
- **Ordering is not guaranteed.** This is stated up front, as real providers do.

### Out of scope
A dashboard UI, multi-tenant billing, fan-out to millions of endpoints, guaranteed ordering.

---

## 2. Estimation (project scale)

Test targets for a laptop or one small cloud box, not production claims.

```
Endpoints:        100 registered. Each event type matches about 3 endpoints on average,
                  so fan-out per event ≈ 3 (a mock receiver service plays all 100).
Ingest test:      500 events/s for 2 minutes → 60,000 events
Deliveries:       60,000 × 3 = ~180,000 delivery rows → ~1,500 deliveries/s while ingest runs
Receiver chaos:   30% of responses fail, 5% hang past the timeout → ~35% of attempts fail
Attempts:         1 / (1 - 0.35) ≈ 1.5 attempts per delivery → ~280,000 attempt rows
Worker chaos:     kill a delivery worker AND a fan-out worker mid-run
Expected result:  every delivery eventually SUCCEEDED or DEAD, none stuck, none missing
Test backoff:     base delay is configurable. Production default 5 s. The chaos test uses 200 ms
                  so the run finishes in minutes instead of hours.
```
**Hypothesis to confirm or kill with the load test:** a single PostgreSQL instance using `FOR UPDATE SKIP LOCKED` can claim ~1,500 rows/s with several workers. If it cannot, that measurement is the trigger for the Kafka discussion in section 8.

---

## 3. API

```
POST /endpoints            { url, secret, event_types: [..], rate_limit_per_sec }   201
PATCH /endpoints/{id}      pause / resume / rotate secret

POST /events               header: Idempotency-Key
                           { type, payload }          payload capped at 256 KB (413 above that)
     202 { event_id }      accepted and stored; fan-out and delivery happen asynchronously

GET  /events/{id}/deliveries          status per endpoint
GET  /deliveries/{id}/attempts        every attempt with status code and duration
POST /deliveries/{id}/replay          new delivery row for the same event and endpoint
POST /endpoints/{id}/replay           { from_event_id | since, until }   (stretch) range replay
```

**What the receiver gets:**
```
POST <endpoint url>
X-Webhook-Id:           <event id, stable across every retry, every endpoint and every replay>
X-Webhook-Delivery-Id:  <delivery id, stable across retries of one delivery, new on replay>
X-Webhook-Timestamp:    <unix seconds, refreshed on every attempt>
X-Webhook-Signature:    v1=<HMAC-SHA256(secret, timestamp + "." + body)>
```
The receiver verifies the signature, rejects timestamps older than 5 minutes (stops replayed requests), and picks its dedupe key:
- dedupe on `X-Webhook-Id` to process each event once, even across replays;
- dedupe on `X-Webhook-Delivery-Id` to ignore retries but still process an intentional replay.

---

## 4. Data model (PostgreSQL)

```
endpoints          (id, url, secret, event_types, status, rate_limit_per_sec)
                     status: ACTIVE | PAUSED

events             (id BIGSERIAL, type, payload, idempotency_key UNIQUE,
                    created_at, fanned_out_at NULL)
                     id is monotonic, so it doubles as a replay cursor
                     fanned_out_at IS NULL  ==  "still in the outbox"

deliveries         (id, event_id, endpoint_id, replay_no DEFAULT 0, status,
                    attempt_count, next_attempt_at, locked_until)
                     status: PENDING | IN_PROGRESS | SUCCEEDED | DEAD
                     UNIQUE (event_id, endpoint_id, replay_no)

delivery_attempts  (id, delivery_id, attempt_no, status_code, duration_ms, error, created_at)
                     append-only, PARTITION BY RANGE (created_at), one partition per month

Indexes:
  events      (id) WHERE fanned_out_at IS NULL           -- the fan-out worker's claim query
  deliveries  (status, next_attempt_at)                  -- the delivery worker's claim query
```
- **Two queues, both plain tables.** `events WHERE fanned_out_at IS NULL` is the outbox. `deliveries WHERE status = PENDING` is the delivery queue. Neither needs a separate broker.
- **The outbox idea (Topic 066):** the API writes the event and returns. The fact "this event still needs fanning out" lives in the same row, committed in the same transaction, so there is no moment where an event is accepted but forgotten. A worker turns events into delivery rows afterwards.
- **Why fan-out is not done inside the API request:** one event can match many endpoints. Doing N inserts inside the ingest request makes ingest latency depend on N and makes a slow database slow the producer. Moving it out keeps ingest at one insert.
- **Endpoints are evaluated at fan-out time.** An endpoint registered after an event was fanned out does not receive that event unless a replay is requested.
- Why PostgreSQL as the queue: durable, transactional with the event insert, and `FOR UPDATE SKIP LOCKED` lets many workers claim different rows without blocking each other. See section 8 for why Kafka is not the starting point.

---

## 5. High-level design

```
 Producer ──► API servers ──► PostgreSQL
              (one INSERT       events (outbox: fanned_out_at IS NULL)
               into events)         │
                                    │ claim (SKIP LOCKED)
                                    ▼
                          ┌─────────────────┐   INSERT deliveries
                          │ Fan-out workers │ ─────────────────────► deliveries (the queue)
                          │ (M)             │   + set fanned_out_at         │
                          └─────────────────┘   in ONE transaction          │ claim due rows
                                                                            ▼
                                                    ┌────────────────────────┐     ┌──────────────┐
                                                    │ Delivery workers (N)    │────►│ Redis        │
                                                    │ 1. claim (SKIP LOCKED)  │     │ rate buckets │
                                                    │ 2. sign + HTTP POST     │     │ breaker state│
                                                    │ 3. record attempt       │     └──────────────┘
                                                    │ 4. success / retry /    │
                                                    │    dead                 │────► Receiver URLs
                                                    └────────────────────────┘      (someone else's servers)
```

**Fan-out loop:**
```
BEGIN
  SELECT id, type FROM events
   WHERE fanned_out_at IS NULL
   ORDER BY id LIMIT 100
   FOR UPDATE SKIP LOCKED;

  for each event:
     INSERT INTO deliveries (event_id, endpoint_id, status, next_attempt_at)
       SELECT e.id, ep.id, 'PENDING', now()
         FROM endpoints ep
        WHERE ep.status = 'ACTIVE' AND e.type = ANY(ep.event_types)
     ON CONFLICT (event_id, endpoint_id, replay_no) DO NOTHING;
     UPDATE events SET fanned_out_at = now() WHERE id = e.id;
COMMIT
```
A fan-out worker that dies mid-loop rolls back, the events stay un-fanned, and another worker picks them up. The `ON CONFLICT` makes a repeated fan-out harmless.

**Delivery worker loop:**
```
BEGIN
  SELECT ... FROM deliveries
   WHERE (status = 'PENDING'      AND next_attempt_at <= now())
      OR (status = 'IN_PROGRESS'  AND locked_until    <  now())     -- crashed worker's rows
   ORDER BY next_attempt_at
   LIMIT 20
   FOR UPDATE SKIP LOCKED;
  UPDATE ... SET status='IN_PROGRESS', locked_until = now() + interval '60 seconds';
COMMIT                                  -- release the DB transaction BEFORE any network call

for each claimed delivery:
   check endpoint rate limit and circuit breaker
   POST with timeout (10 s), no redirects followed
   record a delivery_attempts row
   2xx      → status = SUCCEEDED
   failure  → attempt_count += 1
              attempts left → status = PENDING, next_attempt_at = now() + backoff
              none left     → status = DEAD
```

---

## 6. Deep dives

### 6.1 The delivery guarantee, stated exactly
The guarantee is **at-least-once delivery with an idempotent receiver**, which produces an exactly-once *effect* (Topics 056, 061). Exactly-once delivery across a network is not achievable, so the design names the windows where a duplicate can occur rather than hiding them:

| Crash point | What happens | Result |
|---|---|---|
| Worker POSTs, receiver processes, worker dies before recording the attempt | `locked_until` expires, another worker re-sends | **Duplicate** (receiver must dedupe) |
| Worker dies before the POST | Row is reclaimed after `locked_until` | One delivery, no duplicate |
| Receiver processes but its 2xx is lost on the network | Treated as failure, retried | **Duplicate** |
| API dies after inserting the event | Event is in the outbox, fan-out finds it | No loss |
| Fan-out worker dies mid-loop | Transaction rolled back, event still un-fanned | No loss, no partial fan-out |

The rule that makes loss impossible is **acknowledge only after the outcome is recorded**: a delivery leaves the queue only when its row is updated to SUCCEEDED or DEAD, never before the send. Doing it the other way round (mark done, then send) turns every crash into a lost event. That reversed version is one of the "broken first" experiments in section 11.

**Three layers of idempotency, each at a different boundary:**
1. Producer → service: `Idempotency-Key` on `POST /events` (6.7).
2. Fan-out → deliveries: `UNIQUE (event_id, endpoint_id, replay_no)` makes fan-out repeatable.
3. Service → receiver: `X-Webhook-Id` and `X-Webhook-Delivery-Id` let the receiver dedupe.

### 6.2 The visibility timeout
`locked_until` is how a crashed worker's rows come back. It must be longer than the HTTP timeout, or a slow request gets handed to a second worker while the first is still sending.

### 6.3 Never hold a database transaction across the HTTP call
The claim commits first. A receiver that hangs for 10 seconds would otherwise pin a database connection and row locks for 10 seconds, and a few slow receivers would exhaust the pool.

### 6.4 Retry schedule: exponential backoff with jitter
```
delay = random(0, min(cap, base * 2^attempt))        base = 5 s, cap = 1 hour, 8 attempts
```
The delay doubles so a struggling receiver gets room to recover. The random part ("jitter") spreads retries out. Without it, every delivery that failed in the same outage retries at the same instant and knocks the receiver over again.

### 6.5 Protecting receivers and isolating bad ones
- **Per-endpoint rate limit:** the token bucket from the Rate Limiter case study, one Redis key per endpoint, logic in a Lua script so it is atomic.
- **Circuit breaker on failure rate, not on a streak.** v1 tripped after N consecutive failures. That misses an endpoint failing 60% of the time, because a success every few attempts resets the streak. v2 keeps counters in 10-second buckets in Redis and trips when, over the last 60 seconds, there were at least 20 attempts and at least half failed. This is a small sliding-window aggregation, the same shape as the windowed counting in Topic 062.
  - **CLOSED:** deliveries flow normally.
  - **OPEN:** deliveries for this endpoint are skipped and left PENDING with `next_attempt_at` pushed to the end of the cooldown. Other endpoints are unaffected.
  - **HALF_OPEN:** after the cooldown, one trial delivery goes out. Success closes the breaker, failure re-opens it with a longer cooldown.
- A delivery skipped because the breaker is open does **not** consume one of its 8 attempts. Otherwise a long outage would send everything to DEAD without ever really trying.

### 6.6 Security specific to webhooks
- **Signatures** let the receiver prove the request came from this service and was not altered.
- **SSRF protection:** endpoint URLs are user input. Before sending, resolve the host and refuse private, loopback and link-local addresses (for example `10.0.0.0/8`, `127.0.0.1`, `169.254.169.254`), require HTTPS, and do not follow redirects. Resolve once and connect to that resolved IP, otherwise DNS can answer differently between the check and the connection.
- **Secret rotation:** accept two secrets during a changeover window (stretch goal).

### 6.7 Idempotent ingest
`events.idempotency_key UNIQUE`: a producer that retries `POST /events` gets the original `event_id` back and no second event. Insert with `ON CONFLICT DO NOTHING`, then read the existing row if nothing was inserted.

### 6.8 The delivery log as a read model (CQRS, light)
- The write side is the worker appending to `delivery_attempts`. It is high volume and append-only.
- The read side is mostly `deliveries`, which already holds the current status and attempt count, so "what happened to this event?" never has to scan attempts. Attempts are read only when someone drills into one delivery.
- **Retention:** attempts are partitioned by month. A scheduled job exports a partition older than 30 days to object storage as compressed newline-delimited JSON, then drops the partition. Dropping a partition is instant. Deleting millions of rows is not. (stretch goal, Topic 096 lifecycle idea)
- **Large payloads:** inline payloads are capped at 256 KB. A common alternative is a thin event that carries only ids, with the receiver fetching the full object over an API. Noted as an option, not built.

### 6.9 Replay: per delivery, and over a cursor
- **Single replay:** `POST /deliveries/{id}/replay` inserts a new delivery row with `replay_no + 1`, same event, same endpoint. The old row's history is untouched.
- **Range replay (stretch):** `events.id` is monotonic, so it behaves like a Kafka offset. `POST /endpoints/{id}/replay { from_event_id }` inserts new delivery rows (next `replay_no`) for every matching event after that id, in chunks of 1,000 so a large replay cannot flood the queue or starve live traffic. The use case is real: an endpoint was down or buggy for two days and the owner wants everything since Tuesday again.
- This takes the one idea from Kafka that fits here (a durable, ordered log you can re-read from any position) without taking on a broker.

---

## 7. Failure handling and monitoring

| Failure | Behaviour |
|---|---|
| Receiver returns 5xx or times out | Attempt recorded, retried with backoff, DEAD after the last attempt |
| Receiver down for hours | Circuit breaker opens. Deliveries wait without burning attempts, then resume. |
| Delivery worker crashes mid-delivery | `locked_until` expires, another worker reclaims the row. Possible duplicate, no loss. |
| Fan-out worker crashes | Its transaction rolls back. Events stay in the outbox and are picked up again. |
| API server crashes after insert | The event row is committed, so fan-out finds it. |
| Redis down | Rate limiting fails open with a conservative per-worker local limit. Breaker state falls back to per-worker memory. Delivery continues. |
| PostgreSQL down | Ingest returns 503. Producers retry with their idempotency key. |
| Burst of events | The outbox grows. Ingest stays fast because it is one insert. Delivery lag grows and is visible in the metrics below. |

**Monitoring:** the four baseline signals first (ingest latency, request rate, error rate, saturation: DB connections and worker utilisation). Then:
- **Outbox depth and age:** `events` with `fanned_out_at IS NULL`, and the age of the oldest one. Says whether fan-out is keeping up.
- **Delivery queue depth and age:** PENDING rows due now, and the age of the oldest. Says whether delivery is keeping up. These two ages are the main alerts.
- Delivery success rate, retry rate, DEAD count, endpoints with an open breaker.

---

## 8. Tradeoffs

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Queue | PostgreSQL tables + SKIP LOCKED | Kafka / RabbitMQ / Redis list | See the Kafka analysis below. |
| Fan-out | Separate worker reading an outbox | Insert all delivery rows inside the ingest request | Ingest latency stays constant as endpoints grow. Costs an extra hop and a short fan-out delay. |
| Guarantee | At-least-once + receiver dedupe | "Exactly-once delivery" | Not achievable over a network. Honest guarantee plus stable ids. |
| Retries | Backoff with jitter, capped | Fixed interval | Avoids synchronized retry waves against a recovering receiver. |
| Circuit breaker | Failure rate over a rolling window | N consecutive failures | A streak counter is reset by an occasional success and misses a 60%-failing endpoint. |
| Ordering | Not guaranteed | Per-endpoint ordering | Ordering forces one-at-a-time delivery per endpoint and lets one bad event block the rest. Stretch goal. |
| Give-up state | DEAD + manual replay | Retry forever | Bounded work, and a human can inspect before replaying. |

### Why PostgreSQL stays the delivery queue, and Kafka is not the starting point
Kafka is the right tool for *transporting and replaying an event stream*. Delivering to many independent third-party servers has a different shape, and three of its needs are awkward on a log:

1. **Head-of-line blocking.** A partition is consumed in order by one consumer. If a message to a slow endpoint sits at the head, every message behind it in that partition waits, including messages for healthy endpoints. The isolation requirement ("one bad endpoint must not delay others") is the opposite of what a partition gives you by default.
2. **Per-message delayed retries.** Kafka has no "try this one again in 40 seconds". The usual workaround is a chain of retry topics (retry-5s, retry-30s, retry-5m) plus a dead-letter topic, with consumers that pause until the delay passes. That is more moving parts than a `next_attempt_at` column.
3. **Per-delivery state.** Attempt count, last error, breaker pause and replay history are all row-shaped state. A log stores events, not mutable status you can query.

PostgreSQL gives per-row scheduling, per-endpoint isolation through the claim query, and transactional writes with the event, in one system.

**What would trigger a switch, and what changes:**
- The load test shows Postgres cannot sustain the claim rate, or the `deliveries` table's churn causes unacceptable bloat and vacuum pressure (Topic 027).
- Other systems need to consume the same event stream (audit, analytics, search indexing). At that point the event log belongs in Kafka, fed by outbox/CDC (Topic 066), while delivery state stays in Postgres.
- Likely end state at larger scale is **both**: Kafka as the event backbone, Postgres (or a similar store) as the delivery scheduler.

---

## 9. LLD plan (revisit after pattern sessions)

```
api/            routers, schemas (validation at the boundary, URL checks)
services/       EndpointService, EventIngestService, ReplayService
domain/         Endpoint, Event, Delivery (state machine), DeliveryAttempt
workers/        FanOutWorker, DeliveryWorker
delivery/       RetryPolicy (interface) → ExponentialJitterPolicy
                Signer (HMAC), HttpSender, CircuitBreaker (windowed), EndpointRateLimiter
repositories/   EndpointRepository, EventRepository (outbox claim lives here),
                DeliveryRepository (delivery claim lives here)
infra/          db session, redis client, metrics, url safety checker, object store client
```
- **State machine** for Delivery: PENDING → IN_PROGRESS → SUCCEEDED / PENDING (retry) / DEAD. Replay does not move a DEAD row; it creates a new row. Illegal moves raise a domain error.
- **Strategy pattern** for `RetryPolicy`, so a fixed-interval or provider-specific schedule is a new class.
- **Single Responsibility:** signing, sending, rate limiting, breaker logic and retry scheduling are separate classes, each testable alone.
- **Dependency injection:** the worker receives its sender, signer, limiter, breaker and repositories, so tests swap the HTTP sender for a fake that fails on command.

---

## 10. Build plan

| Milestone | Deliverable |
|---|---|
| M1 | Endpoints, idempotent event ingest, event stored with `fanned_out_at NULL` |
| M2 | Fan-out worker, delivery worker with SKIP LOCKED claim, HTTP POST, attempts log, mock receiver service |
| M3 | Backoff with jitter, DEAD state, single replay, visibility timeout, **delivery-worker-kill and fan-out-worker-kill tests** |
| M4 | HMAC signatures, per-endpoint rate limit, windowed circuit breaker, SSRF checks |
| M5 | Chaos + load test, metrics, range replay, partition export to object storage, README with measured results |

**Proof to publish:** the chaos run output: 60,000 events, ~180,000 deliveries, 35% attempt failures, one delivery worker and one fan-out worker killed, and a final count showing every delivery SUCCEEDED or DEAD with none lost or stuck.

---

## 11. Broken-first experiments (the ground rule, made concrete)

Each is built wrong first, with a test that fails, then fixed. The before/after output goes in the README.

| Experiment | Broken version | The test that exposes it | Fix |
|---|---|---|---|
| Ack before send | Mark the delivery SUCCEEDED, then POST | Kill the worker between the two steps. Count events that were never delivered. | Record the outcome only after the attempt |
| Synchronous delivery | Deliver inside `POST /events` | Make one receiver slow. Ingest p99 rises for everyone. | Outbox + async workers |
| Fan-out inside ingest | Insert all delivery rows in the API request | Raise endpoints per event. Ingest latency grows with it. | Separate fan-out worker |
| No jitter | Backoff without randomness | Fail 1,000 deliveries at once. Plot retry timing and see spikes. | Jitter |
| Streak-based breaker | Trip on N consecutive failures | Endpoint failing 60% of the time never trips. | Failure rate over a window |
| Transaction across HTTP | Keep the claim transaction open during the POST | A few hanging receivers exhaust the connection pool. | Commit the claim first |

---

## 12. Resume bullets (fill in only measured numbers)

- Built a webhook delivery service with at-least-once delivery; `<N>` events delivered with zero loss while `<P>`% of receiver responses failed and both a delivery worker and a fan-out worker were killed mid-run.
- Used PostgreSQL `FOR UPDATE SKIP LOCKED` as a durable queue with a visibility timeout and an outbox-style fan-out; `<W>` workers sustained `<X>` deliveries/s.
- Reproduced `<K>` failure modes first (lost-on-crash ack ordering, retry storms, streak-based breaker blind spot), then fixed each with a measured before/after.
- Added jittered exponential backoff, per-endpoint rate limiting, a failure-rate circuit breaker and HMAC-signed requests with SSRF protection.

---

## 13. Topics this uses

| Already studied | Not studied yet (learn while building) |
|---|---|
| 056 Idempotency, 058 Async processing, 059 Message queues | 069 Timeout, retry, backoff + jitter |
| 060 Kafka, 061 Delivery guarantees (the Kafka analysis and 6.1) | 070 Circuit breaker |
| 062 Stream processing (windowed breaker), 063 Event-driven architecture | 076 Monitoring (the four golden signals) |
| 065 CQRS, 066 CDC / Outbox (fan-out), 096 Object storage (retention export) | |
| 024-026 Transactions and locking, 027 MVCC (queue-table churn) | |
| 071 Rate limiting + Rate Limiter case study, Redis atomics (R01 partial) | |
| 098 Unique IDs, 011 HMAC / TLS basics | |

**Learn 069 and 070 before M3 and M4.** The backoff schedule and the breaker are the heart of this project, and both are still untaught.

**Interview questions it prepares:** Notification system (case study #5), job scheduler / task queue, payment gateway callbacks, "how do you guarantee delivery to a third party?", "Kafka or a database as a queue?", "what is the outbox pattern and why?"
