# Interview Mistakes Log

Running log of every mistake made during lessons, mastery checks, and mock interviews.
Recurring mistakes (count ≥ 2) are flagged as persistent weak areas.

Format:
```
### YYYY-MM-DD — [Topic NNN: Title]
- Mistake: <what was said/done>
- Why it's wrong: <...>
- Correct understanding: <...>
- How to remember: <mnemonic or hook>
- Recurs? <count>
```

---

### 2026-11-29 — [Topic 096: Unit conversion in sizing (10^14 B = 100 TB, not 10 TB)]
- Mistake: Computed 50×10^6 × 2×10^6 B = 10^14 B correctly, then converted it to "10 TB"; the yearly figure was "3650" with no unit.
- Why it's wrong: 10^12 B = 1 TB, so 10^14 B = 100 TB/day and ~36.5 PB/year; a 10× unit slip changes the storage plan. The "what does it mean" half also missed lifecycle tiering for old data.
- Correct understanding: Use the unit ladder KB 10^3, MB 10^6, GB 10^9, TB 10^12, PB 10^15; always attach a unit; finish with the design implication.
- How to remember: "Count the zeros, check the unit, name the tier."
- Recurs? 4 — **PERSISTENT** (058 Q2, 061 Q5, 062 Q4, 096 Q5). Steps were written out this time (progress); failure was the unit conversion.

---

### 2026-11-29 — [Topic 096: Pre-signed URL safety/benefit stated incompletely]
- Mistake: Gave safety as only "the server checks authn/authz first" and did not say what the pattern saves.
- Why it's wrong: It saves server bandwidth/CPU (servers never carry bytes), and the URL is signed for one key, operation and expiry so the client can't alter or reuse it and holds no credentials.
- Correct understanding: Auth check + scoped, expiring signature; benefit = bytes bypass your servers.
- How to remember: "Authorize first, scope the signature, skip the proxy."
- Recurs? 1

---

### 2026-11-29 — [Topic 066: Correlation ID named for deduplication (repeat of 063)]
- Mistake: Said consumers dedupe "with the correlation ID or event ID".
- Why it's wrong: Dedup uses the event/message ID; the correlation ID follows a request across services for tracing (Topic 063 mistake, repeated).
- Correct understanding: Dedup = event ID; trace = correlation ID.
- How to remember: "Dedup stops doubles; correlation follows the trail."
- Recurs? 2 — **PERSISTENT** (063, 066).

---

### 2026-11-29 — [Topic 066: Broker outage answered without the mechanism]
- Mistake: Said everything behaves normally once Kafka returns, without naming what happens meanwhile.
- Why it's wrong: The point is that outbox rows pile up in the DB, feeds are stale during the outage, and the relay drains the backlog (possibly a burst) on recovery; outbox size and relay lag must be monitored.
- Correct understanding: Name the buffer, the staleness window, and the catch-up.
- How to remember: "Outage = backlog in the outbox, drained on return."
- Recurs? 1

---

### 2026-11-29 — [Topic 065: Rebuilding a wiped read model]
- Mistake: Said a wiped Redis timeline store would simply refill from the DB on cache misses.
- Why it's wrong: Rebuilding a timeline means gathering tweets from all followees; a full wipe makes every user miss at once and stampedes the DB (Topic 035).
- Correct understanding: Replay the Kafka log or run a throttled backfill, prioritizing active users; lazy refill for the rest.
- How to remember: "Wipe = everyone misses at once; replay, don't stampede."
- Recurs? 1 (links to stampede, 035)

---

### 2026-11-29 — [Topic 063: Dedup ID used for tracing]
- Mistake: For "hard to trace the flow" the fix given was the dedup ID.
- Why it's wrong: A dedup ID stops duplicate processing; tracing across services needs a correlation ID passed through every event plus distributed tracing.
- Correct understanding: Dedupe = dedup/event ID; trace = correlation ID.
- How to remember: "Dedup stops doubles; correlation follows the trail."
- Recurs? 1

---

### 2026-11-29 — [Topic 063: Choice stated without justification]
- Mistake: Chose choreography for a four-step checkout, naming only a weakness, without saying why it fits or who owns failure handling (payment OK, inventory fails → refund).
- Why it's wrong: Interviewers grade the reasoning; for money flows orchestration/Saga is usually expected because compensation needs an owner.
- Correct understanding: Pick, give the reason tied to the requirements, then name the weakness.
- How to remember: "Which, why, and who owns failure?"
- Recurs? 1

---

### 2026-11-29 — [Topic 063: Command defined by its side effect]
- Mistake: Called SendWelcomeEmail a command because "no one needs to react".
- Why it's wrong: A command is defined by being imperative and addressed to one service that is expected to act; not needing other reactions is a consequence.
- Correct understanding: Event = past-tense fact; command = imperative request to a specific receiver.
- How to remember: "Events say what happened; commands say what to do."
- Recurs? 1

---

### 2026-11-29 — [Topic 062: Sizing arithmetic — dropped zero and wrong unit]
- Mistake: Computed 5000×10×60 as 300,000 (should be 3,000,000) and 200,000×60 B as 12 GB (should be 12 MB).
- Why it's wrong: A missing zero and a 1,000× unit slip change the conclusion; 12 GB vs 12 MB decides whether state fits in memory trivially.
- Correct understanding: Write the number of zeros explicitly (5,000 × 600 = 3×10^6), then sanity-check the unit (10^6 B = MB).
- How to remember: "Count the zeros, check the unit."
- Recurs? 3 — **PERSISTENT** arithmetic care (058 Q2 unevaluated, 061 Q5 unevaluated, 062 Q4 slips).

---

### 2026-11-29 — [Topic 062: Event time vs processing time needed a concrete example]
- Mistake: Gave the definitions but said "I didn't get that" and left the watermark unanswered.
- Why it matters: The concept only clicks with a late-arrival example (phone in a tunnel); mentor explained too abstractly.
- Correct understanding: Event time = when it happened; processing time = when seen; the watermark decides when a window is done; lateness allowance trades completeness for latency.
- How to remember: "Tunnel tweet: happened 12:00, seen 12:02."
- Recurs? 1 (resolved in-session; re-check answered correctly)

---

### 2026-11-28 — [Topic 061 (and 058): Estimation arithmetic left unevaluated]
- Mistake: Answered a sizing question with an unfinished expression (`2000 * 24 * 3600 * 50`) instead of the number; the same happened in Topic 058 Q2 (`30000/400` with no result).
- Why it's wrong: A back-of-envelope estimate isn't an answer until the arithmetic is finished and the implication is stated (8.64 GB, which fits in one Redis node). The ones that matter in an interview are exactly these.
- Correct understanding: Finish the multiplication, round, give the unit, then say what it means for the design.
- How to remember: "Evaluate it, then say what it means."
- Recurs? 2 — **PERSISTENT** (058 Q2, 061 Q5).

---

