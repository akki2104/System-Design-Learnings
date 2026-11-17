# Project 3: Webhook Delivery Service

**Status:** Design finalized 2026-11-17. Not built yet.
**Build order:** 3 of 3
**One-line pitch:** Accept an event once and deliver it to every subscribed URL at least once, surviving slow receivers, failing receivers and crashed workers.
**Assumed stack (confirm before building):** Python + FastAPI, PostgreSQL, Redis, Docker Compose, pytest, k6 or Locust, Prometheus metrics.

> Follows the 7-step framework from Topic 002. The LLD section is a plan to revisit after the LLD
> pattern sessions (only L001 OOP and L002 SOLID are done).

**What a webhook is:** an HTTP POST one system sends to another to say "something happened", for example a payment provider telling a shop that a payment succeeded. Sending the request is easy. Guaranteeing it arrives at a server you don't control is the project.

---

## 1. Requirements

### Functional
- Register an endpoint: a URL, a signing secret and the event types it wants.
- Ingest an event through an API.
- Deliver the event to every matching endpoint with an HTTP POST.
- Retry failed deliveries with increasing delays, then give up into a dead-letter state.
- Replay a dead or past delivery on request.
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
Endpoints:        100 registered (a mock receiver service plays all of them)
Ingest test:      500 events/s for 2 minutes  → 60,000 events
Receiver chaos:   30% of responses fail, 5% hang past the timeout
Worker chaos:     kill a worker process mid-run
Expected result:  every event eventually SUCCEEDED or DEAD, none stuck, none missing
Storage:          1 event row + 1 delivery row per endpoint + 1 row per attempt
```

---

## 3. API

```
POST /endpoints            { url, secret, event_types: [..], rate_limit_per_sec }   201
PATCH /endpoints/{id}      pause / resume / rotate secret

POST /events               header: Idempotency-Key
                           { type, payload }
     202 { event_id }      accepted and stored; delivery happens asynchronously

GET  /events/{id}/deliveries          status per endpoint
GET  /deliveries/{id}/attempts        every attempt with status code and duration
POST /deliveries/{id}/replay          put a DEAD or finished delivery back in the queue
```

**What the receiver gets:**
```
POST <endpoint url>
X-Webhook-Id:         <event id, stable across retries>
X-Webhook-Timestamp:  <unix seconds>
X-Webhook-Signature:  v1=<HMAC-SHA256(secret, timestamp + "." + body)>
```
The receiver verifies the signature, rejects timestamps older than 5 minutes (stops replayed requests), and uses `X-Webhook-Id` to ignore duplicates.

---

## 4. Data model (PostgreSQL)

```
endpoints          (id, url, secret, event_types, status, rate_limit_per_sec,
                    consecutive_failures, paused_until)
                     status: ACTIVE | PAUSED
events             (id, type, payload, idempotency_key UNIQUE, created_at)
deliveries         (id, event_id, endpoint_id, status, attempt_count,
                    next_attempt_at, locked_until)
                     status: PENDING | IN_PROGRESS | SUCCEEDED | DEAD
delivery_attempts  (id, delivery_id, attempt_no, status_code, duration_ms, error, created_at)

