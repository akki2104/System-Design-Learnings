# Revision — R01b: News Feed Fan-Out & Redis Timelines

**Format:** Active recall — answer before reading the answer.
**Completed:** 2026-12-02
**Full lesson:** [`Topics/R01b_News_Feed_Fan_Out_and_Redis_Timelines.md`](../Topics/R01b_News_Feed_Fan_Out_and_Redis_Timelines.md)

---

## Q1. Priya follows 500 people. What happens on every app open with fan-out on read, and what happens at tweet time with fan-out on write?

<details>
<summary>Answer</summary>

Read (pull): fetch the latest tweets of all 500 people, merge, sort by time descending, show the top 20; this repeats on every open. Write (push): when someone tweets, their tweet id is copied into every follower's mailbox at that moment, so reading is one lookup with no merge or sort. Push is the default because reads far outnumber writes.

</details>

---

## Q2. What is write amplification here? Give the numbers for a normal user and a celebrity.

<details>
<summary>Answer</summary>

One tweet becomes one write per follower. 200 followers = 200 writes (nothing); 50,000,000 followers = 50,000,000 writes, about 50 seconds at ~1M writes/s, and most of those followers will not open the app, so the work is wasted.

</details>

---

## Q3. Describe the hybrid design: the rule on write and the rule on read.

<details>
<summary>Answer</summary>

Write: normal authors are pushed into every follower's mailbox; celebrity authors (over a threshold like ~1M followers) are pushed to nobody. Read: read the mailbox, fetch recent tweets from the few celebrities the user follows (about 5 lookups), merge by time, take the top 20, hydrate. Inactive users can be skipped on push and rebuilt on demand.

</details>

---

## Q4. Why is the hybrid read cheap? Compare against the right baseline.

<details>
<summary>Answer</summary>

Against full pull: pull touches ~500 accounts on every open; the hybrid touches only the ~5 celebrities, because the other ~495 are already in the mailbox. Cost is per account fetched (one lookup per celebrity), not per tweet.

</details>

---

## Q5. What does the mailbox store, and why ids only? Give two reasons beyond speed.

<details>
<summary>Answer</summary>

Tweet ids. (1) No duplicate storage: 1,000 followers = 1,000 small ids, not 1,000 copies of the text. (2) One source of truth: edits/deletes are fixed once in the tweets DB, not in every mailbox. Also small and fast.

</details>

---

## Q6. Why a Redis sorted set rather than a plain list? Name two reasons.

<details>
<summary>Answer</summary>

Redis keeps it ordered by score (timestamp), even if workers deliver out of order, so no sorting at read time. And `ZADD` of the same member twice leaves one entry, so a duplicate Kafka delivery is harmless: the add is idempotent. A plain list would show the tweet twice.

</details>

---

## Q7. Which two operations do you use, and what is the score?

<details>
<summary>Answer</summary>

`ZADD timeline:{uid} <score> <tweet_id>` to add, and `ZREVRANGE timeline:{uid} 0 19` to read the top 20 newest. Score = creation time in milliseconds (not the raw 63-bit Snowflake id, because scores are doubles exact only to 2^53).

</details>

---

## Q8. Walk through Alice (normal user, 3 followers) posting a tweet until Priya sees it. Name every component.

<details>
<summary>Answer</summary>

Tweet Service writes tweet + outbox row in one transaction -> relay publishes `TweetPosted` to Kafka -> fan-out worker consumes, looks up Alice's followers (Priya, Ravi, Meena), checks she is not a celebrity -> `ZADD` into each follower's `timeline:{id}` (idempotent, trim to ~800) -> Priya opens the app: `ZREVRANGE` top 20 ids, merge celebrity tweets, hydrate from the tweets DB.

</details>

---

## Q9. Kafka and Redis both appear in the design. What does each do, and why aren't they competing?

<details>
<summary>Answer</summary>

Kafka reliably carries the "tweet posted" event to the fan-out workers (the delivery truck); Redis stores each user's finished timeline for instant reads (the mailbox); the workers in between copy the id. Different layers with different jobs.

</details>

---

## Q10. Size the timelines: 800 entries/user, ~50 B each, 10^8 users. What follows?

<details>
<summary>Answer</summary>

800 x 50 B = 40 KB per user; 40 KB x 10^8 = 4 x 10^12 B = ~4 TB. Too big for one node, so Redis Cluster sharded by user_id.

</details>

---

## Q11. A tweet is deleted, and a Redis node holding timelines dies. What do you do in each case?

<details>
<summary>Answer</summary>

Deleted tweet: filter at hydration (the id has no tweet or is hidden, so drop it); do not rewrite every follower's mailbox. Dead node: the timeline is a rebuildable cache; rebuild a mailbox by pull-merging the followees' recent tweets from the tweets DB and follow graph.

</details>

---

## Q12. Two meanings of "fan-out" in this curriculum?

<details>
<summary>Answer</summary>

Messaging fan-out: one Kafka event consumed by several independent consumer groups (fanout, search, analytics, notifications). Feed fan-out: copying a tweet id into every follower's timeline. The fan-out workers are a consumer group (meaning 1) doing feed fan-out (meaning 2).

</details>