### 2026-11-28 — [Topic 061: Delivery Guarantees — notifications]
- Mistake: Chose at-most-once for push notifications ("fire and forget") without saying which kind of notification.
- Why it's wrong: For important notifications (OTP, payment confirmation) a missing one is worse than a duplicate, so at-least-once with dedup by notification ID is right; at-most-once only suits low-value ones (e.g. a "like").
- Correct understanding: Ask what a lost message costs versus a duplicate, and name the kind before choosing.
- How to remember: "Which is worse — missing it, or seeing it twice?"
- Recurs? 1

---

### 2026-10-24 — [Case Study #2: Rate Limiter — Monitoring baseline signals]
- Mistake: Asked for monitoring signals, led with traffic counts (requests, allowed, blocked), hot shards and misbehaving clients — missing latency, error rate and saturation entirely.
- Why it's wrong: Specific signals catch specific failures only. The limiter sits on every request's critical path, so its own latency (p99), its Redis timeout/error rate and shard saturation are the first things that break — and the fallback rate (how often fail-open/closed fires) is the key signal that the limiter has stopped limiting.
- Correct understanding: Always cover the baseline four (latency, traffic, errors, saturation) FIRST, then add the system-specific signals (fallback rate, per-rule 429 spike, hot shards, failover/lag events).
- How to remember: "Four basics first, then the specials."
- Recurs? 2 — **PERSISTENT.** Same gap as Case Study #1 (jumped straight to per-link click counts). Needs a 60-second drill before Case Study #3.

---

### 2026-10-24 — [Case Study #2: Rate Limiter — Architecture & reasoning slips]
- Mistake: (1) Drew the Lua token-bucket logic inside the gateway as read → compute → write, re-creating the race the script exists to prevent (the script runs inside Redis). (2) Logic bugs: check before refill; `> 1` instead of `>= 1`; `tokens += min(cap, Δt×rate)` can overflow capacity. (3) Said memory AND QPS force Redis Cluster — only QPS does (10–20 GB fits on one node). (4) Rejected a separate limiter service as a "single point of failure" — a service can be replicated; the real reasons are the extra hop and the operational burden. (5) Keyed `/login` by user ID/API key though the caller isn't authenticated yet (IP is the key). (6) Credited per-shard replication only partly again when asked about failover; did not address the failover window.
- Why it's wrong: Each is a plausible answer that contradicts a mechanism or decision already established in the same session — the same "check against what I decided two steps ago" pattern logged in Case Study #1.
- Correct understanding: Atomic logic runs where the data lives (one Lua call to Redis). Refill, then check with `>= 1`, with the cap wrapping the total. Name WHICH number drives a sizing decision. Justify placement by hop + operational cost. Key unauthenticated endpoints by IP.
- How to remember: "Script runs in Redis. Refill, then check. Which number forced it?"
- Recurs? 2 — the cross-checking pattern from CS1 persisted (self-corrected only after the mentor named each gap).

---

### 2026-09-30 — [R01 Redis: maxmemory-policy `noeviction`]
- Mistake: Said that under `noeviction` with memory full, Redis "throws errors that the value isn't available in cache" — i.e. described it as a read/miss failure.
- Why it's wrong: Reads and misses behave normally. The failure is on WRITES: once `maxmemory` is hit and the policy is `noeviction` (the actual factory default), Redis rejects new write commands with an OOM error instead of evicting an old key.
- Correct understanding: `noeviction` = cache goes effectively read-only on existing data and actively errors on new writes (including cache-aside's populate-on-miss), exactly when load is highest. `allkeys-lru` is the usual fix.
- How to remember: "noeviction fails the WRITE, not the READ."
- Recurs? 1

---

### 2026-08-22 — [Topic 041: Partitioning & Sharding]
- Mistake: Asked why a customer_id-sharded orders table needs BOTH sharding and per-shard replication, credited the per-shard replication only with sharing read load — omitted its more fundamental role.
- Why it's wrong: Read-scaling is a real secondary benefit of per-shard replication, but the primary reason is availability/fault-tolerance — without replication, each shard is a brand-new single point of failure for its own slice of data; that shard's one machine dying makes that data unavailable (or lost) with no fallback.
- Correct understanding: Sharding divides the LOAD (write throughput + storage) across machines; replication (applied per shard) protects each divided PIECE from being a new SPOF, with read-scaling as a bonus. Both are needed because they solve different problems, not because one "adds more" of what the other does.
- How to remember: "Sharding splits the work. Replication makes sure losing one worker doesn't lose the work."
- Recurs? 1

---

### 2026-08-02 — [Topic 034: Eviction Policies]
- Mistake: (1) Claimed a hashmap alone could mimic LRU's O(1) behavior. (2) Assumed a cache's TTL automatically keeps refreshing/extending as long as requests keep coming for that item.
- Why it's wrong: (1) A hashmap has no ordering — it can confirm a key exists in O(1) but cannot identify "least recently used" without an O(n) scan; the doubly-linked list is what makes reorder-on-access and evict-from-back both O(1). (2) A standard TTL is a fixed clock set at insertion time and counts down regardless of read frequency — refresh-on-read ("sliding TTL") is a specific, opt-in design (e.g. Redis's GETEX), not the default. A hot item still expires at the TTL mark under the default behavior.
- Correct understanding: LRU needs hashmap (find) + linked list (order/evict) — neither alone suffices. TTL and eviction policy are independent, orthogonal mechanisms: TTL fires on its own fixed schedule regardless of access pattern, unless sliding TTL is explicitly implemented; LRU/eviction only decides who gets removed under memory pressure.
- How to remember: "Hashmap finds, list orders" for LRU. For TTL: "the clock doesn't care how popular you are" — it only resets if you explicitly build that in.
- Recurs? 1

---

### 2026-07-31 — [Topic 032: Caching Fundamentals]
- Mistake: Treated "is 30-second staleness acceptable" as one fixed yes/no property of the cached data itself, rather than depending on where the read is used; also justified "don't cache the cart" primarily via UX language ("frustration") instead of naming the specific framework criteria it fails.
- Why it's wrong: The same cached value can be perfectly acceptable for a display/browsing read and unacceptable for a transactional read (e.g., a price shown on a product page vs. the price used to actually charge the customer at checkout) — acceptability is a function of use, not just the data. Separately, "don't cache the cart" has two precise, nameable reasons (≈1:1 read:write ratio, and read-your-own-write consistency requirement) rather than one vague UX complaint.
- Correct understanding: Split staleness tolerance by read type (display vs transactional) before answering "is this acceptable"; justify caching decisions by naming which of the framework's specific criteria (read:write ratio, staleness tolerance, consistency requirement) a data type passes or fails.
- How to remember: "Browsing can wait, checkout can't" — same stale value, different acceptability by use. And always name the failed criterion, not just the vibe.
- Recurs? 2 — **PERSISTENT.** Second instance same day (2026-07-31, separate session): given a TTL=60s price-cache trap question (view at t=30s, checkout at t=45s), correctly protected the transactional read (checkout must bypass cache) independently, but the "why is t=30s fine" half of the same display-vs-transactional distinction had to be supplied rather than self-produced. The risk-avoidance instinct is solid; originating the *symmetric* "and here's why the other side is fine" reasoning is the actual gap. Needs a 60-second targeted drill at the start of the next session per the recurring-mistake standard.

