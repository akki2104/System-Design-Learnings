# Topic 061: Delivery Guarantees

**Module:** 6 — Messaging, Streaming & Async (taught in the batch of prerequisites for Case Study #3 — Twitter / News Feed)
**Tier:** 🔴 MUST
**Completed:** 2026-11-28
**Confidence:** 4/5

---

## 1. Why This Topic Exists

Delivery guarantees have appeared in four places already: the lost-response problem (056), acks in a queue (059), offset commits and `acks` in Kafka (060), and replication loss (039). They are one question asked at different points: **when something fails, is a message lost, duplicated, or handled exactly once?** The key idea: a guarantee belongs to the **whole pipeline**, not to one component. A message crosses three hops, and each fails differently. "At-least-once + idempotency" is the standard combo answer.

---

## 2. The Three Guarantees (revision)

- **At-most-once:** never retried; it can be **lost**, never duplicated.
- **At-least-once:** retried until acknowledged; never lost, but can be **duplicated**.
- **Exactly-once:** processed one time; the goal, and the hard one.

---

## 3. Where Loss and Duplicates Come From — the Three Hops

```
Producer ──(1)──► Broker ──(2)──► (stored) ──(3)──► Consumer
```

| Hop | What can go wrong | Result | Fix |
|---|---|---|---|
| **1. Producer → broker** | Broker stores it, but the producer's ack is lost, so the producer retries | **Duplicate** in the broker (the lost-response problem of 056) | **Idempotent producer**: the producer reuses a stable ID/sequence on retries **and the broker deduplicates on it** (Kafka: producer ID + sequence number per partition; SQS FIFO: a deduplication ID within a time window) |
| **2. Broker durability** | The broker dies before persisting or replicating | **Loss** | `acks=all`, replication, persistent queues (059/060) |
| **3. Broker → consumer** | Consumer does the work, then crashes before acking/committing | **Duplicate** processing (redelivery) | **Idempotent consumer** |
| **3b.** | Consumer acks/commits *before* working, then crashes | **Loss** | Ack/commit **after** processing |

Even with a perfect broker, hops 1 and 3 can duplicate. A stable ID only helps if **something checks it** — at hop 1 the broker, at hop 3 the consumer.

---

## 4. What Exactly-Once Can Mean

**1. Effectively-once (the practical answer):**
```
at-least-once delivery  +  idempotent processing  =  the effect happens once
```
The consumer deduplicates with a message ID, or the operation is naturally idempotent (upsert, `ZADD`).

**2. Transactional exactly-once inside a closed system.** Kafka can run a consume → process → produce cycle **atomically**: the output messages and the consumer's offset commit succeed or fail together, and `read_committed` consumers only see committed output. This is **true atomic exactly-once, but only while everything stays inside Kafka** (e.g. stream processing from one topic to another).

**What it does NOT cover:** anything outside Kafka. If the processing step writes to an external database, sends an email, or charges a card, Kafka's transaction can't undo or dedupe it. Example (the learner's): Kafka stores the payment event once and a consumer processes it, then crashes before committing; another consumer picks up the same event — the payment would run again unless the consumer is idempotent (Topic 056).

**3. The dual-write problem.** Updating your database and publishing an event are **two systems** with no atomic way to do both. Crash between them and you have the data without the event, or the reverse. Standard fix: the **outbox pattern** (Topic 066) — write the event into an outbox table in the *same* DB transaction and publish from there.

---

## 5. Making a Consumer Idempotent

- **A stable message ID, assigned by the producer**, identical on every redelivery. A broker's delivery tag changes per delivery, so it can't be the dedup key.
- **Record the ID in the same transaction as the effect** (Topic 056's crash window). If "do the work" and "record the ID" are separate steps, a crash between them lets the retry run the work again.
- **Natural idempotency** where possible: upserts, `ZADD`, "set status = X", versioned writes.
- **Dedup store size and lifetime:** remember IDs only as long as a duplicate could still arrive (the retry/replay window).

```
Example:   1,000 msgs/s, remember 1 hour → 1,000 × 3,600 = 3.6M IDs × 40 B ≈ 144 MB
Learner's: 2,000 msgs/s, remember 24 h, 50 B/ID → 2,000 × 86,400 = 172.8M IDs × 50 B
           = 8.64×10^9 B ≈ 8.6 GB  → fits comfortably in one Redis node
```
**Replay caution (060):** if you reset a Kafka consumer's offset and reprocess old messages, a short-lived dedup store won't recognize them; the consumer must be idempotent on its own merits.

---

## 6. Poison Messages in This Picture

After N failed attempts a message goes to a dead-letter queue — a deliberate decision to stop delivering it. So "at-least-once" really means *at-least-once unless dead-lettered*, and someone has to look at the DLQ.

---

## 7. Choosing a Guarantee

| Case | Pick | Why |
|---|---|---|
| Metric samples (CPU every second), location pings | at-most-once | Losing one reading is harmless; the next arrives soon; retries cost more than they're worth |
| Orders, payments, wallet credits, fanout | at-least-once + idempotent consumer | Losing it is a bug; duplicates are absorbed |
| Notifications | depends on value: low-value ("someone liked your post") → at-most-once can be fine; important (OTP, payment confirmation) → at-least-once + dedup by notification ID, since a *missing* one is worse than a duplicate | Name which kind you mean |
| Exact counts in a pipeline staying inside Kafka | transactional exactly-once | Needs exact aggregates; every hop is in one system |

Stronger guarantees cost latency and complexity. Don't buy more than the use case needs.

---

## 8. Decision Box

```
Losing a message is acceptable, duplicates are not          → at-most-once
Losing is a bug (most business events)                      → at-least-once + idempotent consumer
Pipeline entirely inside Kafka and needs exact results      → Kafka transactions
Update DB + publish an event                                → outbox pattern (066), not two separate writes
```
**Interview sentence:** "Delivery is at-least-once end to end. I get effectively-once by making the consumer idempotent — a producer-assigned message ID recorded in the same transaction as the effect. Kafka's exactly-once covers read-process-write inside Kafka; external effects still need idempotency."

---

## 9. Common Mistakes

| Mistake | Correction |
|---|---|
| Claiming "exactly-once delivery" with no scope | Say what is exactly-once and where (inside Kafka's boundary, or effects via idempotency) |
| Thinking the broker alone settles it | Producer retries and consumer crashes also create duplicates |
| A stable ID with nothing checking it | The broker (hop 1) or the consumer (hop 3) must deduplicate on it |
| Using the broker's delivery tag as the dedup key | It changes on redelivery; use a producer-assigned ID |
| Recording the ID in a separate step from the effect | A crash between them re-runs the work |
| Dedup window shorter than the replay/retry window | Late duplicates slip through |
| Two separate writes (DB, then broker) | Crash between them diverges; use the outbox pattern |
| Picking at-most-once for notifications without saying which kind | A missing important notification is worse than a duplicate |
| Leaving a sizing calculation as an unevaluated expression | Finish the arithmetic and state the implication |

---

## 10. Real Interview Questions

1. "What delivery guarantee does your design provide, and how?"
2. "How can a duplicate appear even if the broker is reliable?"
3. "What does Kafka's exactly-once cover, and what doesn't it?"
4. "How do you make a consumer idempotent? What's the dedup key?"
5. "How do you update a database and publish an event reliably?"

---

## 11. Revision Questions
See `Revision/Revision_061.md`.

## 12. Summary
- A guarantee belongs to the whole pipeline: producer → broker → consumer can each lose or duplicate.
- Duplicates arise from lost producer acks (hop 1) and consumer crashes before ack/commit (hop 3); loss arises from broker failure (hop 2) or acking before working.
- Effectively-once = at-least-once + idempotent processing; the dedup key is a producer-assigned stable ID, recorded in the same transaction as the effect.
- Kafka transactions give true exactly-once only inside Kafka; external effects still need idempotency. The outbox pattern (066) handles DB-plus-event atomicity.
- Choose per use case: at-most-once for tolerable loss, at-least-once + idempotent for business events, transactions for in-Kafka exact pipelines.
