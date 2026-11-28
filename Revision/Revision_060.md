# Revision — Topic 060: Log-Based Streaming (Kafka)

**Format:** Active recall — answer before reading the answer.
**Completed:** 2026-11-28

---

## Q1. Why can Kafka replay old messages when RabbitMQ can't? What does each consumer hold?

<details>
<summary>Answer</summary>

Kafka keeps messages in an append-only log for a retention period, and reading doesn't delete them. Each consumer holds its own offset (a bookmark into the log); replay means moving that offset back. RabbitMQ deletes a message once it is acknowledged, so there is nothing to go back to.

</details>

---

## Q2. A topic has 6 partitions and a consumer group has 10 consumers. How many do work? What if a second group subscribes?

<details>
<summary>Answer</summary>

Six are active and four are idle, because each partition is read by exactly one consumer in a group (parallelism is capped by the partition count). A second group is independent: it receives every message with its own offsets, and its consumers split the six partitions among themselves.

</details>

---

## Q3. You need every event for one user processed in order. What is the key, and what is the limit of the guarantee?

<details>
<summary>Answer</summary>

Use `user_id` as the key, so all of a user's events hash to the same partition and stay in order. The guarantee holds only within a partition — there is no global order across the topic.

</details>

---

## Q4. A producer uses acks=1; the leader acknowledges and dies before followers copy the message. What happens, what prevents it, and what does it cost?

<details>
<summary>Answer</summary>

The message is lost: the newly promoted leader never received it, though the producer thinks it succeeded. `acks=all` with a minimum in-sync-replica count (e.g. 2) prevents it. The cost is higher write latency, and reduced availability — if too few replicas are in sync, writes are refused.

</details>

---

## Q5. Storage for 5 MB/s, 7-day retention, replication factor 3?

<details>
<summary>Answer</summary>

5 MB/s × 86,400 s × 7 days × 3 = 9,072,000 MB ≈ 9 TB. In practice provision more (disks are kept well below full), roughly 13–15 TB.

</details>

---

## Q6. What does a consumer commit, and how does when it commits decide the delivery guarantee?

<details>
<summary>Answer</summary>

It commits its offset (how far it has read). Commit after processing: a crash re-reads from the last commit, giving at-least-once (duplicates possible, so consumers must be idempotent). Commit before processing: a crash can skip messages — at-most-once.

</details>

---

## 30-Second Elevator Pitch

> Kafka is an append-only, retained log rather than a queue: messages get offsets, reading doesn't delete, and each consumer keeps its own offset, so any consumer group can read independently and replay. Topics are split into partitions; order exists only within a partition and the key (a shard key) picks the partition, with hot-key and partition-count caveats from Topics 042–043. Partitions are replicated leader/follower; acks=all plus a minimum in-sync replica count makes writes durable at the cost of latency and some availability. Within a consumer group each partition goes to one consumer, so parallelism is capped by partitions, while separate groups each see everything. Offset commits mirror queue acks — commit after processing is at-least-once and needs idempotent consumers. Choose Kafka for high-throughput streams, multiple readers, replay and per-key ordering; choose a queue for task distribution with per-message retries and dead-letter handling.

---

## Weak Areas to Watch

- Name the replay mechanism precisely: retention plus a per-consumer offset (the Q1 answer said only "Kafka stores logs").
