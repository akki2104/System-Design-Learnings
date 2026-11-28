# Revision — Topic 061: Delivery Guarantees

**Format:** Active recall — answer before reading the answer.
**Completed:** 2026-11-28

---

## Q1. Give one way a duplicate appears at the producer → broker hop and one at the broker → consumer hop, with fixes.

<details>
<summary>Answer</summary>

Hop 1: the broker stores the message but the producer's ack is lost, so the producer retries — a duplicate. Fix: an idempotent producer (stable ID/sequence reused on retries, with the broker deduplicating on it). Hop 3: the consumer does the work and crashes before acking/committing, so the message is redelivered. Fix: an idempotent consumer.

</details>

---

## Q2. What does Kafka's "exactly-once" cover, and what doesn't it?

<details>
<summary>Answer</summary>

It covers read-process-write cycles entirely inside Kafka: output messages and the consumer's offset commit are atomic, and read_committed consumers see only committed output. It does not cover external effects — e.g. a consumer that processes a payment event and crashes before committing will be re-delivered the event, and the payment would run again unless the consumer is idempotent.

</details>

---

## Q3. A consumer checks "seen ID X?", does the work, then records X in a separate step. What goes wrong, and why must the ID be producer-assigned rather than a broker delivery tag?

<details>
<summary>Answer</summary>

A crash between the work and recording X means the retry finds no record and re-runs the work. Fix: record the ID in the same transaction as the effect. The ID must be assigned by the producer and identical on every redelivery; a broker's delivery tag changes per delivery, so it can't identify the same logical message.

</details>

---

## Q4. Pick a guarantee and justify: (a) CPU samples every second, (b) wallet credits, (c) push notifications.

<details>
<summary>Answer</summary>

(a) at-most-once — losing one sample is harmless, the next arrives soon. (b) at-least-once + idempotent consumer (effectively-once) — a credit must happen exactly once in effect. (c) depends on the notification's value: low-value (a "like") can be at-most-once; important ones (OTP, payment confirmation) need at-least-once with dedup by notification ID, since a missing one is worse than a duplicate.

</details>

---

## Q5. Size a dedup store: 2,000 msgs/s, IDs kept 24 hours, 50 bytes each.

<details>
<summary>Answer</summary>

2,000 × 86,400 = 172.8M IDs; × 50 B = 8.64 × 10^9 B ≈ 8.6 GB — fits comfortably in one Redis node. (Finish the arithmetic and state the implication.)

</details>

---

## Q6. What is the dual-write problem and its standard fix?

<details>
<summary>Answer</summary>

Updating the database and publishing an event are two separate systems with no atomic way to do both; a crash between them leaves one without the other. The standard fix is the outbox pattern (Topic 066): write the event into an outbox table in the same DB transaction, then publish from there.

</details>

---

## 30-Second Elevator Pitch

> A delivery guarantee is a property of the whole pipeline, not one component. Duplicates arise from lost producer acks (hop 1) and consumer crashes before ack or commit (hop 3); loss arises from broker failure (hop 2) or acking before working. The practical answer is effectively-once: at-least-once delivery plus an idempotent consumer, using a producer-assigned stable message ID recorded in the same transaction as the effect, with the broker deduplicating at hop 1. Kafka's transactions give true exactly-once only inside Kafka; external effects still need idempotency, and updating a database while publishing an event needs the outbox pattern. Choose per use case: at-most-once where loss is tolerable, at-least-once plus idempotency for business events, transactions for exact in-Kafka pipelines.

---

## Weak Areas to Watch

- Finish sizing arithmetic and state the implication (second occurrence — also 058 Q2).
- For "notifications," say which kind: a missing important notification is worse than a duplicate.
- At hop 1, a stable ID needs a deduplicating broker, not just a reused ID.
