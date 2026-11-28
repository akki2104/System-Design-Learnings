# Topic 062: Stream Processing

**Module:** 6 — Messaging, Streaming & Async (taught in the batch of prerequisites for Case Study #3 — Twitter / News Feed)
**Tier:** 🟡 SKIM (documented in full)
**Completed:** 2026-11-29
**Confidence:** 4/5

---

## 1. Why This Topic Exists

A Kafka log (060) holds events, and simple consumers react to each one. Some questions, though, are about **many events over time**: "what are the top hashtags in the last 10 minutes?" No single tweet answers that; you must compute continuously over a flowing stream.

- **Batch processing:** collect data, process it later (a nightly job over yesterday's data). Results arrive hours late.
- **Stream processing:** process events **continuously as they arrive**; results in seconds.

---

## 2. What a Stream Processor Does

Reads events from a log like Kafka, then transforms, filters, aggregates or joins them, and writes results to another topic, a database, or a dashboard.

- **Stateless** operations look at one event at a time (filter, map, extract hashtags).
- **Stateful** operations remember things across events (counts, sums, joins, "seen this user recently"). That memory is the **state**.

---

## 3. Windows

A stream never ends, so "count everything" never finishes. You count within **windows**:

```
TUMBLING  fixed size, no overlap          [0-1m][1-2m][2-3m]        "tweets per minute"
SLIDING   fixed size, overlapping         10-min window every 1 min "trending in last 10 min, refreshed each minute"
SESSION   grouped by gaps of inactivity   closes after e.g. 30 min quiet   "one user's visit"
```

---

## 4. Event Time vs Processing Time

You tweet at **12:00:10** from a train; a tunnel blocks the upload; the server receives it at **12:02:30**.

- **Event time = 12:00:10** — when it actually happened.
- **Processing time = 12:02:30** — when the system first saw it.

Bucketing by processing time puts the tweet in the wrong minute. Bucketing by **event time** is correct, but then events arrive **late and out of order**, and the system must decide when a window is *done*.

### Watermarks
A **watermark** is the system's moving guess: "everything with event time up to T has probably arrived" (roughly: newest event time seen minus an allowed lateness). When the watermark passes a window's end, the window closes and its result is emitted. Events later than that are dropped or sent to a **side output** for correction.

**Tradeoff:** a longer lateness allowance gives more complete results but later output; a shorter one gives faster output but misses late events.

Worked check: window ends 12:01:00, allowed lateness 30 s, tweet arrives 12:02:30 → 90 s after the window end → **dropped** (or side-channelled). To count it, allow ≥ 90 s of lateness.

---

## 5. State and Fault Tolerance

State lives in the processor's memory or local disk. To survive a crash it is **checkpointed**: state and input offsets are saved together, so on failure the job restarts from the last checkpoint and replays from there. This gives exactly-once *processing inside the framework* (061); external side effects still need idempotency.

---

## 6. Tools (recognition only)

- **Kafka Streams:** a library inside your app, no separate cluster.
- **Apache Flink:** true streaming; strong state and event-time handling.
- **Spark Structured Streaming:** processes in tiny batches.

**Lambda architecture:** a batch layer and a stream layer side by side. **Kappa:** streaming only; reprocess by **replaying the log** (possible thanks to Kafka retention, 060).

---

## 7. Worked Example and Sizing: Trending Hashtags

```
tweets topic → extract hashtags (stateless) → key by hashtag →
count in a 10-min sliding window, every 1 min (stateful) → top-K → Redis sorted set → UI reads it
Lateness allowance: 30 s via the watermark.

State is per DISTINCT KEY, not per event.
  5,000 events/s × 600 s = 3,000,000 events × 1 KB = 3 GB of raw events
  200,000 distinct hashtags × 60 B = 12,000,000 B = 12 MB of counts   (~250× smaller)
```
(Lesson example used 100,000 hashtags → 6 MB. Learner's numbers: 200,000 → 12 MB; their first attempt had a dropped zero and 12 GB — a unit slip.)

---

## 8. Decision Box

```
Results needed in seconds over a continuous stream (fraud, trends, live metrics) → stream processing
Hourly/daily reports are fine                                                    → batch
React to each event, no windows or joins                                         → a plain consumer
Windows, joins, aggregates across events                                         → a stream framework
```
**Interview sentence:** "Trending is a stream job: tweets from Kafka, extract hashtags, key by hashtag, count in a sliding 10-minute window refreshed each minute using event time with a 30-second watermark, and write top-K to a Redis sorted set. State is per distinct hashtag, so it's megabytes, and it's checkpointed for recovery."

---

## 9. Common Mistakes

| Mistake | Correction |
|---|---|
| Mixing up event time and processing time | Group by event time; handle lateness with watermarks |
| Ignoring late data | Decide the allowed lateness and what happens beyond it |
| Unbounded state | Use windows/expiry so state doesn't grow forever |
| Stream framework for a simple per-event job | A plain consumer is simpler |
| Assuming exactly-once covers external effects | Only inside the framework; outside needs idempotency |
| Dropping zeros / wrong units in sizing | Check that the unit is plausible (12 MB, not 12 GB) |

---

## 10. Real Interview Questions

1. "How would you compute trending hashtags?"
2. "Event time vs processing time — why does it matter?"
3. "What is a watermark, and what's the tradeoff?"
4. "Tumbling vs sliding vs session windows?"
5. "How does a stream job recover from a crash?"

---

## 11. Revision Questions
See `Revision/Revision_062.md`.

## 12. Summary
- Stream processing computes continuously over events as they arrive; batch computes later over collected data.
- Stateless ops handle one event; stateful ops (counts, joins) keep state across events and need windows because streams are unbounded.
- Windows: tumbling (fixed, no overlap), sliding (fixed, overlapping), session (gap-based).
- Use event time for correctness; watermarks decide when a window closes; longer lateness = more complete but later.
- State is checkpointed with offsets for recovery; state size scales with distinct keys, not event count.
- Tools: Kafka Streams, Flink, Spark Structured Streaming; Lambda (batch + stream) vs Kappa (stream + replay).
