# Topic 065: CQRS (Command Query Responsibility Segregation)

**Module:** 6 — Messaging, Streaming & Async (taught in the batch of prerequisites for Case Study #3 — Twitter / News Feed)
**Tier:** 🟡 SKIM (documented in full)
**Completed:** 2026-11-29
**Confidence:** 4/5

---

## 1. Why This Topic Exists

Anchor: the Twitter home timeline.

- **Writes:** post a tweet — small, must be correct and durable.
- **Reads:** millions open their timeline — huge, must be fast, wants data already shaped (tweets + author names + counts).

One model serves both badly. A **normalized** model (clean tables, foreign keys) suits correct writes but reads need many joins. A **denormalized** model (pre-joined, duplicated) suits reads but writes must update many copies and can drift.

---

## 2. The Idea

**CQRS: separate models for writing (commands) and reading (queries).**

```
        Command (write)                          Query (read)
   POST /tweet ──► WRITE MODEL                 GET /timeline ──► READ MODEL
                   normalized DB                                  denormalized, query-shaped
                   (source of truth)                              (Redis / Elasticsearch / replica / cache)
                        │                                              ▲
                        └──── events / change stream ──────────────────┘
                              (TweetPosted → updates the read model)
```

- **Command side:** validates and applies changes; optimized for correctness and transactions; holds the business rules.
- **Query side:** a copy of the data **shaped for how it is read**; no business rules.
- **Sync:** the read model is updated from events (063) or a change stream/CDC (066).
- A Redis timeline fed by Kafka tweet events *is* CQRS.

---

## 3. Levels of CQRS

| Level | What it is | Cost |
|---|---|---|
| 1. Same DB, separate code paths | Different classes/queries for reads and writes | Almost free |
| 2. Same DB engine + read replicas | Reads served from replicas (039) | Replication lag |
| 3. Separate stores | Write DB + a different read store (SQL + Elasticsearch/Redis) synced by events | Most power, most complexity, eventual consistency |

Don't jump to level 3 without a reason. Learner's picks: small internal admin tool → level 1 (low load; avoid over-engineering); Twitter timeline → level 3 (skewed read:write ratio, independent scaling, different read shapes: timeline, search, analytics).

---

## 4. Gains and Costs

**Gains:** scale reads and writes independently; read models shaped per use case; the right database per side.

| Cost | Why |
|---|---|
| Eventual consistency | The read model lags the write |
| More moving parts | Two stores, a sync pipeline, lag monitoring |
| Keeping them in sync | Duplicates, ordering, replays (056/061); dual-write risk unless outbox (066) |
| Overkill for simple CRUD | One database is fine for most apps |

**Read-your-own-write fix:** after a user posts, show the tweet to them immediately (client-side) or route that user's next reads to the primary for a few seconds (same trick as 039).

---

## 5. Rebuilding a Read Model

The write side is the source of truth, so a wiped read model (e.g. Redis) loses nothing permanent. But **lazy refill on cache miss is poor for timelines**: rebuilding one timeline means gathering recent tweets from everyone the user follows, and if every key vanishes at once, all users miss together and stampede the DB (Topic 035). Better: **replay the Kafka log** (retention, 060) or run a **throttled backfill** job, prioritizing active users, and let cold users rebuild lazily.

---

## 6. CQRS vs Event Sourcing

- **CQRS:** separate read and write *models*.
- **Event sourcing:** store the *sequence of events* as the source of truth instead of overwriting current state; rebuild state by replaying the events (the events are the log).
- Often paired, but independent. Event sourcing is recognition-level only.

---

## 7. Worked Example: Twitter

```
Write side: tweets table (sharded SQL), authoritative
   │  outbox → Kafka "TweetPosted"
   ▼
Read sides (projections):
   home timeline → Redis per-user list/sorted set (fanout service)
   search        → Elasticsearch index
   analytics     → columnar store / stream job (062)
Query: GET /timeline → one Redis key, no joins.
Staleness: ms to seconds; the author sees their own tweet immediately (read-your-own-write).
```

---

## 8. Decision Box

```
Reads vastly outnumber writes and need a different shape → CQRS (level 2 or 3)
Several read views (timeline, search, analytics)         → separate read models fed by events
Simple CRUD, modest load                                  → single model
Strong read-after-write consistency needed everywhere     → keep reads on the primary
```
**Interview sentence:** "I'd keep tweets in a normalized sharded store as the source of truth and publish events from it. Read models, like per-user timelines in Redis and a search index, are built from those events, so a read is one key lookup. The cost is eventual consistency, handled with read-your-own-write for the author, and I can rebuild any read model by replaying the log."

---

## 9. Common Mistakes

| Mistake | Correction |
|---|---|
| CQRS for a simple CRUD app | Only when reads and writes have clearly different needs |
| Confusing CQRS with event sourcing | Independent ideas, often paired |
| Ignoring read-model staleness | State the lag and the read-your-own-write fix |
| Two separate writes to DB and read store | Dual-write; publish events via the outbox (066) |
| Business logic in the read model | Rules live on the command side |
| Rebuilding a wiped read model by lazy refill alone | Replay the log / throttled backfill; avoid a stampede |

---

## 10. Real Interview Questions

1. "What is CQRS and when would you use it?"
2. "A user posts but doesn't see their post — why, and how do you fix it?"
3. "How do you keep the read model in sync?"
4. "CQRS vs event sourcing?"
5. "How do you rebuild a read model?"

---

## 11. Revision Questions
See `Revision/Revision_065.md`.

## 12. Summary
- CQRS separates the write model (correct, normalized) from the read model (fast, denormalized, query-shaped).
- Levels: separate code → read replicas → separate stores; pick the lightest that works.
- The read model is fed by events/CDC and is eventually consistent; mitigate with read-your-own-write.
- Rebuild read models by replaying the log or a throttled backfill, not only lazy refill.
- Event sourcing is a different, often paired idea: events as the source of truth.
