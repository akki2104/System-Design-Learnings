# Revision — Topic 062: Stream Processing

**Format:** Active recall — answer before reading the answer.
**Completed:** 2026-11-29

---

## Q1. Batch or stream: (a) fraud alert within seconds, (b) monthly revenue report?

<details>
<summary>Answer</summary>

(a) Stream — the result is needed in seconds. (b) Batch — hours of delay is fine and it processes a whole collected dataset.

</details>

---

## Q2. Which window fits "trending in the last 10 minutes, refreshed every minute"? How do the other two differ?

<details>
<summary>Answer</summary>

Sliding (10-minute window advancing every minute, overlapping). Tumbling windows are fixed-size with no overlap; session windows are grouped by gaps of inactivity and close after a quiet period.

</details>

---

## Q3. Event time vs processing time; what does a watermark do and what's the tradeoff?

<details>
<summary>Answer</summary>

Event time is when the event happened; processing time is when the system saw it. Late/out-of-order arrival (e.g. a phone uploading after a tunnel) means processing-time bucketing is wrong, so use event time. A watermark is the system's estimate that all events up to time T have arrived; when it passes a window's end, the window closes and emits. Tradeoff: longer lateness allowance = more complete but later; shorter = faster but misses late events.

</details>

---

## Q4. Window ends 12:01:00, lateness 30 s, tweet (event time 12:00:10) arrives 12:02:30. Counted? What would you change?

<details>
<summary>Answer</summary>

Not counted — it arrives 90 s after the window end, beyond the 30 s allowance. Increase the allowance to ≥ 90 s, or send it to a side output for a correction.

</details>

---

## Q5. Size it: 5,000 events/s, 10-minute window, 200,000 distinct hashtags at 60 B each. State vs raw events at 1 KB.

<details>
<summary>Answer</summary>

Raw: 5,000 × 600 = 3,000,000 events × 1 KB = 3 GB. State: 200,000 × 60 B = 12,000,000 B = 12 MB. State grows with distinct keys, not events, so it's ~250× smaller and easily fits in memory. (Check units: 12 MB, not 12 GB.)

</details>

---

## Q6. How does a stateful stream job survive a crash, and what does that not cover?

<details>
<summary>Answer</summary>

State and input offsets are checkpointed together; on failure it restarts from the last checkpoint and replays. This gives exactly-once processing inside the framework; external side effects (DB writes, emails, payments) still need idempotency (056/061).

</details>

---

## 30-Second Elevator Pitch

> Stream processing computes continuously over events as they arrive, instead of batch's later runs. Stateless steps handle one event; stateful steps (counts, joins) keep state and use windows — tumbling, sliding or session — because streams never end. Group by event time, not processing time, and use watermarks to decide when a window closes: longer lateness allowance means more complete but later results. State is checkpointed with input offsets for recovery, and its size scales with distinct keys, not events. Tools: Kafka Streams, Flink, Spark Structured Streaming; Kappa reprocesses by replaying the log.

---

## Weak Areas to Watch

- Evaluate arithmetic carefully and sanity-check units (third slip: 058, 061, 062).
- Explain event time vs processing time with a concrete late-arrival example.
