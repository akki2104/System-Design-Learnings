# Topic 060: Log-Based Streaming (Kafka)

**Module:** 6 — Messaging, Streaming & Async (taught in the batch of prerequisites for Case Study #3 — Twitter / News Feed)
**Tier:** 🔴 MUST
**Completed:** 2026-11-28
**Confidence:** 4/5

---

## 1. Why This Topic Exists

Topic 059's queue has three limits: a message is **deleted once acknowledged** (no going back); each message goes to **one** worker (several services seeing every event needs extra routing); and a new service that needs **last week's events** has nothing to read. Anchor: a tweet is posted; the fanout service, search indexer, analytics job and notification service all need it; one of them has a bug and must re-process yesterday's tweets. A queue can't do that. A **log** can. Highest-signal topic in the module.

---

## 2. The Core Idea: an Append-Only Log

Kafka stores messages in an **ordered, append-only log on disk**. Each new message goes on the end and gets an **offset** (0, 1, 2, …). **Reading does not delete anything.**

```
offset:   0     1     2     3     4     5     6   ← new messages appended here
        [ m ] [ m ] [ m ] [ m ] [ m ] [ m ] [ m ]
                          ▲
            Consumer A's bookmark = 3 (it has read 0..2)
                  ▲
      Consumer B's bookmark = 1 (a slower, independent reader)
```
Each consumer keeps its **own bookmark (offset)** and reads forward. Messages are kept for a **retention period** (e.g. 7 days) or size limit whether or not anyone has read them. **Replay = move the bookmark back.** That — retention plus a per-consumer offset — is the precise answer to "why can Kafka replay and RabbitMQ can't."

---

## 3. Topics and Partitions

- A **topic** is a named stream (`tweets`), split into **partitions**; each partition is its own ordered log and is the unit of scaling.
- **Ordering is guaranteed only within a partition**, not across the topic.
- The producer picks the partition by hashing a **key**: `hash(key) % number_of_partitions`. The same key always lands in the same partition, so all of one user's events stay in order.

This is Topic 041 again: the key is a **shard key**, with the same trouble — a celebrity's key creates a **hot partition** (Topic 043), and changing the partition count later changes `% N` and remaps keys (Topic 042).

---

## 4. Brokers and Replication

Partitions are spread across **brokers** (Kafka servers). Each partition has a **leader replica** and **follower replicas** (replication factor, e.g. 3) — the leader-follower model of Topic 039. Producers and consumers talk to the leader; followers copy it; if the leader dies, an up-to-date follower is promoted.

An **in-sync replica (ISR)** is a follower that is caught up. The producer's **`acks`** setting:

| `acks` | Meaning | Risk |
|---|---|---|
| `0` | Fire and forget | Can lose messages silently |
| `1` | The leader wrote it | If the leader dies before followers copy it, the message is **lost** (the async-replication loss of Topic 039) |
| `all` | All in-sync replicas have it | Durable; costs extra latency |

Pair `acks=all` with **`min.insync.replicas`** (e.g. 2) so a write is refused when too few copies exist. **Cost of safety:** added latency, and reduced availability — if fewer than the minimum replicas are in sync, writes are rejected.

---

## 5. Consumer Groups

Consumers join a **consumer group**. Within a group, **each partition is read by exactly one consumer**, so the group splits the work.

```
Topic "tweets", 6 partitions        Group "fanout" with 3 consumers:  each reads 2 partitions
                                    Group "fanout" with 10 consumers: only 6 active, 4 idle
                                    Group "search" (separate): receives ALL messages independently
```
- **Parallelism is capped by the partition count.**
- **Different groups are independent**: each gets every message with its own offsets — pub/sub with no exchange.
- When a consumer joins or leaves, partitions are **reassigned** (a rebalance, with a brief pause).

---

## 6. Offsets and Delivery Guarantees

A consumer **commits its offset** to record progress — the same logic as acks in Topic 059:
- **Commit after processing:** a crash means re-reading from the last commit → **duplicates** possible (**at-least-once**); make consumers idempotent (Topic 056).
- **Commit before processing:** a crash can **skip** messages (**at-most-once**).

**Consumer lag** = latest offset − committed offset — the Kafka version of queue depth.

---

## 7. Why Kafka Is Fast

Sequential disk appends, reads served largely from the OS page cache, **batching and compression**, and minimal copying from disk to network. A single broker can sustain on the order of hundreds of thousands of small messages per second; clusters reach millions.

---

## 8. Retention and Compaction

- **Time/size retention:** keep N days, then delete old segments.
- **Log compaction:** keep only the **latest value per key** — for "current state per key" streams.

---

## 9. A Preview of "Exactly-Once" (Topic 061 covers it fully)

An **idempotent producer** stops duplicates from producer retries. **Transactions** let a consumer read, process and write results plus its offset *atomically, inside Kafka* — exactly-once within Kafka. Side effects outside Kafka (an email, a payment) still need idempotency (Topic 056).

---

## 10. Kafka vs a Queue

```
Task distribution, per-message routing, retries/delays, DLQ, modest volume  → queue (RabbitMQ/SQS)
High-throughput event streams; several independent consumers; replay;
  order per key; the log as a source of truth                                → Kafka
```
Kafka's costs: more operational weight; no built-in per-message ack, delay or dead-letter (do-it-yourself); a poison message **blocks its partition** until handled; partition counts must be planned up front.

---

## 11. Worked Example and Capacity

```
Topic "tweets": 64 partitions, keyed by author_id (each author's tweets stay in order).
Producer: the API.  Consumer groups: fanout (up to 64 workers), search-indexer, analytics, notifications.

Storage = write rate × retention time × replication factor
  Example:     1 MB/s, 1 day, RF 3 → 1 × 86,400 = 86.4 GB/day → × 3 ≈ 260 GB
  Learner's:   5 MB/s, 7 days, RF 3 → 5 × 86,400 × 7 × 3 = 9,072,000 MB ≈ 9 TB
               (provision more in practice — disks are kept well below full, so ~13–15 TB)
```

---

## 12. Decision Box

```
Need replay or many independent readers of the same events      → Kafka
Need ordering for one user/entity                                → key by that entity (order is per partition)
Need durable writes                                              → acks=all + min in-sync replicas
Just distribute tasks to workers with retries/DLQ                → a queue
Parallelism needed                                               → enough partitions (consumers ≤ partitions)
```
**Interview sentence:** "I'd publish tweet events to a Kafka topic partitioned by author ID, so each author's events stay in order. The fanout, search and analytics services are separate consumer groups, each reading everything at its own pace, and any of them can replay after a bug. Producers use acks=all and consumers commit offsets after processing with idempotent handling."

---

## 13. Common Mistakes

| Mistake | Correction |
|---|---|
| "Kafka is a queue" | It is a retained log: reading doesn't delete, and consumers keep their own offsets |
| Expecting global ordering | Order is guaranteed only within a partition |
| More consumers than partitions | The extras sit idle; parallelism is capped by partitions |
| Using `acks=1` for data that can't be lost | The leader can die before followers copy; use `acks=all` |
| Forgetting hot partitions | A hot key overloads one partition (Topic 043) |
| Assuming exactly-once covers external effects | Only within Kafka; outside it you still need idempotency |
| Answering "why replay?" with only "Kafka stores logs" | Name the mechanism: retention + a per-consumer offset (bookmark) |

---

## 14. Real Interview Questions

1. "Kafka vs RabbitMQ — when would you pick each?"
2. "How does Kafka guarantee ordering, and what is the limit?"
3. "How do consumer groups work, and what caps parallelism?"
4. "What does acks=all buy you, and what does it cost?"
5. "A consumer crashes — what happens to its messages?"
6. "How much disk does a topic need?"

---

## 15. Revision Questions
See `Revision/Revision_060.md`.

## 16. Summary
- Kafka is an append-only, retained log; messages get offsets, reading doesn't delete, and each consumer holds its own offset — which is what enables replay.
- Topics split into partitions; order exists only within a partition; the key chooses the partition (shard-key problems apply: hot keys, changing the partition count).
- Partitions are replicated leader/follower; `acks=all` plus a minimum in-sync replica count makes writes durable at a cost of latency and some availability.
- Consumer groups split partitions among their consumers (parallelism ≤ partitions); separate groups each see every message independently.
- Offset commits mirror queue acks: commit after processing is at-least-once and needs idempotent consumers; watch consumer lag.
- Choose Kafka for high-throughput streams, multiple independent consumers, replay and per-key order; choose a queue for task distribution with per-message retries and DLQs.
