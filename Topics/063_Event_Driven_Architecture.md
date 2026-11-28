# Topic 063: Event-Driven Architecture

**Module:** 6 — Messaging, Streaming & Async (taught in the batch of prerequisites for Case Study #3 — Twitter / News Feed)
**Tier:** 🟡 SKIM (documented in full)
**Completed:** 2026-11-29
**Confidence:** 4/5

---

## 1. Why This Topic Exists

A user posts a tweet. The system must store it, fan it out to followers, index it for search, update analytics and send notifications.

- **Approach A — direct calls:** the Tweet Service calls Fanout, Search, Analytics and Notification one by one. Each new feature means editing the Tweet Service; a slow or dead Analytics slows or fails the post; the Tweet Service must know every downstream service.
- **Approach B — events:** the Tweet Service publishes **`TweetPosted`** to Kafka and moves on. Whoever cares subscribes. This is event-driven architecture (EDA). It is mostly a naming layer over 058–061.

---

## 2. Core Ideas

- **Event:** an immutable fact that **already happened**, named in the past tense (`TweetPosted`, `OrderPlaced`, `PaymentCaptured`).
- **Command:** an **imperative request addressed to one service**, which the sender expects to be carried out (`SendWelcomeEmail`, `ChargeCard`). Defining feature: imperative + addressed to a specific receiver. ("Nobody else needs to react" is a consequence, not the definition.)
- **Producer** emits events and does not know who listens; **consumers** subscribe independently = **loose coupling**: add, remove or change consumers without touching the producer.
- **Event broker:** the transport (Kafka, SNS, RabbitMQ).

---

## 3. Gains and Costs

| Gain | Why |
|---|---|
| Decoupling | New consumer without touching the producer |
| Resilience | A slow/dead consumer doesn't slow the producer; the log buffers (060) |
| Independent scaling | Each consumer group scales alone |
| Replay | New services rebuild from history (060) |

| Cost | Mitigation |
|---|---|
| **Eventual consistency** | Accept it where the sync/async test (058) allows; keep sync where the caller needs the answer |
| **Hard to trace the flow** (no single call chain) | Pass a **correlation ID** through every event; **distributed tracing** (NOT the dedup ID — that is for duplicates) |
| **Duplicates and ordering** | At-least-once delivery → idempotent consumers keyed on a dedup/event ID (056/061); order only per partition (060) |
| **Schema evolution** | Add optional fields; version events; consumers may lag behind |
| **Debugging** | Failures appear downstream; DLQs and consumer-lag monitoring |

**Outage behavior (learner's Q2):** if a consumer such as Analytics is down for 2 hours, the producer and other consumers are unaffected; Analytics resumes from its committed offset; lag grows meanwhile; retention (e.g. 7 days) must outlast the outage.

---

## 4. Two Styles of Event

- **Event notification:** thin event ("OrderPlaced, id=42"); consumers call back for details. Small, but re-couples them to the producer's API.
- **Event-carried state transfer:** the event carries the data the consumer needs; no call-back, more decoupling, bigger events, consumers keep their own copy.

---

## 5. Choreography vs Orchestration

For multi-step flows (order → payment → inventory → shipping):

```
CHOREOGRAPHY   each service reacts to events and emits the next; no central controller
               + loose coupling, simple for few steps
               - overall flow is implicit; hard to see, change, and hard to own FAILURE handling
                 (payment OK but inventory fails -> who triggers the refund?)

ORCHESTRATION  a central coordinator tells each service what to do and tracks state
               + explicit flow, easy to monitor and compensate on failure
               - the coordinator is a central dependency
```
For money-moving, multi-step flows, orchestration (or a Saga with compensating steps, Module 8) is the usual answer. Whichever you choose, state **why** and name its main weakness.

---

## 6. The Reliability Link (pays off 061)

A service must update its DB **and** publish the event: the **dual-write problem**. Crash between them → tweet in the DB but no event; Fanout and Search never see it. Fix: the **outbox pattern** (066): write the event to an outbox table **in the same DB transaction**; a relay then publishes it.

---

## 7. Worked Example: Tweet Posted

```
Tweet Service --tweet + outbox row (one transaction)--> relay publishes "TweetPosted" to Kafka (key = author_id)
   ├─ Fanout        (group "fanout")    → follower timelines
   ├─ Search indexer(group "search")    → search index
   ├─ Notification  (group "notify")    → mentions
   └─ Analytics     (group "analytics") → counts
Each: independent consumer group, idempotent on tweet_id, own lag monitoring + DLQ.
A new "Trending" service later just subscribes; the Tweet Service is unchanged.
```

---

## 8. Decision Box

```
One caller needs a result to continue                      → synchronous call (058)
Many services react to something that happened             → publish an event
Tell ONE service to do a specific job                      → command / queue
Multi-step workflow, flow must be visible, failures matter → orchestration
Multi-step, simple, few steps                              → choreography
Strong consistency needed immediately                      → don't use events for that step
```
**Interview sentence:** "The Tweet Service writes the tweet and an outbox row in one transaction and publishes `TweetPosted` to Kafka. Fanout, search, notifications and analytics are independent consumer groups that are idempotent on tweet ID, so I can add consumers without changing the producer. I'd carry a correlation ID for tracing."

---

## 9. Common Mistakes

| Mistake | Correction |
|---|---|
| "Event-driven" for everything | Use sync where the caller needs the answer |
| Calling a command an event | Events: past-tense facts; commands: imperative to one service |
| Non-idempotent consumers | Dedupe on event ID |
| DB commit then a separate publish | Dual-write; use the outbox |
| Careless schema changes | Optional fields, versioned events |
| Using the dedup ID for tracing | Correlation ID + tracing for tracing; dedup ID for duplicates |
| Choosing choreography/orchestration without a reason | Justify it, including who owns failure handling |

---

## 10. Real Interview Questions

1. "Event vs command?"
2. "What happens when one consumer is down for hours?"
3. "How do you trace a request across event-driven services?"
4. "Choreography or orchestration for checkout?"
5. "How do you update the DB and publish an event reliably?"

---

## 11. Revision Questions
See `Revision/Revision_063.md`.

## 12. Summary
- EDA: producers publish immutable past-tense events; consumers subscribe independently, giving loose coupling, resilience, independent scaling and replay.
- Commands are imperative, addressed to one service; events are facts about the past.
- Costs: eventual consistency, tracing (correlation IDs), duplicates/ordering (idempotent consumers), schema evolution, debugging.
- Choreography = implicit flow, loose; orchestration = explicit coordinator; failure-handling ownership usually favors orchestration/Saga for payments.
- Dual-write between DB and broker is fixed with the outbox pattern (066).