---

### 2026-07-31 — [Topic 033: Caching Patterns]
- Mistake: First stated the cache-aside write path as "write directly to db" with no mention of invalidating the cache entry.
- Why it's wrong: If a write only touches the DB and never touches the cache, the next read is a cache HIT returning the now-stale value — until the TTL happens to expire. The entire reason cache-aside does anything on write (rather than ignoring the cache) is to force the next read to miss and repopulate from the fresh DB value. This also silently contradicted the learner's own (correct) Q2 answer about why you'd delete rather than overwrite the entry — which only makes sense if a write touches the cache at all.
- Correct understanding: Cache-aside write = write to DB, THEN delete the cache entry for that key. Self-corrected immediately and completely when prompted to reconcile with the Q2 answer.
- How to remember: "Write touches two places: the DB gets the new value, the cache just gets emptied."
- Recurs? 1 (self-corrected same session, first instance)

---

### 2026-07-30 — [Topic 031: Choosing a Database]
- Mistake: In a practice scenario (collaborative document editor), used a single Document store (MongoDB) to solve both "store document content" and "search by title/content" — right after the lesson explicitly taught polyglot persistence as the fix for exactly this pattern.
- Why it's wrong: Full-text, relevance-ranked search at scale is a different problem than structured content storage — a document store's secondary indexes aren't built for it. This is the same category error as Topic 028's "write-heavy → MongoDB" trap, just recurring in a new context: defaulting to one familiar database for multiple distinct sub-problems.
- Correct understanding: Document store (MongoDB) for content/metadata; dedicated search engine (Elasticsearch) for full-text search — polyglot persistence applied, not just stated as a principle.
- How to remember: Knowing a principle and applying it under pressure are different skills — when a scenario has two distinct query shapes (structured lookup vs. full-text search), that's the signal to reach for two different stores, not one.
- Recurs? 1 (related in spirit to the Topic 028 write-heavy/MongoDB category error, but a distinct instance — different underlying gap: single-store-for-everything, not throughput-vs-flexibility conflation)

---

### 2026-07-25 — [Topic 026: Concurrency Control: Locks, 2PL, Deadlocks]
- Mistake: Proposed preventing Lost Update via "acquire shared lock to read, then upgrade to exclusive to write"
- Why it's wrong: Shared locks are compatible with each other — both transactions could hold a shared lock simultaneously and both read the same stale value. When both then try to upgrade to exclusive, neither can proceed (each blocked by the other's shared lock) — a lock-upgrade deadlock, not a clean fix.
- Correct understanding: Acquire the EXCLUSIVE lock at read time (`SELECT ... FOR UPDATE`), not a shared lock. This blocks the second transaction's READ itself until the first commits, so it always sees the up-to-date value.
- How to remember: "Lock what you'll write, from the moment you read it — don't start shared and hope to upgrade."
- Recurs? 1

### 2026-07-25 — [Topic 026: Concurrency Control: Locks, 2PL, Deadlocks]
- Mistake: Said deadlock detection would "cause more deadlocks to occur" compared to prevention
- Why it's wrong: Deadlocks occur (or don't) based purely on actual lock-request timing/ordering — independent of which resolution strategy the DB uses. Detection doesn't create deadlocks; it just doesn't stop them from forming, then resolves them reactively.
- Correct understanding: Detection = reactive, more flexible lock ordering, pays an abort/retry cost when a cycle does form. Prevention = proactive, structurally zero deadlock risk, but forces a fixed global lock order that can over-conservatively block transactions that would never have actually deadlocked.
- How to remember: The tradeoff is flexibility-vs-guaranteed-safety, not "which approach causes more deadlocks."
- Recurs? 1

### 2026-07-22 — [Revision — Topic 025: Isolation Levels & Anomalies]
- Mistake: Distinguished non-repeatable read from phantom read using the wrong axis ("without filter vs with filter, different count both times")
- Why it's wrong: Both real examples actually use a filter (e.g., `WHERE id='X'` is a filter too) — filter-presence isn't the distinguishing feature.
- Correct understanding: Non-repeatable read = an EXISTING, already-matched row's VALUE changes on re-read. Phantom read = the SET/COUNT of rows matching a range condition changes because new rows appear or vanish. One is "a row I already found now has a different value"; the other is "new rows now match my filter that didn't before."
- How to remember: "Non-repeatable = same row, new value. Phantom = new row, matches old filter."
- Recurs? 1

### 2026-07-22 — [Revision — Topic 025: Isolation Levels & Anomalies]
- Mistake: Answered "what's the actual isolation-level decision" with "according to the use case, right?" — correct instinct, too vague to count as a real interview answer
- Why it's wrong: An interviewer needs the specific framing, not just an acknowledgment that context matters.
- Correct understanding: The precise framing is "what's the WEAKEST isolation level that still satisfies my correctness requirement for THIS specific operation" — not "always Serializable" (kills throughput) and not "always the default" (risks real bugs).
- How to remember: Weakest-that-still-works, decided PER OPERATION, not per system.
- Recurs? 1

### 2026-07-22 — [Revision — Topic 009: DNS]
- Mistake: On second attempt, correctly named scale and availability as reasons for DNS's hierarchical design, but still missed the third reason (management)
- Why it's wrong: Management — domain owners need to control their own records without needing central authority permission — is the third pillar alongside scale and availability.
- Correct understanding: DNS is hierarchical for three reasons: scale, availability, AND management. Two out of three isn't the full picture.
- How to remember: "Scale, Availability, Management — S-A-M owns his own DNS records."
- Recurs? 1 (this specific sub-gap; overall DNS-hierarchy question has now been asked twice with different wrong/incomplete answers each time)

### 2026-07-20 — [Topic 023: B-Trees vs LSM-Trees]
- Mistake: Believed SSTables are unsorted, so LSM-Tree reads can't use binary search and must do random disk seeks
- Why it's wrong: SSTable literally stands for "Sorted String Table" — each individual SSTable IS sorted, and binary search works fine within one. The actual read cost is having to check MULTIPLE separate sorted structures (memtable + several SSTables), not losing sorting within any single one.
- Correct understanding: LSM-Tree read cost is roughly O(k × log n), where k = number of SSTables checked — multiplying binary search across files, not abandoning it. A key might live in an older SSTable if it wasn't touched since an earlier flush, which is why the newest SSTable alone isn't sufficient.
- How to remember: "The S in SSTable stands for Sorted. The cost is MANY sorted files, not NO sorting."
- Recurs? 1

### 2026-07-15 — [Topic 021: Relational Databases & SQL]
- Mistake: Stated the normalize-vs-denormalize practical rule circularly ("normalize when we have to remove redundancy") rather than naming the actual trigger condition
- Why it's wrong: This restates normalization's definition rather than answering "when do you choose one over the other" — an interviewer wants the decision trigger, not the definition repeated back.
- Correct understanding: Default to 3NF (removes redundancy). Denormalize specifically WHEN sharding would make joins expensive (network hops) OR a read-heavy access pattern benefits from pre-joined/embedded data.
- How to remember: The answer should name a CONDITION ("when X happens, do Y"), not just restate what normalization/denormalization each mean.
- Recurs? 1

