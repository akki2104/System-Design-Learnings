# Revision — Topic 065: CQRS

**Format:** Active recall — answer before reading the answer.
**Completed:** 2026-11-29

---

## Q1. What does CQRS split, and why does one model struggle to serve both reads and writes?

<details>
<summary>Answer</summary>

It splits the write model (commands) from the read model (queries). Writes want a normalized, correct, transactional model; reads (a timeline with tweets, counts, author names) want a denormalized, pre-shaped model that needs no joins. One model is a compromise for both.

</details>

---

## Q2. A user posts a tweet and refreshes, but it's missing. Why, and what do you do?

<details>
<summary>Answer</summary>

The read side is updated asynchronously (replica lag or the event pipeline feeding the read store), so it lags the write. Fix: read-your-own-write — show the author's tweet immediately from the client, or route that user's reads to the primary for a few seconds.

</details>

---

## Q3. Redis (the read model) is wiped. What now?

<details>
<summary>Answer</summary>

Nothing permanent is lost because the DB is the source of truth. But lazy refill on miss is poor for timelines (each rebuild gathers tweets from all followees, and a full wipe stampedes the DB, Topic 035). Better: replay the Kafka log or run a throttled backfill, prioritizing active users.

</details>

---

## Q4. Which level of CQRS for (a) a small internal admin tool, (b) Twitter's timeline?

<details>
<summary>Answer</summary>

(a) Level 1 — low load; separate stores would be over-engineering. (b) Level 3 — skewed read:write ratio, independent scaling, and several read shapes (timeline, search, analytics) in different stores.

</details>

---

## Q5. CQRS vs event sourcing?

<details>
<summary>Answer</summary>

CQRS: separate read and write models. Event sourcing: store the sequence of events as the source of truth instead of overwriting current state, and rebuild state by replaying the events. Independent, often paired.

</details>

---

## Q6. Name three costs of CQRS.

<details>
<summary>Answer</summary>

Eventual consistency; more moving parts (two stores, a sync pipeline, lag monitoring); keeping them in sync (duplicates, ordering, dual-write risk → outbox); overkill for simple CRUD.

</details>

---

## 30-Second Elevator Pitch

> CQRS uses separate models for writing and reading: a normalized, authoritative write model and a denormalized, query-shaped read model, kept in sync by events or CDC. It lets reads and writes scale independently and lets each read view (timeline in Redis, search in Elasticsearch) use the right store. The cost is eventual consistency, handled with read-your-own-write, plus more moving parts. Pick the lightest level that works, rebuild read models by replaying the log or a throttled backfill, and don't confuse it with event sourcing.

---

## Weak Areas to Watch

- Name the normalized vs denormalized contrast explicitly.
- Rebuilding a wiped read model: replay/backfill, not just lazy refill (stampede, 035).
