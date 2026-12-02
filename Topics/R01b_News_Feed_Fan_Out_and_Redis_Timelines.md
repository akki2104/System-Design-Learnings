# Topic R01b: News Feed Fan-Out & Redis Timelines (extension of R01 Redis)

**Module:** Track R (Tech) — R01 Redis extension, taught just-in-time as the prerequisite for Case Study #3 (Twitter / News Feed)
**Tier:** 🔴 MUST (prerequisite for CS#3; also feeds #4 WhatsApp fan-out, #5 Notification, Facebook News Feed)
**Completed:** 2026-12-02
**Confidence:** 3/5 (first delivery was too dense and jargon-heavy; re-taught one concept at a time in plain words, then checked piece by piece. Understanding is solid on the idea, thinner on the full end-to-end walk-through.)
**Part of R01:** this is NOT the whole of R01. It covers only the timeline slice of §4.8(e) (sorted sets) as it applies to feeds. Counters, Pub/Sub, Streams and the rest of §4.8(c)-(l) are still deferred.

---

## 1. Why This Lesson Exists

Topics 059, 060, 063 and 065 already used a "fanout service" in the Twitter example: it reads `TweetPosted` events from Kafka and does `ZADD` into per-user Redis timelines. Those lessons used it to explain queues, Kafka, event-driven design and CQRS, but never explained **why the design works that way** or **why Redis is the store**. This lesson is that missing "why".

It also removes a confusion: the word **fan-out** has two meanings in this curriculum.

| Meaning | What it is | Where learned |
|---|---|---|
| **Messaging fan-out** | One Kafka event is read by several independent consumer groups (fanout, search-indexer, analytics, notifications) | 059, 060, 063 |
| **Feed fan-out** | Copying a tweet id into every follower's timeline | this lesson |

The fanout *workers* are the place where the two meet: a Kafka consumer group (meaning 1) whose job is feed fan-out (meaning 2).

---

## 2. The Problem in One Picture

Priya follows 3 people: A, B, C. Her home timeline is "the latest tweets from A, B and C, newest first." The question is only **when** we do the work of building it.

### 2.1 Fan-out on read (pull)
Nothing is prepared in advance. When Priya opens the app:
1. Ask A for their latest tweets; then B; then C.
2. Merge, sort by time (descending), show the top 20.

Analogy: visiting three shops every time you want the news. If she follows 500 people, that is 500 shops on **every** app open.

### 2.2 Fan-out on write (push)
The work happens when someone tweets. When A tweets, the system immediately puts the tweet's id into the "mailbox" of **every follower of A**, Priya's included. When Priya opens the app, it just opens her mailbox: one lookup, no merging, no sorting.

Analogy: the newspaper is delivered to your door before you wake up.

### 2.3 Why push is the default
A tweet is written once and read many times. Pull repeats the work on every read; push does it once at write time, so the **frequent action (reading) is the cheap one**.

Numbers for pull: 500 followees x 100,000 timeline loads per second = **50,000,000 lookups per second**. That is not feasible. This is what pushes real systems to precompute.

### 2.4 What push costs (write amplification)
One tweet becomes **one write per follower** (not "once": once per follower).

| Account | Followers | Writes for one tweet | Verdict |
|---|---|---|---|
| Normal user | 200 | 200 | nothing |
| Popular user | 10,000 | 10,000 | fine |
| Celebrity | 50,000,000 | 50,000,000 | broken |

At about 1,000,000 mailbox writes per second (aggregate system capacity), one celebrity tweet takes **50,000,000 / 1,000,000 = 50 seconds** to finish, ties up the fan-out workers, and most of those followers will not open the app today, so most of the work is wasted.

---

## 3. The Hybrid (what real systems do)

**Rule 1, on write.**
- Author is a normal user: push the tweet id into every follower's mailbox.
- Author is a celebrity (for example more than ~1 million followers; the threshold is a tunable number, not a law): push to **nobody**. Just store the tweet in the tweets DB.

**Rule 2, on read.** When Priya opens the app:
1. Read her mailbox (the pushed ids from normal accounts): one fast lookup.
2. She follows maybe 5 celebrities. Fetch their latest tweets directly: **5 lookups (one per celebrity, not per tweet)**. These celebrity "recent tweets" lists are extremely hot, so they are cached and shared by everyone who follows them.
3. Merge the two lists by time, take the top 20, then **hydrate** (fetch full tweets by id from the tweets DB).

**Why the read stays cheap:** full pull touched ~**500** accounts per open; the hybrid touches only the **~5 celebrities** she follows, because the other ~495 are already in her mailbox. Compare against pull, not against push.

**Free saving (optional): skip inactive users.** Do not push into the mailbox of someone who has not opened the app in, say, 30 days; rebuild their mailbox on demand if they return. This cuts write volume at no cost to active users.

---

## 4. The Mailbox: a Redis Sorted Set

Each user's precomputed timeline is a **Redis sorted set** named `timeline:{user_id}`. Think of it as a list of `(tweet_id, time)` pairs that Redis keeps sorted by time.

```
timeline:priya
  tweet_901   10:05
  tweet_877   10:02
  tweet_850   09:58
  tweet_790   09:40
```

Two operations matter:
- **Add (`ZADD`)**: a fan-out worker adds `tweet_id` with its time as the score.
- **Read (`ZREVRANGE`)**: the app reads the top 20 entries, newest first. Redis already holds them sorted, so no sorting is done at read time.

### 4.1 Why only the tweet id, not the tweet text
1. **No duplicate storage.** With 1,000 followers you store 1,000 small ids, not 1,000 copies of the text (storage amplification).
2. **One source of truth.** The tweet text lives once, in the tweets DB. An edit or delete is fixed in one place, not by hunting through 1,000 mailboxes.
3. **Small and fast.** An id is tiny, so reading and caching are cheap.
(Learner's first answer gave only reason 3; reasons 1 and 2 are the ones interviewers listen for.)

### 4.2 Why a sorted set and not a plain list
1. **Ordering is kept by Redis.** Workers may deliver tweets slightly out of order; the sorted set orders them by score anyway.
2. **The add is idempotent.** Kafka is at-least-once (061), so the same `TweetPosted` event can be delivered twice. Adding the same `tweet_id` to a sorted set twice leaves one entry. A plain list would show the tweet twice. Say it as: "the worker's `ZADD` is idempotent."

### 4.3 Why Redis
It is in memory, so reading a mailbox takes about a millisecond. That is the cheap read that push was meant to buy.

### 4.4 Details that matter in an interview
- **Score = creation time in milliseconds, not the raw Snowflake id.** Redis scores are doubles, exact only up to 2^53, but a Snowflake id is 63 bits, so the low bits would be rounded and ordering could break. Use the id's 41-bit millisecond timestamp portion as the score (or the creation time directly); the tweet id stays the member.
- **Cap the mailbox (~800 entries)** with `ZREMRANGEBYRANK` after each add so it does not grow forever; nobody scrolls back that far. Older history is fetched the pull way if ever needed.
- **Pagination ("load more")** by score: `ZREVRANGEBYSCORE timeline:priya (<last_seen_score> -inf LIMIT 0 20`, not by offset (offsets shift as new tweets arrive).
- **Deletes:** filter at read time. During hydration, a tweet id whose tweet no longer exists (or is hidden) is dropped, so a deleted tweet disappears without rewriting every follower's mailbox.
- **It is a rebuildable cache, not the source of truth.** The source of truth is the tweets DB plus the follow graph. If a Redis node dies, rebuild a mailbox by pull-merging the followees' recent tweets.
- **Ids only, then hydrate:** after reading 20 ids, fetch the 20 tweets in one batch from the tweets DB (or its cache).

### 4.5 Sizing drill (use the unit ladder: KB 10^3, MB 10^6, GB 10^9, TB 10^12)
800 entries x ~50 bytes ≈ 40,000 B = **40 KB per user**. 40 KB x 10^8 users = 4 x 10^12 B = **~4 TB**. That is far too big for one machine, so run **Redis Cluster sharded by `user_id`** (hash slots, 041/042). The trigger is the dataset size here (and QPS), consistent with R01.

---

## 5. The Layers (this answers "why Redis when we studied Kafka?")

| Job | Tool | Plain meaning |
|---|---|---|
| Reliably carry "a tweet was posted" to the workers | **Kafka** (060), fed by the **outbox** (066) | the delivery truck |
| For each follower, copy the tweet id into their timeline | **Fan-out workers** (a Kafka consumer group, idempotent per 056/061) | the delivery people |
| Store each user's finished timeline for instant reads | **Redis sorted set** | the mailbox |

Kafka moves the event; Redis holds the result. They do not compete; they are different layers.

---

## 6. End-to-End Flow (Alice, a normal user, has 3 followers: Priya, Ravi, Meena)

1. Alice taps Post. The Tweet Service writes the tweet to the **tweets DB** and an event row to the **outbox** in one transaction (066).
2. The relay publishes `TweetPosted` to **Kafka**.
3. A **fan-out worker** consumes it. It **looks up Alice's followers** from the follow graph (Priya, Ravi, Meena) and checks **"is Alice a celebrity?"** She is not, so it pushes.
4. For each follower the worker does `ZADD timeline:{follower} <ms score> <tweet_id>` (idempotent), then trims to ~800.
5. Priya opens the app. The app does `ZREVRANGE timeline:priya 0 19` to read the top 20 ids, merges in her celebrities' recent tweets, and **hydrates** the tweets from the tweets DB.

(Learner's walk-through got DB -> Kafka -> worker `ZADD` -> hydrate right, but missed the follower lookup, the celebrity check, writing to all three followers, and the read of the top 20 ids before hydrating.)

---

## 7. Decision Box

```
Feed read is the hot path, writes are comparatively rare        → fan-out on WRITE (precompute)
Author has a huge follower count (celebrity)                    → do NOT push; merge at READ time
Follower inactive for a long time                               → skip the push, rebuild on demand
Precomputed per-user ordered list, fast read, idempotent add    → Redis sorted set (ZADD / ZREVRANGE)
Store in the timeline                                           → tweet ids only; hydrate from the tweets DB
Reliable delivery of the "posted" event to the workers          → Kafka + outbox, idempotent consumers
Score for ordering                                              → millisecond timestamp, never the raw 63-bit Snowflake id
Timeline is lost                                                → rebuild from tweets DB + follow graph (it is a cache)
```
**When NOT to use fan-out on write:** very high follower fan-out per author, or a product where most users rarely read (the writes are wasted); then use pull or the hybrid.

**Interview sentence:** "I'd precompute timelines: when a normal user tweets, a Kafka consumer group fans the tweet id out into each follower's Redis sorted set (idempotent `ZADD`, capped around 800). For celebrities I'd skip the push and merge their recent tweets at read time, so write amplification stays bounded, and I'd skip inactive users. Reads are one mailbox lookup plus a few celebrity lookups, then hydrate by id."

---

## 8. Common Mistakes

| Mistake | Correction |
|---|---|
| Treating "fan-out" as one thing | Messaging fan-out (Kafka groups) vs feed fan-out (copy id to followers) |
| Storing full tweet text in every mailbox | Ids only; one copy of the text in the tweets DB |
| Saying push is "once" | Once per follower; that cost is write amplification |
| Pushing celebrity tweets to everyone | 50M writes at ~1M/s is ~50 s for one tweet; merge at read time |
| Justifying the hybrid by comparing against push | Compare the read cost against full pull: ~5 lookups instead of ~500 |
| Counting lookups per tweet | The cost is per account fetched (one lookup per celebrity) |
| Raw Snowflake id as the ZSET score | Scores are doubles (exact to 2^53); use the ms timestamp |
| Offset pagination on a moving feed | Paginate by score |
| Treating the Redis timeline as the source of truth | It is a rebuildable cache; the tweets DB and follow graph are the truth |
| Forgetting the follow-graph lookup and celebrity check in the worker | Both happen before the push |

---

## 9. Real Interview Questions

1. "Design a news feed / Twitter home timeline. Fan-out on read or on write?"
2. "How do you handle a celebrity with 50 million followers?"
3. "What do you store in each user's timeline, and in what data structure?"
4. "A tweet is deleted; what happens to the timelines that contain it?"
5. "How much memory do the timelines need?"
6. "A Redis node holding timelines dies; what do you do?"

---

## 10. Not Taught Yet (deferred, in R01 §4.8)
- **Counters** (likes/retweets: `INCR`, write-behind flush, sub-counters for hot keys).
- **Pub/Sub** (at-most-once; fine for a "new tweet" UI nudge, not for the delivery pipeline).
- Streams, queues, presence, geospatial, and the rest of §4.8(c)-(l). These will be taught inside the case study when the design needs them.

## 11. Revision Questions
See `Revision/Revision_R01b.md`.

## 12. Summary
- Fan-out on read builds the timeline when the user opens the app (cost: ~500 lookups per open); fan-out on write builds it when someone tweets (cost: one write per follower). Push is the default because reads dominate.
- Write amplification breaks for celebrities (50M writes ≈ 50 s), so use the hybrid: push for normal accounts, merge celebrities at read time (~5 lookups), and skip inactive users.
- The mailbox is a Redis sorted set `timeline:{uid}` of tweet ids scored by ms timestamp; the add is idempotent, ordering is free, capped ~800, then hydrated from the tweets DB.
- Kafka carries the event, the fan-out workers copy the id, Redis stores the result: three layers, not competitors. Sizing: ~40 KB per user x 10^8 ≈ 4 TB, so Redis Cluster by user_id.