### 2026-07-19 — [Revision Blitz — Topic 009: DNS]
- Mistake: Attributed DNS's hierarchical design to "maintaining caching at multiple levels" rather than the real reasons
- Why it's wrong: Caching (TTL) is a separate mechanism layered on top for speed — it's not why DNS resolution is hierarchical in the first place.
- Correct understanding: DNS is hierarchical for three reasons: scale (billions of domains, no single machine/company can hold it all), availability (one server = single point of failure for the entire internet), and management (domain owners control their own records without needing central authority permission). Same pattern as sharding — delegate responsibility instead of centralizing it.
- How to remember: "Hierarchy = delegation of responsibility (scale/availability/management). Caching = a separate speed layer on top."
- Recurs? 1

### 2026-07-19 — [Revision Blitz — Topic 011: HTTPS & TLS]
- Mistake: Could not recall the third TLS guarantee (Authentication) during revision
- Why it's wrong: This is the exact same gap from the original Topic 011 lesson — Confidentiality and Integrity are recalled easily, but Authentication (the certificate proving the server is who it claims to be) keeps getting dropped.
- Correct understanding: TLS provides three guarantees — Confidentiality (encryption), Integrity (tamper detection), Authentication (certificate-verified server identity). Mnemonic: C-I-A.
- How to remember: "C-I-A — like the agency. Confidentiality, Integrity, Authentication."
- Recurs? 2 — first missed in the original 2026-07-12 lesson, then again in the 2026-07-19 revision blitz. **RESOLVED 2026-07-21** — correctly recalled all three (Authentication, Encryption, Integrity) clean on the next revision pass. No longer flagged as persistent.

### 2026-07-19 — [Revision Blitz — Topic 017: Load Balancers]
- Mistake: Explained passive vs. active health checks as a difference in detection SPEED ("passive knows instantly, active has a delay") rather than the difference in WHAT KIND of failure each can see
- Why it's wrong: The real distinction is that active health checks only test a synthetic `/health` endpoint — which can return 200 OK even when the real service is functionally broken (e.g., DB connection pool exhausted, but the shallow health check never touches the DB). Passive health checks observe REAL production traffic outcomes, catching functional failures a synthetic ping structurally cannot see.
- Correct understanding: A server can pass every active health check while being functionally broken for real users — that's precisely the scenario passive checks exist to catch. It's about failure TYPE visibility, not detection speed.
- How to remember: "Active checks ask a scripted question. Passive checks watch what actually happens to real customers."
- Recurs? 1

