# Topic 066: Change Data Capture (CDC) & the Outbox Pattern

**Module:** 6 — Messaging, Streaming & Async (taught in the batch of prerequisites for Case Study #3 — Twitter / News Feed)
**Tier:** 🟡 SKIM (documented in full)
**Completed:** 2026-11-29
**Confidence:** 4/5

---

## 1. Why This Topic Exists

The Tweet Service must save a tweet **and** announce `TweetPosted`:

```
1. INSERT tweet into DB      ✓
2. publish event to Kafka    ✗ crash / Kafka down
```
The tweet exists but nobody hears about it; Fanout and Search never see it. Reverse the order and you may publish an event for a tweet that was never saved. This is the **dual-write problem** (061): the DB and the broker are two systems with no shared transaction. Try/catch with retries doesn't fix it: if the process crashes between the steps, the retry code dies with it and nothing remembers the publish was owed.

**Key trick:** make it **one write to one system**, and let a separate process move the event on afterwards. The DB is already transactional.

---

## 2. Outbox Pattern

```
BEGIN TRANSACTION
  INSERT INTO tweets (...)                      ← business data
  INSERT INTO outbox (event_id, type, payload)  ← the event, as a row
COMMIT                                          ← both succeed or both fail

        ┌── separate RELAY process ──┐
outbox table ──► reads new rows ──► publishes to Kafka ──► marks row sent / deletes it
```

- The tweet and its event are saved in **one local transaction**: both exist or neither does.
- A **relay** publishes outbox rows afterwards.
- If the relay crashes after publishing but before marking the row sent, it republishes on restart → **at-least-once** delivery → **consumers must be idempotent**, deduping on **event_id** (not the correlation ID — that is for tracing, 063).
- Result: no lost events; duplicates absorbed → effectively-once (061).

---

## 3. How the Relay Gets the Rows

- **Polling:** `SELECT ... FROM outbox WHERE sent = false ORDER BY id` every few hundred ms. Simple, works on any DB; adds load and latency; ordering needs care.
- **CDC (log-based):** read the database's own transaction log (WAL/binlog, Topic 038).

---

## 4. Change Data Capture (CDC)

CDC captures every change (insert/update/delete) made to a database and streams it out as events, usually by reading the write-ahead log.

```
DB (writes go to WAL/binlog) ──► CDC tool (e.g. Debezium) reads the log ──► Kafka topic of change events
```
- The DB already writes every change to the log for durability/replication (038/039); a CDC tool reads it like a replica would → **almost no extra load**, no table queries, and events arrive in **commit order**, event-driven rather than polled.
- Tool: **Debezium** is the common one; cloud-managed options exist.

**Two jobs:**
1. As the **outbox relay**: read the outbox table's inserts from the log and publish them.
2. **Standalone:** stream any table's changes so other systems stay in sync **without the app publishing anything**: search index, cache invalidation/refresh, data warehouse, CQRS read models (065).

---

## 5. Outbox vs Raw Table CDC

| | Outbox | CDC straight off tables |
|---|---|---|
| Event shape | You design it (clean `TweetPosted`) | Raw row before/after |
| App involvement | App writes the outbox row | None, transparent |
| Coupling | Events decoupled from table schema | Consumers see your schema; a column change can break them |
| Use | Clean domain events between services | Replicating data to search/cache/warehouse |

Best practice: **outbox for domain events + CDC (Debezium) as the relay.**

---

## 6. Cache and Search Sync (pays off Module 3 and 065)

Instead of the app writing the DB, the cache and the search index (three dual-writes, each can fail), the app writes **only the DB**. CDC streams the change; consumers refresh the cache and the index. One source of truth, derived copies updated from its log.

---

## 7. Worked Example and Failure Behavior

```
POST /tweet → one transaction: tweets row + outbox row (TweetPosted, event_id = tweet_id)
Debezium tails the WAL → publishes the outbox row to Kafka "tweets" (key = author_id)
Consumers (idempotent on event_id): Fanout, Search, Notifications, Analytics

Relay crashes mid-publish: it republishes some rows on restart → consumers dedupe on event_id.
Kafka down for an hour: tweets still succeed; outbox rows PILE UP in the DB; followers' feeds are stale
  meanwhile; when Kafka returns the relay DRAINS THE BACKLOG (possibly a burst). Monitor outbox size and relay lag.
```

---

## 8. Decision Box

```
Update DB AND publish an event reliably         → outbox (+ relay)
Relay, low volume / simple                       → polling
Relay, high volume / low latency                 → CDC (Debezium reading the WAL)
Sync search/cache/warehouse from a source DB     → CDC
Clean domain events decoupled from schema        → outbox, not raw table CDC
Consumers of these events                        → must be idempotent
```
**Interview sentence:** "To avoid the dual-write problem I'd use the outbox pattern: the tweet and an outbox row are written in one DB transaction, and a CDC tool like Debezium reads the log and publishes the outbox rows to Kafka. Delivery is at-least-once, so consumers dedupe on event ID."

---

## 9. Common Mistakes

| Mistake | Correction |
|---|---|
| "Write DB then publish, with retries" | A crash between them still loses the event; use the outbox |
| Publishing first, then saving | May publish an event for data never saved |
| Assuming the outbox gives exactly-once | At-least-once; consumers must be idempotent |
| Deduping on the correlation ID | Dedupe on event ID; correlation ID is for tracing |
| Outbox table growing forever | Delete/archive sent rows |
| Ignoring relay ordering | Order by outbox sequence; key by entity (060) |
| Raw table CDC leaking the schema to other services | Outbox with a designed event shape |
| Assuming CDC adds polling-like load | Log reading is cheap and doesn't query tables |
| "Everything is normal when Kafka returns" | Name the mechanism: backlog in the outbox, drained by the relay |

---

## 10. Real Interview Questions

1. "How do you update the DB and publish an event atomically?"
2. "What is the outbox pattern and what guarantee does it give?"
3. "What is CDC and how does it work?"
4. "How would you keep a search index in sync with the primary DB?"
5. "What happens if the broker is down?"

---

## 11. Revision Questions
See `Revision/Revision_066.md`.

## 12. Summary
- Dual write (DB + broker) can't be atomic; the outbox pattern turns it into one transactional DB write plus a relay.
- The relay (polling or CDC) publishes outbox rows at-least-once; consumers dedupe on event ID → effectively-once.
- CDC reads the DB's WAL/binlog: cheap, commit-ordered, and also usable standalone to sync search, cache, warehouses and read models.
- Outbox gives clean domain events; raw table CDC exposes the schema.
- Broker outage = outbox backlog, drained on recovery; monitor outbox size and relay lag.