Index: deliveries (status, next_attempt_at)     -- the worker's claim query
```
- The `deliveries` table **is** the queue. The event and its delivery rows are inserted in one transaction, so there is no moment where an event exists but its deliveries don't (this is the outbox idea from Topic 066).
- Why PostgreSQL as the queue: durable, transactional with the event insert, and `FOR UPDATE SKIP LOCKED` lets many workers claim different rows without blocking each other. It is enough at this scale. Kafka or RabbitMQ is the documented upgrade path, not the starting point.

---

## 5. High-level design

```
 Producer ──► API servers ──► PostgreSQL
              (store event     events + deliveries (the queue)
               + deliveries        ▲          │
               in ONE tx)          │          │ claim due rows
                                   │          ▼
                              ┌────┴──────────────────┐        ┌────────────────┐
                              │ Delivery workers (N)   │──────►│ Redis           │
                              │  1. claim (SKIP LOCKED)│       │ per-endpoint    │
                              │  2. sign + HTTP POST   │       │ token bucket    │
                              │  3. record attempt     │       └────────────────┘
                              │  4. success / retry /  │
                              │     dead               │──────► Receiver URLs
                              └───────────────────────┘        (someone else's servers)
```

**Worker loop:**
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
   check endpoint rate limit and pause state
   POST with timeout (10 s), no redirects followed
   record a delivery_attempts row
   2xx      → status = SUCCEEDED
   failure  → attempt_count += 1
              attempts left → status = PENDING, next_attempt_at = now() + backoff
              none left     → status = DEAD
```

---

## 6. Deep dives

### 6.1 Why delivery is at-least-once, and why that is acceptable
A worker can POST successfully and crash before recording the success. The row's `locked_until` passes, another worker claims it and sends it again. Losing the event is not acceptable, so the design accepts duplicates and gives the receiver a stable id to dedupe on. Exactly-once delivery across a network is not achievable; at-least-once plus an idempotent receiver gives an exactly-once effect (Topic 056).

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
- **Circuit breaker:** after N consecutive failures, the endpoint is paused for a cooling-off period. Then one trial delivery is sent. Success resumes it; failure extends the pause. Workers stop wasting attempts on a dead endpoint and other endpoints are unaffected.

### 6.6 Security specific to webhooks
- **Signatures** let the receiver prove the request came from this service and was not altered.
- **SSRF protection:** endpoint URLs are user input. Before sending, resolve the host and refuse private, loopback and link-local addresses (for example `10.0.0.0/8`, `127.0.0.1`, `169.254.169.254`), require HTTPS, and do not follow redirects. Otherwise a user could make the service call internal systems.
- **Secret rotation:** accept two secrets during a changeover window (stretch goal).

### 6.7 Idempotent ingest
`events.idempotency_key UNIQUE`: a producer that retries `POST /events` gets the original `event_id` back and no second set of deliveries.

---

## 7. Failure handling and monitoring

| Failure | Behaviour |
|---|---|
| Receiver returns 5xx or times out | Attempt recorded, retried with backoff, DEAD after the last attempt |
| Receiver down for hours | Circuit breaker pauses it. Deliveries wait and resume, or go DEAD and can be replayed. |
| Worker crashes mid-delivery | `locked_until` expires, another worker reclaims the row. Possible duplicate, no loss. |
| API server crashes after insert | Event and deliveries were committed together, so delivery proceeds. |
| Redis down | Rate limiting fails open with a conservative per-worker local limit. Delivery continues. |
| PostgreSQL down | Ingest returns 503. Producers retry with their idempotency key. |

**Monitoring:** the four baseline signals first (ingest latency, request rate, error rate, saturation: DB connections and worker utilisation). Then: queue depth (PENDING rows due now), age of the oldest due delivery, delivery success rate, retry rate, DEAD count, paused endpoints. Queue depth and oldest-delivery age are the two that say whether workers are keeping up.

---

## 8. Tradeoffs

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Queue | PostgreSQL table + SKIP LOCKED | Kafka / RabbitMQ / Redis list | Transactional with the event insert, durable, one less system. Upgrade path documented. |
| Guarantee | At-least-once + receiver dedupe | "Exactly-once delivery" | Not achievable over a network. Honest guarantee plus a stable event id. |
| Retries | Backoff with jitter, capped | Fixed interval | Avoids synchronized retry waves against a recovering receiver. |
| Ordering | Not guaranteed | Per-endpoint ordering | Ordering forces one-at-a-time delivery per endpoint and lets one bad event block the rest. Stretch goal. |
| Give-up state | DEAD + manual replay | Retry forever | Bounded work, and a human can inspect before replaying. |

---

## 9. LLD plan (revisit after pattern sessions)

```
api/            routers, schemas (validation at the boundary, URL checks)
services/       EndpointService, EventIngestService, ReplayService
domain/         Endpoint, Event, Delivery (state machine), DeliveryAttempt
delivery/       DeliveryWorker, RetryPolicy (interface) → ExponentialJitterPolicy
                Signer (HMAC), HttpSender, CircuitBreaker, EndpointRateLimiter
repositories/   EndpointRepository, EventRepository, DeliveryRepository (claim query lives here)
infra/          db session, redis client, metrics, url safety checker
```
- **State machine** for Delivery: PENDING → IN_PROGRESS → SUCCEEDED / PENDING (retry) / DEAD, and DEAD → PENDING on replay. Illegal moves raise a domain error.
- **Strategy pattern** for `RetryPolicy`, so a fixed-interval or provider-specific schedule is a new class.
- **Single Responsibility:** signing, sending, rate limiting and retry scheduling are separate classes, each testable alone.
- **Dependency injection:** the worker receives its sender, signer, limiter and repositories, so tests swap the HTTP sender for a fake that fails on command.

---

## 10. Build plan

| Milestone | Deliverable |
|---|---|
| M1 | Endpoints, idempotent event ingest, event + deliveries in one transaction |
| M2 | Worker with SKIP LOCKED claim, HTTP POST, attempts log, mock receiver service |
| M3 | Backoff with jitter, DEAD state, replay, visibility timeout and the worker-kill test |
| M4 | HMAC signatures, per-endpoint rate limit, circuit breaker, SSRF checks |
| M5 | Chaos + load test, metrics, README with measured results |

**Proof to publish:** the chaos run output: 60,000 events, 30% receiver failures, one worker killed, and a final count showing every delivery SUCCEEDED or DEAD with none lost or stuck.

---

## 11. Resume bullets (fill in only measured numbers)

- Built a webhook delivery service with at-least-once delivery; `<N>` events delivered with zero loss while `<P>`% of receiver responses failed and a worker was killed mid-run.
- Used PostgreSQL `FOR UPDATE SKIP LOCKED` as a durable queue with a visibility timeout; `<W>` workers sustained `<X>` deliveries/s.
- Added retries with jittered exponential backoff, per-endpoint rate limiting, a circuit breaker and HMAC-signed requests with SSRF protection.

---

## 12. Topics this uses

| Already studied | Not studied yet (learn while building) |
|---|---|
| 056 Idempotency, 058 Async processing, 059 Message queues | 061 Delivery guarantees |
| 024-026 Transactions and locking | 069 Timeout, retry, backoff + jitter |
| 071 Rate limiting + Rate Limiter case study, Redis atomics (R01 partial) | 070 Circuit breaker |
| 098 Unique IDs, 011 HMAC / TLS basics | 066 Outbox pattern, 076 Monitoring |

**Interview questions it prepares:** Notification system (case study #5), job scheduler / task queue, payment gateway callbacks, "how do you guarantee delivery to a third party?"