### 2026-07-19 — [Revision Blitz — Topic 019: Content Compression & Encoding]
- Mistake: Named 2 of 3 video codec adoption costs (encode/CPU cost, compatibility) but still missed the third (decode cost specifically draining the USER'S device battery/CPU, separate from server-side encode cost)
- Why it's wrong: Decode cost lives on a device you don't control — older/lower-end phones lack hardware decode support for newer codecs, forcing software decoding that drains battery and can cause stutter. This is a distinct cost from server-side encoding compute.
- Correct understanding: Three costs before adopting a newer codec: (1) encode cost — server CPU/GPU, (2) decode cost — USER'S device CPU/battery, (3) compatibility — may need a fallback (e.g., H.264 baseline + newer codec for supporting clients).
- How to remember: "Encode is your cost. Decode is THEIR cost. Compatibility is whether they can even try."
- Recurs? 2 — improved from the original lesson (only named 1 of 3 then, now 2 of 3) but the decode-on-device dimension still hasn't stuck. Track for one more clean pass before considering it resolved.

### 2026-07-13 — [Topic 015: WebSockets, SSE, Polling, Long Polling]
- Mistake: Explained short polling's latency-vs-waste tension only as "connection overhead + server load" rather than the precise cost mechanism
- Why it's wrong: The precise insight is that latency COULD be reduced by polling more frequently, but cost scales with clients × frequency, making it economically unbearable at scale — and latency can never drop below network RTT regardless.
- Correct understanding: You're always trading wasted requests for freshness, at a ratio that gets worse as client count grows — not a hard impossibility, an economic one.
- How to remember: "Cost = clients × frequency. You CAN buy lower latency, you just can't afford to at scale."
- Recurs? 3 — 2026-07-19 revision blitz: "increases server load" again. 2026-07-21 revision: same shallow "wasted requests + network overhead" answer a THIRD time. PERSISTENT WEAK AREA — three sessions of conceptual re-explanation haven't worked. Switched teaching method to a concrete numeric walkthrough (10,000 clients × poll interval change from 3s→300ms = 10× load for marginal latency gain) — retest next revision with a similar numeric-style question, not a conceptual one, to check if the concrete framing sticks better.

### 2026-07-13 — [Topic 015: WebSockets, SSE, Polling, Long Polling]
- Mistake: Named only one unsolved limitation of long polling (many idle open connections) and missed the second (re-request overhead every cycle)
- Why it's wrong: Long polling still forces the client to fire a brand-new HTTP request immediately after every response, re-paying connection/header setup cost each time — a separate cost from the idle-connections problem.
- Correct understanding: Long polling has TWO remaining costs: (1) many idle open connections at scale, (2) repeated connection/header overhead on every re-request cycle.
- How to remember: Long polling fixes the "wasted no" problem, not the "repeated handshake" problem.
- Recurs? 1

### 2026-07-13 — [Topic 015: WebSockets, SSE, Polling, Long Polling]
- Mistake: Attributed WebSocket firewall/proxy issues to "firewalls won't allow indefinite connections" rather than the precise mechanism
- Why it's wrong: The real issue is that intermediaries need to explicitly understand and support the HTTP protocol Upgrade. Middleboxes that only understand plain HTTP semantics may block, buffer incorrectly, or terminate a connection that silently becomes non-HTTP — it's a protocol-comprehension issue, not simply a duration/idle-timeout issue.
- Correct understanding: 101 Switching Protocols requires proxy/firewall support for the Upgrade mechanism itself; this is why wss:// typically runs on port 443, disguised as normal HTTPS traffic to less sophisticated network equipment.
- How to remember: "It's not that they hate long connections — it's that they don't understand what the connection turned into."
- Recurs? 1

---

### 2026-06-28 — [Topic 002: The System Design Interview Framework]
- Mistake: Asked "What should we choose from CAP?" as a clarifying question to the interviewer
- Why it's wrong: CAP reasoning is YOUR architectural decision to make and defend. Asking the interviewer signals you can't reason independently.
- Correct understanding: You gather requirements in Step 1, then YOU decide the consistency/availability tradeoff in Step 4–5 and justify it.
- How to remember: Clarifying questions ask about REQUIREMENTS. Architectural questions are for YOU to answer, not the interviewer.
- Recurs? 1

### 2026-06-28 — [Topic 002: The System Design Interview Framework]
- Mistake: Missed the most design-changing FR for a notification system (delivery channel)
- Why it's wrong: Channel choice (push/SMS/email/in-app) determines how many third-party integrations and what architecture is needed. It's the highest-leverage Step 1 question.
- Correct understanding: For any notification-type system, channel is always the first FR to clarify.
- How to remember: "How does it reach the user?" = the channel question = always ask this first.
- Recurs? 1

### 2026-06-28 — [Topic 001: Introduction to System Design]
- Mistake: When asked for NFRs, gave solutions instead ("use SQL", "add a load balancer")
- Why it's wrong: NFRs describe HOW WELL the system must perform, not WHAT technology to use. Solutions come AFTER NFRs.
- Correct understanding: An NFR starts with "The system must…" and describes a quality/constraint (availability, latency, durability). The solution is chosen to satisfy it.
- How to remember: NFR = the problem. Solution = the answer. Never give the answer before stating the problem.
- Recurs? 1

### 2026-06-28 — [Topic 001: Introduction to System Design]
- Mistake: Described a Functional Requirement ("users can sign in from anywhere") as an NFR
- Why it's wrong: FRs describe WHAT the system does (features). NFRs describe HOW WELL (quality constraints). "Sign in from anywhere" is a feature, not a quality.
- Correct understanding: Ask "can this be satisfied by writing one function?" → Yes = FR. "Does satisfying this require architectural decisions?" → Yes = NFR.
- How to remember: FR = What. NFR = How well.
- Recurs? 1

### 2026-06-30 — [Topic 003: Back-of-the-Envelope Estimation]
- Mistake: Used peak QPS (5×10^5) instead of average QPS (10^5) for storage/day calculation
- Why it's wrong: Storage is how much data lands on disk per day — governed by average arrival rate. Peak QPS is a burst multiplier for capacity planning (servers, network), not for disk accounting.
- Correct understanding: Storage/day = writes/day × obj_size × replication. writes/day = DAU × writes/user/day (or avg QPS × 86,400). Never use peak QPS here.
- How to remember: "Storage = accounting (what actually arrived). Bandwidth = capacity (worst case)."
- Recurs? 1

### 2026-06-30 — [Topic 003: Back-of-the-Envelope Estimation]
- Mistake: Multiplied storage/day by 5 (years) without multiplying by 365 (days/year) for multi-year estimate
- Why it's wrong: 5-year storage = storage/day × 365 days/year × 5 years. Skipping ×365 gives an answer off by 365× — turning PBs into TBs.
- Correct understanding: Multi-year = /day × 365 × N. Shortcut: ≈ /day × 400 × N (rounds 365 to 400).
- How to remember: "Per day → per year → per N years. Two multiplications, not one."
- Recurs? 1

### 2026-06-30 — [Topic 004: Non-Functional Requirements]
- Mistake: Stated latency NFR without a percentile qualifier ("under 1.5 seconds" instead of "under 1.5 seconds at p99")
- Why it's wrong: Without a percentile, a latency threshold is unmeasurable. "Under 1.5s" for 50% of requests is very different from 99% of requests. Interviewers and SREs always require percentile precision.
- Correct understanding: Always say "< Xms at p99" (or p95 for less strict). p99 = 99% of all requests are below this threshold.
- How to remember: Latency without a percentile = a speed limit sign with no number. Always add "at p99."
- Recurs? 1

### 2026-07-01 — [Topic 002 Revision: Interview Framework]
- Mistake: Named Step 6 as "LLD" instead of "Deep Dive"
- Why it's wrong: LLD is a completely separate interview round (classes, patterns, thread safety). The 7-step HLD framework has no LLD step. Step 6 = Deep Dive into the hardest 1–2 HLD components.
- Correct understanding: Deep Dive = pick the spicy HLD components (e.g., the feed ranking algorithm, the video encoding pipeline) and go deep on internals. LLD = different day, different round.
- How to remember: The 7 steps are all HLD. LLD never appears in the HLD framework.
- Recurs? 1

### 2026-07-01 — [Topic 003 Revision: Back-of-the-Envelope Estimation]
- Mistake: Write QPS formula stated as "DAU × (reads+writes)/user/day ÷ 86,400" — included reads
- Why it's wrong: Write QPS formula is for writes only. Reads and writes are calculated separately. Including reads inflates write QPS and corrupts downstream storage and bandwidth estimates.
- Correct understanding: Write QPS = DAU × writes/user/day ÷ 86,400. Read QPS = DAU × reads/user/day ÷ 86,400. Separate formulas, separate numbers.
- How to remember: QPS has a direction. Write QPS = writes only. Read QPS = reads only. Reads don't land on disk.
- Recurs? 2 — also occurred in 2026-07-11 revision blitz; PERSISTENT WEAK AREA

### 2026-07-01 — [Topic 003 Revision: Back-of-the-Envelope Estimation]
- Mistake: Explained bandwidth correctly but could not explain why storage uses average QPS
- Why it's wrong: Without understanding the why, the rule breaks down under interviewer pressure ("why average and not peak?")
- Correct understanding: Storage = accounting (what actually arrived on disk per day = average rate). Bandwidth = capacity planning (how wide the pipes need to be = peak rate). "Storage is what happened. Bandwidth is what could happen."
- Recurs? 2 (repeated from original lesson — now persistent weak area)

### 2026-07-01 — [Topic 004 Revision: NFRs]
- Mistake: Answered the nines table instead of calculating series availability (0.999³)
- Why it's wrong: The question asked for a multiplication — 3 components at 99.9% in series. Series availability = A1 × A2 × A3 = 0.997 = 99.7%. Reciting the table is not the same as computing the result.
- Correct understanding: Series availability compounds multiplicatively. Three 99.9% components → 99.7%. Every dependency added degrades availability.
- How to remember: Series = multiply probabilities. 99.9% × 99.9% × 99.9% = 99.7%.
- Recurs? 1

### 2026-07-08 — [Topic 005: How to Reason About Tradeoffs]
- Mistake: Claimed "high read to write ratio" would push you off Postgres
- Why it's wrong: High read:write ratio (e.g., 100:1) is the case Postgres/relational DBs handle BEST — that's exactly what read replicas and caching solve. The real trigger to leave Postgres is high WRITE throughput exceeding what one primary can absorb.
- Correct understanding: Read-heavy → stay on Postgres, add cache/replicas. Write-heavy (exceeding one primary's capacity) → shard or switch to a leaderless store (Cassandra/DynamoDB).
- How to remember: Read pressure never kicks you off Postgres by itself. Only write throughput does.
- Recurs? 1

### 2026-07-08 — [Topic 005: How to Reason About Tradeoffs]
- Mistake: Attributed expensive joins to "huge amount of data" rather than sharding
- Why it's wrong: A single machine joins large tables (hundreds of GB) fine with good indexes — that's a local, in-memory operation. Joins only become expensive network operations once data is SPLIT across multiple machines (sharding).
- Correct understanding: Big data on ONE machine → joins still work. Data spread across machines → joins become network calls. This is why sharded/NoSQL systems denormalize (duplicate data) to avoid cross-shard joins.
- How to remember: It's not the size of the table, it's whether the table lives on one machine or many.
- Recurs? 1

### 2026-07-08 — [Topic 005: How to Reason About Tradeoffs]
- Mistake: Picked MongoDB for a high-write-throughput problem (WhatsApp, 500K writes/sec), justified with "flexible schema" and "need to view data from different angles"
- Why it's wrong: Flexible schema (MongoDB's strength) and high write throughput (Cassandra's strength) are two different properties — conflating them leads to the wrong pick. Also, "view data from different angles" (ad-hoc queries) is actually an argument AGAINST wide-column stores, but WhatsApp messages have a well-known, fixed access pattern (by conversation_id, ordered by time), so that argument didn't even apply here. MongoDB shards still route writes through a per-shard primary — same write bottleneck as sharded SQL.
- Correct understanding: High write throughput + known access pattern → Cassandra/DynamoDB (leaderless writes, any node accepts a write). Flexible/unknown schema shape → MongoDB. Don't use one tech's justification for a different tech's problem.
- How to remember: Ask "what property does this system actually need?" before naming a database — write throughput and schema flexibility are different axes.
- Recurs? 1

### 2026-06-30 — [Topic 004: Non-Functional Requirements]
- Mistake: Warm-up NFRs were vague ("low latency", "high availability", "serve 10k users") — no thresholds or justifications
- Why it's wrong: Vague NFRs give no architectural anchor. "Low latency" doesn't tell you whether to invest in a cache or a CDN. "High availability" doesn't tell you how many nines to design for.
- Correct understanding: Every NFR = [quality] + [measurable threshold + percentile] + [business justification]. Only then can it drive architecture.
- How to remember: An NFR without a number is an opinion, not a requirement.
- Recurs? 1

### 2026-06-30 — [Topic 001 Revision: Introduction to System Design]
- Mistake: Could not recall the three pillars of observability
- Why it's wrong: Metrics, Logs, Traces are foundational — asked in every deep dive and every operations discussion. Forgetting them = blank on Operational Maturity dimension.
- Correct understanding: **M**etrics (numbers over time), **L**ogs (events with context), **T**races (request journey across services). MLT.
- How to remember: MLT — like a sandwich. Every system needs all three layers.
- Recurs? 1

### 2026-06-30 — [Topic 002 Revision: The System Design Interview Framework]
- Mistake: Time budget recalled as 5/5/5/5/10/10/5 — assigned only 10 min to HLD instead of 15
- Why it's wrong: HLD is the core of the interview — it's where the design lives. It gets the most time.
- Correct understanding: 5/5/5/5/**15**/10/5. HLD = 15 min. Deep dive = 10. Everything else = 5.
- How to remember: HLD is the biggest block. The two 'design' steps (HLD + deep dive) = 25 of 45 minutes.
- Recurs? 2 — 2026-07-11: got HLD right (15) but Deep Dive wrong (said 5 instead of 10). Different slot, same pattern.

### 2026-06-30 — [Topic 002 Revision: The System Design Interview Framework]
- Mistake: Could not recall the two questions you must never ask the interviewer
- Why it's wrong: Asking "should we use microservices?" or "what to choose from CAP?" hands your architectural thinking to the interviewer. It signals you can't reason independently — automatic low score.
- Correct understanding: Never ask the interviewer to make architectural decisions. You clarify REQUIREMENTS; you decide ARCHITECTURE.
- How to remember: Clarifying questions = about the problem. Architectural questions = yours to answer.
- Recurs? 2 (CAP question was also a mistake in original Topic 002 lesson — now recurring)

### 2026-06-30 — [Topic 003: Back-of-the-Envelope Estimation]
- Mistake: Stated implication as "multiple servers with load balancers" — correct but generic
- Why it's wrong: Every scaled system has multiple servers. The implication of estimation numbers must name the *type of constraint* (read-heavy → cache; write-heavy → sharding; PB-scale → object storage). Generic answers don't demonstrate architectural thinking.
- Correct understanding: After computing numbers, ask "what kind of problem is this?" and name it specifically. 1:1 ratio = write-heavy = sharding. 100:1 = read-heavy = cache. PB = object storage.
- How to remember: "The number is the symptom. Name the diagnosis, not just the symptom."
- Recurs? 1

---

### 2026-07-11 — [Revision Blitz: Topics 001–010]

### 2026-07-11 — [Topic 007 Revision: IP, Ports, Sockets]
- Mistake: Stated "Port 80 is for WebSockets, Port 443 is for web server"
- Why it's wrong: Port 80 = HTTP (unencrypted). Port 443 = HTTPS (TLS-encrypted). WebSockets do not own a port — ws:// rides HTTP on port 80, wss:// rides HTTPS on port 443.
- Correct understanding: 80 = HTTP. 443 = HTTPS. WebSockets start as an HTTP connection and upgrade via the `Upgrade: websocket` header.
- How to remember: 443 = HTTPS = Secure. The S in HTTPS = the bigger port. 80 = plain HTTP, no encryption.
- Recurs? 1

### 2026-07-11 — [Topic 009 Revision: DNS]
- Mistake: Walked the DNS chain starting from root nameserver — missed browser cache and OS cache as the first two steps
- Why it's wrong: In practice, most DNS resolutions never reach the root — they're served from browser or OS cache. Starting from root signals you don't know the full resolution path, which interviewers test.
- Correct understanding: Full chain: browser cache → OS cache → recursive resolver → root nameserver → TLD nameserver → authoritative nameserver.
- How to remember: "Before any network packet leaves the machine, check local caches first." Caches are always step 1.
- Recurs? 1

### 2026-07-11 — [Topic 010 Revision: HTTP/1.1, HTTP/2, HTTP/3]
- Mistake: Said HTTP/3's QUIC "guarantees ordered delivery" — describing TCP's behavior, not QUIC's fix
- Why it's wrong: TCP's guaranteed ordered delivery at the connection level is the problem that causes HoL blocking. QUIC fixes it by enforcing ordering per-stream independently — a lost packet in stream 1 only stalls stream 1, not stream 2.
- Correct understanding: QUIC = per-stream ordering over UDP. TCP = connection-level ordering. This is the architectural reason HTTP/3 eliminates cross-stream HoL blocking.
- How to remember: TCP orders at the connection → one loss blocks ALL. QUIC orders per stream → one loss blocks THAT stream only.
- Recurs? 1

### 2026-07-11 — [Topic 005 Revision: Tradeoffs]
- Mistake: Gave the spirit of tradeoff reasoning (steps 3–4) without naming steps 1–2 (Name the decision, Identify the axes)
- Why it's wrong: Interviewers score on structure, not just outcome. Jumping to "I chose X because Y" without naming the tradeoff axis and competing forces skips the reasoning framework that earns points on the Tradeoffs dimension.
- Correct understanding: Full 4 steps: (1) Name the decision, (2) Identify the axes (latency vs consistency, reads vs writes, etc.), (3) Evaluate each option against those axes, (4) Choose + Justify + Acknowledge the cost.
- How to remember: "Name → Axes → Evaluate → Choose+Cost." You can't skip to step 4 without steps 1–2.
- Recurs? 1

### 2026-07-11 — [Topic 006 Revision: Client-Server Model]
- Mistake: Described P2P difficulty as "complexity" without naming the specific type
- Why it's wrong: "Complexity" is filler — it signals you're reaching for a word, not a concept. The actual hardnesses are: security (no central checkpoint), coordination (no authority to enforce consistency), and discovery (no central registry).
- Correct understanding: P2P is harder because of (1) security — no single point to verify/authenticate nodes, (2) coordination — distributed consensus without a leader, (3) discovery — how peers find each other.
- How to remember: Three P's: Protection (security), Protocol agreement (coordination), Peer finding (discovery).
- Recurs? 1

### 2026-07-12 — [Topic 012: REST API Design]
- Mistake: Defined DELETE's idempotency as "same response every time" instead of "same final state"
- Why it's wrong: DELETE actually returns different responses on repeat calls (200/204 first, then 404) — if idempotency meant same response, DELETE would fail the test. Idempotency is a guarantee about system state, not HTTP response codes.
- Correct understanding: Idempotent = calling N times produces the same final state as calling once. DELETE's state (resource gone) is identical after 1 or 100 calls, even though the response code changes.
- How to remember: Look at the DATA after the dust settles, not the response you got. "Same world, not same words."
- Recurs? 1

### 2026-07-12 — [Topic 012: REST API Design]
- Mistake: URL design exercise — reversed path order in 3/5 answers (e.g., `/{userId}/users` instead of `/users/{userId}`), used singular collection nouns (`/tweet`), and modeled "like" as `PATCH .../like` instead of a sub-resource
- Why it's wrong: REST convention always puts the collection noun before the specific ID — reversing it breaks the resource-hierarchy readability the convention exists for. Singular nouns break the "collection" semantics. Modeling a create/delete action ("like") as a PATCH field update conflates a resource creation with a field mutation.
- Correct understanding: `/users/{userId}`, `/tweets` (plural), `/users/{userId}/tweets` (nested ownership), `POST /tweets/{tweetId}/likes` (like = its own resource).
- How to remember: "Collection, then ID" — read the URL left to right as narrowing scope from general to specific. Actions that create/delete records of their own (likes, follows, subscriptions) are always sub-resources, never PATCH fields.
- Recurs? 1

### 2026-07-12 — [Topic 013: RPC & gRPC]
- Mistake: Said gRPC can't be used on mobile apps because "the protobuf payload is humanly unreadable"
- Why it's wrong: Unreadability is a real but secondary debuggability cost — it doesn't actually block gRPC from running anywhere. The real hard blocker is specific to browsers: they can't control HTTP/2 trailers (needed by gRPC to signal stream completion/status) through fetch/XMLHttpRequest. Native mobile apps have no such restriction — Uber and Square use gRPC directly on mobile.
- Correct understanding: Browsers → gRPC blocked at the transport-control level → need grpc-web proxy. Native mobile → gRPC works directly. Debuggability (binary payload) is a separate, secondary reason teams choose REST for public APIs even when gRPC would technically work.
- How to remember: "Browsers can't hold the wheel (HTTP/2 trailers), mobile apps can." Unreadable payload is an annoyance, not a blocker.
- Recurs? 3 — 2026-07-19 revision blitz: gave a DIFFERENT wrong reason ("browsers don't know the server's procedures"). 2026-07-21 revision: got the HTTP/2 API restriction half right, but added a THIRD different wrong reason ("browsers lack native protobuf support" — false, JS protobuf libraries exist) and still didn't state the native-mobile comparison unprompted. PERSISTENT WEAK AREA — three sessions, three different wrong reasons, same underlying fact (HTTP/2 trailer control) not sticking. Needs a mnemonic-first drill, not another conceptual re-explanation.

### 2026-07-12 — [Topic 014: GraphQL]
- Mistake: Correctly diagnosed that GraphQL's N+1 problem moves server-side (per-item DB calls) but did not know the fix (batching/DataLoader)
- Why it's wrong: Without the batching fix, a production GraphQL server silently reintroduces N+1 DB queries per request — this is a real operational cost interviewers probe on when GraphQL is proposed.
- Correct understanding: DataLoader pattern — queue individual per-item resolver requests within the same request tick, then fire one combined batched query (`WHERE id IN (...)`) instead of one query per item. Same principle as write-batching/Nagle's algorithm.
- How to remember: "Collect, then combine." Diagnosis was right (N+1 moved to the server) — the missing piece was the standard fix name and mechanism.
- Recurs? 1

### 2026-07-14 — [Topic 020: Storage Engine Fundamentals]
- Mistake: Explained the buffer pool correctly (fast reads via RAM cache) but didn't know why the DB still flushes data pages to disk instead of relying on WAL replay forever
- Why it's wrong: An unbounded WAL means reconstructing current state requires replaying the entire write history from the beginning of time — infeasible after enough volume. Conflated the buffer pool's job (fast reads) with checkpointing's job (bounding WAL replay time).
- Correct understanding: Checkpointing flushes dirty pages to disk periodically, creating a materialized snapshot of state so crash recovery only replays the log since the last checkpoint. Buffer pool (RAM) = read speed. Checkpointing (disk flush) = bounded recovery time. Two separate mechanisms.
- How to remember: "Buffer pool serves today's reads. Checkpoints stop yesterday's history from piling up forever."
- Recurs? 1

### 2026-07-20 — [Topic 025: Isolation Levels & Anomalies]
- Mistake: Named an anomaly by the isolation level that allows it ("a Read Committed type of anomaly") instead of its actual name (Non-Repeatable Read)
- Why it's wrong: Interviewers ask "what anomaly is this?" expecting the anomaly's name — the isolation level is a separate fact (which levels prevent it), not the anomaly's identity.
- Correct understanding: The anomaly is Non-Repeatable Read; Read Committed is the isolation level that PERMITS it to happen (prevented starting at Repeatable Read).
- How to remember: Anomaly = the failure mode's name. Isolation level = which failure modes are allowed at that tier. Two different vocabularies — don't swap them.
- Recurs? 1

---

### 2026-08-04 — [Topic 036: Distributed Caching with Redis/Memcached]
- Mistake: Described Redis as "a server fast enough to be used as a database."
- Why it's wrong: Inverts the actual point of the lesson — Redis is fast enough to serve AS A CACHE despite being a full data-structure server; it is not fast or durable enough to replace a real database. This is the same underlying trap as Topic 032's "primary durable store" mistake, now recurring in a new topic's specific phrasing.
- Correct understanding: Redis's data lives in memory (RDB/AOF persistence is a restart-loss mitigation, not an ACID durability guarantee); the real database's disk-backed storage remains the actual source of truth. Self-corrected immediately and completely on a direct nudge.
- How to remember: "Fast enough to cache, not fast enough to BE the database."
- Recurs? 1 (first instance of this exact phrasing; related in spirit to the Topic 032 durable-store trap)

---

### 2026-08-06 — [Topic 037: Cache Consistency & Invalidation]
- Mistake: Explained why an app server's L1 local cache survives a shared distributed-cache delete via "the cache server might have different nodes... those nodes will be having a copy of the keys" — i.e., attributed it to replication lag within the distributed cache's own cluster.
- Why it's wrong: An L1 local cache isn't a node of the distributed cache's cluster at all — it's a completely separate, in-process cache the app maintains itself, which never received the delete because it was never part of that cluster's replication in the first place. Conflating this with intra-cluster replica lag misattributes a structural-separation fact to a timing fact.
- Correct understanding: L1 (per-server local) and L2 (shared distributed) are structurally different caches. Deleting L2 does nothing to L1 by design, not by lag. Each independent cache copy (L1, L2, CDN edges) needs its own invalidation, typically via a broadcast (pub/sub or purge API). Self-corrected immediately and precisely on a direct nudge.
- How to remember: "L1 was never in the room — you can't un-invite it from a conversation it never joined."
- Recurs? 1

---

### 2026-08-20 — [Topic 040: Replication Lag & Read-Your-Writes]
- Mistake: Asked for an example where replication lag causes a "real correctness problem, not just a UX glitch," first answer given was a tweet not appearing on refresh — the same category of visible-only glitch the question explicitly excluded.
- Why it's wrong: A tweet not showing up self-resolves the moment the replica catches up, with zero lasting effect — it's cosmetic staleness, not correctness staleness. The distinguishing test is whether an action was TAKEN on the stale read with a consequence that outlives the lag itself.
- Correct understanding: After the cosmetic-vs-correctness distinction was explained with worked examples (payment-status retry causing a duplicate charge, inventory oversell, idempotency-key bypass), correctly and independently generated a new example: a lagging replica showing "not blocked" lets a blocked user's message reach the person who blocked them — a real privacy/trust violation that already happened and can't be undone once the replica catches up.
- How to remember: "Cosmetic self-heals when the replica catches up. Correctness doesn't — the money's already moved, the message already arrived."
- Recurs? 1

---

### 2026-09-16 — [Topic 042: Consistent Hashing]
- Mistake: Described virtual node placement on the hash ring as physical nodes' copies being placed "at equidistant levels."
- Why it's wrong: Deliberate even spacing would require knowing all future node positions in advance, which defeats the purpose of a dynamically-growing/shrinking cluster. The actual mechanism is many independently-hashed (effectively random) points per physical node; the balancing effect comes from the law of large numbers averaging out enough random points, not from engineered uniform spacing.
- Correct understanding: Virtual nodes = many independent hashes per physical node (random ring positions), not evenly-spaced placement. Self-corrected immediately and precisely once the "equidistant defeats the purpose" contradiction was pointed out.
- How to remember: "Random and many, not spaced and few — the law of large numbers does the balancing, not a ruler."
- Recurs? 1

---

### 2026-09-26 — [Case Study #1: TinyURL — Estimation]
- Mistake: Computed write QPS by treating the daily volume (3.5M/day) directly as a per-second rate ("3.5/s"), skipping the ÷86,400 conversion; separately, computed storage as 100M rows × 100 bytes = "10^9 bytes = 1GB/month" — a power-of-ten short (100M × 100 = 10^10, i.e. 10GB, not 1GB).
- Why it's wrong: Both are the same class of error — dropping or mis-tracking an order of magnitude during a multi-step unit conversion under time pressure. This is a recurrence of the long-standing "reads-in-write-QPS formula" weak area already flagged in Progress.md (Topic 112's estimation drill is intended to target this directly).
- Correct understanding: Write QPS = daily volume ÷ 86,400 (or ÷~10^5 as a fast mental-math approximation, giving ~35-40/s here, not 3.5/s). Storage = row_count × row_size, checked digit-by-digit against powers of ten (100,000,000 × 100 = 10,000,000,000 = 10GB, not 1GB). Both corrected immediately once flagged.
- How to remember: "Count the zeros twice" — once for the volume, once for the conversion — before trusting a back-of-envelope number.
- Recurs? 2 — PERSISTENT (same underlying gap as the long-standing write-QPS/estimation weak area).

---

### 2026-09-26 — [Case Study #1: TinyURL — Recurring Pattern]
- Mistake: Across the case study, several first-pass answers were directionally right but missed the *precise mechanism* until a follow-up isolated it: (1) called 301 "temporary" (it's Permanent; 302 is Temporary — direct contradiction of reasoning already established earlier in the same session), (2) the redirect-flow narration skipped the cache-check step even though the accompanying diagram showed it, (3) proposed auto-increment for short-code generation despite having already chosen a decentralized DynamoDB architecture two steps earlier for the opposite reason, (4) proposed a Redis Cluster for cache-node failure without including per-shard replication (sharding alone doesn't survive a node dying), (5) described DynamoDB rebalancing without naming that the copy source must be a surviving replica, not the dead node, (6) framed CDN caching as solving "billions of records" (a storage-scaling claim) instead of request/latency scaling, and initially omitted its analytics/staleness tradeoff, (7) first monitoring answer covered only per-link viral-click detection, missing the baseline system-health signals (latency/error-rate/traffic/saturation) and cache hit ratio.
- Why it's wrong: Each of these is a case of stopping at "a plausible-sounding answer" rather than checking it against a mechanism already established earlier in the same conversation, or against the full breadth of what the question actually asked (e.g., "what would you monitor" needs baseline system health, not just one business metric).
- Correct understanding: All seven were corrected in the same turn once the precise gap was named — this reflects strong adaptability under a direct follow-up, but the goal for next time is closing more of these gaps on the first pass, by explicitly cross-checking a new answer against decisions already locked in earlier in the same design (e.g., "did I just contradict the DB choice I made two steps ago?").
- How to remember: "Before answering, check it against what you already decided two steps ago."
- Recurs? 1 (first full case-study attempt; watch for whether this self-check habit forms by Case Study #2)


---

### 2026-12-02 — [R01b: News Feed Fan-Out & Redis Timelines]
- Mistake: (1) Gave only "cheap/fast to read" as the reason the mailbox stores ids instead of tweet text, omitting no-duplicate-storage and single-source-of-truth (edit/delete once). (2) Asked why the hybrid read is cheap compared with full pull, answered by comparing it with pushing to millions (a different baseline), and counted lookups per tweet ("10 extra calls") instead of per celebrity fetched (5). (3) End-to-end walk-through skipped the follower lookup, the celebrity check, writing to all three followers, and the `ZREVRANGE` top-20 read before hydration.
- Why it's wrong: Each answer was directionally right but stopped short of the specific mechanism or baseline the question asked for. Same first-pass-imprecision pattern flagged in Case Study #1 (answering a neighbouring question rather than the exact one asked).
- Correct understanding: Ids-only = three reasons (small, no duplicate storage, one source of truth). Hybrid read cost: ~5 celebrity lookups versus ~500 for full pull, cost counted per account fetched. The worker always does follower lookup + celebrity check before the push. Pieces understood after one-concept-at-a-time re-teaching (fan-out read/write, mailbox, sorted-set idempotency and celebrity hybrid all answered correctly or mostly correctly on the second pass).
- How to remember: "Answer the question that was asked: compare against the baseline named in the question, and count per thing fetched."
- Recurs? 2 — PERSISTENT (same first-pass-imprecision pattern as CS#1)
