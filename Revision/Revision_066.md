# Revision — Topic 066: CDC & Outbox Pattern

**Format:** Active recall — answer before reading the answer.
**Completed:** 2026-11-29

---

## Q1. The service saves the tweet, then publishes to Kafka, and crashes between. What's lost, and why doesn't try/catch with retry fix it?

<details>
<summary>Answer</summary>

The event is lost: the tweet exists but followers never see it (dual-write problem). A crash kills the process, so the retry code never runs and nothing remembers a publish was owed after restart.

</details>

---

## Q2. Explain the outbox pattern. What guarantee does it give and what must consumers do?

<details>
<summary>Answer</summary>

In one DB transaction write the business row and an outbox row (the event); both succeed or neither. A relay publishes outbox rows to the broker afterwards, retrying until sent. Guarantee: at-least-once delivery (no lost events, possible duplicates). Consumers must be idempotent, deduping on the event ID (not the correlation ID), giving effectively-once.

</details>

---

## Q3. What is CDC, where does it read from, and why is it cheaper than polling?

<details>
<summary>Answer</summary>

Change Data Capture streams every insert/update/delete as events by reading the database's write-ahead log (WAL/binlog), like a replica would. It doesn't query the tables, is event-driven rather than interval-based, and delivers changes in commit order.

</details>

---

## Q4. Two uses of CDC beyond the outbox relay, and why does the app not change?

<details>
<summary>Answer</summary>

Keep a search index in sync; invalidate/refresh a cache (also warehouse feeds, CQRS read models). The changes are read from the DB's log, so the app only writes to the DB and publishes nothing itself.

</details>

---

## Q5. The relay publishes a row and crashes before marking it sent. What happens on restart? What if Kafka is down for an hour?

<details>
<summary>Answer</summary>

On restart it republishes the unsent row; idempotent consumers dedupe on event_id. During a Kafka outage tweets still succeed, outbox rows pile up in the DB, feeds are stale, and when Kafka returns the relay drains the backlog (maybe a burst). Monitor outbox size and relay lag.

</details>

---

## Q6. Outbox vs raw table CDC — when each?

<details>
<summary>Answer</summary>

Outbox for clean, designed domain events between services (decoupled from table schema). Raw table CDC for replicating data to search/cache/warehouse, accepting that consumers see the schema. Common combo: outbox + CDC (Debezium) as the relay.

</details>

---

## 30-Second Elevator Pitch

> Updating a DB and publishing an event can't be atomic because they're two systems. The outbox pattern writes the business row and an event row in one DB transaction, and a relay (polling, or CDC reading the WAL via Debezium) publishes the event afterwards. Delivery is at-least-once, so consumers dedupe on the event ID, giving effectively-once. CDC also keeps search indexes, caches and warehouses in sync without the app publishing anything. If the broker is down, outbox rows accumulate and are drained on recovery.

---

## Weak Areas to Watch

- Dedupe on event ID, not correlation ID (repeat of the 063 slip).
- Name the outage mechanism: outbox backlog drained by the relay.
