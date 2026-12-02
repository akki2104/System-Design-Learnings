# Cheat Sheets

One cheat sheet per completed topic + a Master Cheat Sheet at the bottom.
Each cheat sheet is the condensed one-screen summary from Section 23 of the lesson.

---

## Master Cheat Sheet (grows over time)
<!-- Updated continuously; becomes the go-to pre-interview review -->

---

## Per-Topic Cheat Sheets

### [001] Introduction to System Design
```
WHAT IT IS: Designing systems that work at scale, reliably, under real constraints.
Interviews test: thinking process + tradeoffs + adaptability — NOT trivia.

HLD = components, connections, data flow, DB choice (bird's eye)
LLD = classes, patterns, interfaces, thread safety (ground level)

FR  = WHAT the system does        ("users can save a note")
NFR = HOW WELL the system does it ("notes must save in < 200ms")
NFR drives architecture. Solution satisfies NFR.

FIVE CORE IDEAS:
1. System = components talking over a network
2. HLD vs LLD — two separate interview rounds
3. Every decision is a tradeoff
4. NFRs drive architecture more than features do
5. Interviews test thinking, not memory

OBSERVABILITY = Metrics + Logs + Traces

TOP MISTAKES:
1. Jump to solution before clarifying requirements
2. Recite tech without justifying why
3. Ignore NFRs
4. Over-engineer
5. Go silent — it's a conversation

RULE: Never draw a single box until you've asked 3 clarifying questions.
```
---

### [003] Back-of-the-Envelope Estimation
```
THE 4 NUMBERS
─────────────────────────────────────────────────
Write QPS (avg)  = DAU × writes/user/day ÷ 86,400
Peak QPS         = avg × 2–10×
Storage/day      = writes/day × obj_size × replication  ← USE AVERAGE
Storage/N years  = storage/day × 365 × N
Bandwidth        = PEAK QPS × payload_size              ← USE PEAK

UNIT LADDER (strip 3 zeros per step up)
KB(10³) → MB(10⁶) → GB(10⁹) → TB(10¹²) → PB(10¹⁵)

IMPLICATION RULE
Read-heavy (>10:1)  → cache layer
Write-heavy (≈1:1)  → sharding/partitioning
PB-scale            → object storage (S3), not RDBMS

OBJECT SIZES
Tweet/message ~100–300 bytes  |  User row ~1KB
Photo (thumb) ~200KB          |  Photo (full) ~1–3MB
Audio (1 min) ~1MB            |  Video (1 min) ~50–100MB

INTERVIEW NARRATIVE (≤5 min)
1. State assumptions (DAU, ratio, sizes)
2. Compute 4 numbers (show working, round aggressively)
3. State implication ("write-heavy → need sharding")
4. Move on
```
---

### [004] Non-Functional Requirements
```
THE 5 NFRs
─────────────────────────────────────────────────────
Availability    → system UP; measured in nines
                  Series: A = A1×A2×A3 (degrades with each dependency)
                  Parallel: A = 1-(1-A1)(1-A2) (improves with redundancy)

Reliability     → correct results when UP (≠ Availability)
                  Available + wrong = most dangerous failure mode
                  Sub: fault tolerance, redundancy, graceful degradation

Scalability     → DB bottlenecks before server (stateful vs stateless)
                  Order: server → DB connections → DB writes → I/O

Maintainability → operable, simple, evolvable
                  Signal: add monitoring + logging to every design

Cost            → compute + storage + network + ops
                  Move: name most expensive component + how to reduce it

NFR FORMAT (use every time)
─────────────────────────────────────────────────────
[Quality] + [Threshold + p99] + [Business justification]
"< 2s at p99 — users abandon after 3s, direct revenue impact"

NINES TABLE
─────────────────────────────────────────────────────
99%     → 3.65 days/year   99.99%  → 52.6 min/year
99.9%   → 8.76 hours/year  99.999% → 5.26 min/year

NFR PRIORITY BY SYSTEM
─────────────────────────────────────────────────────
Payments → Reliability | Social → Availability | Healthcare → Consistency
Real-time → Latency    | Internal → Cost

TRADEOFF FRAMEWORK
─────────────────────────────────────────────────────
1. Name the conflict  2. Challenge whether stricter NFR is truly needed
3. Propose specific tradeoff + business justification
```
---

### [005] How to Reason About Tradeoffs
```
THE TRADEOFF DECISION TREE
─────────────────────────────────────────────────
Scary number appears → READS or WRITES?
  READS  → ADD A CACHE       (cheap, reversible, same DB)
  WRITES → SWITCH/SHARD DB   (expensive, hard to reverse)

WHY CACHE FIXES READS, NOT WRITES
─────────────────────────────────────────────────
Read cache miss  = fall back to DB, just slower (no data loss)
Write cache loss = data gone forever (no fallback) — DB must absorb all writes

WHY JOINS GET EXPENSIVE
─────────────────────────────────────────────────
Big data, ONE machine       → joins fine (indexing handles it)
Data SPLIT across machines  → joins = network calls (the real cost)
Fix: denormalize to avoid cross-shard joins

DB CHOICE QUICK MAP
─────────────────────────────────────────────────
Flexible/nested schema, unknown shape   → MongoDB
Massive writes, KNOWN access pattern    → Cassandra / DynamoDB
Money, joins, ACID                      → PostgreSQL / MySQL (default)
Hot reads, sessions, counters           → Redis (cache, not truth)
Full-text/fuzzy search                  → Elasticsearch (index, not truth)
PB-scale blobs                          → S3 / object storage

THE 3-PART INTERVIEW SENTENCE
─────────────────────────────────────────────────
"I'll use [X] because [specific problem property].
 I considered [Y] but rejected it because [what Y trades away]."
```
---

### [006] The Client-Server Model
```
CLIENT = initiates requests | SERVER = listens & responds
Same machine can be BOTH — client to one system, server to another
Model is ASYMMETRIC: servers always listening; clients connect on demand
Failure propagates UP the chain: DB down → App Server times out → Browser errors

Client-Server (default) → centralized, easy to secure, but server = bottleneck
Peer-to-Peer (rare in interviews) → no bottleneck, hard to secure/coordinate
```
---

### [007] IP, Ports, Sockets
```
IP = WHICH MACHINE | PORT = WHICH PROCESS on that machine | SOCKET = the open connection
Socket = 5-tuple: (source IP, source port, dest IP, dest port, protocol)
Ports let ONE machine run MANY services (web:443, ssh:22, db:5432)
Multiple connections to same server:port are distinguished by different
CLIENT source ports (OS-assigned automatically, invisible to the user)
```
---

### [008] TCP vs UDP
```
TCP vs UDP
─────────────────────────────────────────────────
TCP: connection-oriented, guaranteed+ordered delivery, handshake first, slower
UDP: connectionless, no guarantees, no handshake, faster

3-WAY HANDSHAKE (TCP setup cost)
─────────────────────────────────────────────────
SYN → SYN-ACK → ACK   (1 full round trip before real data flows)

WHEN TO USE WHICH
─────────────────────────────────────────────────
TCP → data must be correct & complete: files, APIs, DB, trading systems
UDP → stale data is harmless, speed matters more: video/voice, gaming, DNS

THE REAL QUESTION (not "is speed important")
─────────────────────────────────────────────────
"Does losing/reordering ONE update cause real harm, or does the
 next update make the old one obsolete anyway?"
Harm → TCP.  Obsolete anyway → UDP.

QUIC (HTTP/3, Topic 010 preview)
─────────────────────────────────────────────────
UDP-based but adds its own reliability layer — skips TCP's handshake
cost while still guaranteeing delivery
```
---

### [009] DNS
```
DNS = translates domain names → IP addresses

WHY HIERARCHICAL (not one giant server)
─────────────────────────────────────────
Root → TLD (.com) → Authoritative — each layer handles a small, delegated slice
Same pattern as sharding: distribute responsibility, not centralize it

RESOLUTION FLOW
─────────────────────────────────────────
"google.com?" → Resolver → Root → TLD → Authoritative → IP returned

CACHING (TTL)
─────────────────────────────────────────
Records cached per TTL — skips the full chain on repeat lookups
Lower TTL before migration → faster propagation, less stale-cache risk
Raise TTL after → fewer lookups, cheaper/faster steady state

RECORD TYPES
─────────────────────────────────────────
A     → domain → IPv4
AAAA  → domain → IPv6
CNAME → domain → another domain (alias)
GeoDNS → different IP per requester location (cheap geo-routing)

PROTOCOL
─────────────────────────────────────────
DNS uses UDP (Topic 008) — tiny, stateless, cheap to retry if lost
```
---

### [010] HTTP/1.1, HTTP/2, HTTP/3
```
HTTP/1.1 vs HTTP/2 vs HTTP/3
─────────────────────────────────────────────────
HTTP/1.1 → TCP, ~6 connections/domain limit, app-level head-of-line blocking
HTTP/2   → TCP, ONE connection, multiplexed binary streams, HPACK header
           compression — fixes app-level blocking, TCP-level blocking remains
HTTP/3   → QUIC (UDP-based), independent per-stream delivery, no HOL blocking,
           faster setup (0-RTT), handshake+TLS bundled together

HEAD-OF-LINE BLOCKING — TWO DIFFERENT LAYERS
─────────────────────────────────────────────────
App-level (HTTP/1.1)   → limited connections force requests to queue
Transport-level (HTTP/2 on TCP) → one lost packet blocks ALL multiplexed
                                   streams sharing that TCP connection

WHY HTTP/3 NEEDED A NEW TRANSPORT (not just new HTTP framing)
─────────────────────────────────────────────────
TCP's ordering guarantee applies to the WHOLE connection — can't be fixed
by changing HTTP's layer again. QUIC replaces TCP itself.

WHEN TO DESIGN AROUND WHICH
─────────────────────────────────────────────────
HTTP/1.1 → legacy support, simple low-resource-count APIs
HTTP/2   → default for modern web apps (many resources)
HTTP/3   → high-latency/lossy networks, mobile, video streaming
```
---

### [011] HTTPS & TLS
```
HTTPS = HTTP + TLS

TLS GUARANTEES (3)
─────────────────────────────────────────────────
Encryption    → data unreadable in transit
Integrity     → tampering detected
Authentication → server identity proven via CA-signed certificate

CHAIN OF TRUST
─────────────────────────────────────────────────
Browser trusts CAs (pre-installed) → CA signs server cert → server presents cert
→ browser verifies → connection proceeds

TLS HANDSHAKE
─────────────────────────────────────────────────
Asymmetric (once) → securely exchange session key
Symmetric (all data) → ~1000× faster, used for everything after

TLS VERSIONS
─────────────────────────────────────────────────
TLS 1.2 → 2 RTT before data flows
TLS 1.3 → 1 RTT (key material sent with ClientHello)
0-RTT   → session resumption, data in first packet (repeat connections only)

TLS TERMINATION DECISION
─────────────────────────────────────────────────
General API / web app   → terminate at LB (simpler, standard)
PCI-DSS / HIPAA         → end-to-end TLS (card/health data must be encrypted
                          everywhere, including internal network)

mTLS
─────────────────────────────────────────────────
Both sides present certs → mutual identity proof
Use for: service-to-service auth in microservices
Tools: Istio, Linkerd (service mesh automates cert management)

PORT REMINDER
─────────────────────────────────────────────────
80 = HTTP (unencrypted)   |   443 = HTTPS (TLS-encrypted)
```
---

### [012] REST API Design
```
TWO CORE RULES
─────────────────────────────────────────────────
1. Resources (nouns) in URLs, HTTP method = the verb
   GET /users/5   not   GET /getUser?id=5
2. Statelessness — no server memory between requests (auth token every call)

HTTP METHODS (Safe? / Idempotent?)
─────────────────────────────────────────────────
GET     read       Safe=Y  Idempotent=Y
POST    create     Safe=N  Idempotent=N
PUT     replace    Safe=N  Idempotent=Y
PATCH   partial    Safe=N  Idempotent=N (usually)
DELETE  remove     Safe=N  Idempotent=Y

IDEMPOTENCY = SAME FINAL STATE, NOT SAME RESPONSE
─────────────────────────────────────────────────
DELETE: 1st call → 200/204, repeat calls → 404 (different responses,
same end state: resource gone). Ties directly to payment retry-safety.

URL CONVENTIONS
─────────────────────────────────────────────────
Plural collection nouns      → /tweets not /tweet
Collection before ID         → /users/{id} not /{id}/users
Nested = ownership           → /users/{id}/tweets
Action → model as resource   → POST /tweets/{id}/likes (not PATCH .../like)

STATUS CODES
─────────────────────────────────────────────────
200 OK | 201 Created | 204 No Content
400 Bad Request | 401 Unauthorized (who are you?)
403 Forbidden (know you, can't do this) | 404 Not Found
409 Conflict | 429 Too Many Requests | 500 Server Error

VERSIONING — default: URL path (/v1/...)
─────────────────────────────────────────────────
Path > Header > Query param (in order of interview-default preference)

PAGINATION — OFFSET VS CURSOR
─────────────────────────────────────────────────
Offset (?offset=20&limit=10)  → breaks on live feeds: insert/delete
                                  shifts row positions → dup/skip results
Cursor (?cursor=id82&limit=10) → anchored to fixed ID, immune to shifts
                                  used by Twitter/Slack/Stripe

DECISION BOX
─────────────────────────────────────────────────
REST    → public API, CRUD-shaped, HTTP caching matters
WebSocket → need real-time bidirectional push
GraphQL → client needs flexible/nested data shapes
gRPC    → internal service-to-service, low latency, strict contracts
```
---

### [013] RPC & gRPC
```
RPC MENTAL MODEL
─────────────────────────────────────────────────
REST → act on a resource:      POST /users/5/tweets
RPC  → call a remote function: client.PostTweet(userId=5, text=...)

gRPC = HTTP/2 (transport) + PROTOBUF (serialization)
─────────────────────────────────────────────────
HTTP/2   → multiplexed streams, no app-level HOL blocking (Topic 010)
Protobuf → binary, schema-defined (.proto), compile-time-checked
           contract, smaller/faster than JSON

FOUR CALL PATTERNS
─────────────────────────────────────────────────
Unary                 → 1 request → 1 response
Server streaming      → 1 request → stream of responses (live prices)
Client streaming      → stream of requests → 1 response (chunked upload)
Bidirectional stream  → both sides stream (live chat)

BROWSER VS NATIVE MOBILE (the real distinction)
─────────────────────────────────────────────────
Browser       → CANNOT speak gRPC directly (no HTTP/2 trailer control
                 via fetch/XHR) → needs grpc-web proxy
Native mobile → CAN speak gRPC directly (Uber, Square do this)
Debuggability → binary payload isn't curl-able — secondary reason
                 teams still pick REST for public APIs

DECISION
─────────────────────────────────────────────────
gRPC → internal service-to-service, low latency, strict typed contracts,
        streaming needed
REST → public API, browser clients involved, human-readable debugging
```
---

### [014] GraphQL
```
PROBLEMS IT SOLVES
─────────────────────────────────────────────────
Over-fetching  → REST returns full object, client needs 2 fields
Under-fetching → REST needs N sequential round trips for nested data
GraphQL fix    → 1 endpoint (POST /graphql), client specifies exact
                  fields+nesting in 1 query, 1 round trip

SCHEMA / TYPES / RESOLVERS
─────────────────────────────────────────────────
Strongly typed schema (like protobuf, but for a data graph)
Each field → backed by a resolver function that fetches that data

THREE OPERATIONS
─────────────────────────────────────────────────
Query        → read   (like GET)
Mutation     → write  (like POST/PUT/DELETE)
Subscription → real-time push (like gRPC server streaming)

THE N+1 PROBLEM MOVES, DOESN'T DISAPPEAR
─────────────────────────────────────────────────
Naive: N posts → N+1 DB queries (1 for posts + 1 per post's commentCount)
Fix: DataLoader/batching — queue per-item requests within a tick,
      fire ONE combined query (WHERE id IN (...)) instead of N queries
Same principle as write-batching/Nagle's algorithm elsewhere

CACHING IS HARDER
─────────────────────────────────────────────────
REST: GET /users/5 → cacheable by URL (CDN/browser, free)
GraphQL: single POST endpoint, variable body → no URL to key on
          → needs its own cache layer (persisted queries, Apollo/Relay)

DECISION
─────────────────────────────────────────────────
GraphQL → many diverse client types (web/iOS/Android/TV) needing
           different data shapes from the same domain (Facebook's case)
REST    → simple CRUD, cacheable reads, public API simplicity
```
---

### [015] WebSockets, SSE, Polling, Long Polling
```
THE REAL-TIME SPECTRUM
─────────────────────────────────────────────────
Short Polling → repeat request on timer; wasted "no" responses; cost = clients × frequency
Long Polling  → server holds request open until data/timeout; near-instant once data exists;
                still re-requests every cycle + many idle open connections at scale
SSE           → ONE persistent connection, server pushes continuously; ONE-DIRECTIONAL
                (server→client only); auto-reconnect built into spec; text only
WebSockets    → HTTP upgrades (101 Switching Protocols) to full-duplex persistent connection;
                BOTH directions, binary or text; needs sticky LB routing at scale

DECISION MAP
─────────────────────────────────────────────────
Latency doesn't matter much        → Short Polling
Moderate need, broad compatibility → Long Polling
Server pushes, client never replies → SSE
True two-way, high-frequency       → WebSockets

THE 101 STATUS
─────────────────────────────────────────────────
Confirms protocol upgrade from HTTP → WebSocket.
Middleboxes that don't understand Upgrade may block/mishandle it —
why wss:// typically runs on port 443 (looks like normal HTTPS)
```
---

### [016] Forward Proxy, Reverse Proxy, API Gateway
```
THE DISTINGUISHING QUESTION
─────────────────────────────────────────────────
"Whose side is this thing standing on — client's or server's?"

FORWARD PROXY (client-side)          REVERSE PROXY (server-side)
──────────────────────────           ──────────────────────────
Hides CLIENT from server             Hides SERVER from client
Corporate filtering, VPNs,           SSL termination, load balancing,
client-side caching                  hiding backend topology, caching

API GATEWAY = reverse proxy + cross-cutting concerns for microservices
─────────────────────────────────────────────────
Centralized auth, rate limiting, routing, transformation, logging
— things a plain reverse proxy does NOT provide
```
---

### [017] Load Balancers
```
LB = specialized reverse proxy distributing traffic across a backend pool
     → solves scaling (Topic 001) + redundancy (Topic 004) at once

L4 vs L7
─────────────────────────────────────────────────
L4 → IP+port only (5-tuple), fast, protocol-agnostic, no content awareness
L7 → understands HTTP (path/headers/cookies), enables TLS termination,
      more overhead. Default for web apps.

ALGORITHMS
─────────────────────────────────────────────────
Round Robin           → equal-capacity servers
Weighted Round Robin  → heterogeneous server pool
Least Connections     → long-lived connections (WebSockets, streaming)
IP Hash               → session affinity without a shared store

HEALTH CHECKS
─────────────────────────────────────────────────
Active  → LB pings /health proactively
Passive → LB observes real traffic; catches functional failures
           (e.g. exhausted DB pool) that active pings MISS

STICKY SESSIONS / IP HASH vs REDIS
─────────────────────────────────────────────────
Sticky/IP Hash → routing-layer trick, session still fragile
                  (pinned to ONE server, lost if it dies)
Redis (shared store) → true statelessness, any server serves any
                  request, +1 hop cost, needs its own infra
Redis is NOT just "a better sticky session" — it removes the need
for affinity entirely.

LB REDUNDANCY (LB itself is now a SPOF)
─────────────────────────────────────────────────
DNS-based failover | Active-passive VIP pair (keepalived/VRRP)
Cloud-managed LB (AWS ALB/NLB) → redundancy handled for you

DECISION
─────────────────────────────────────────────────
L4 → raw throughput, protocol-agnostic (DB poolers)
L7 → web apps, content routing, TLS termination
Tools: HAProxy, Nginx, AWS ALB/NLB, Envoy
```
---

### [018] CDN
```
CDN = distributed network of edge servers (reverse proxies) caching
      content physically close to users — fixes latency that's PHYSICAL,
      not code-optimizable

ROUTING: GeoDNS (Topic 009) sends users to their nearest edge

PUSH vs PULL
─────────────────────────────────────────────────
Pull → lazy, cache miss on first request per region, self-managing (default)
Push → pre-distributed everywhere, zero cold-cache misses, for major launches

CACHE INVALIDATION (same as DNS TTL, Topic 009)
─────────────────────────────────────────────────
TTL expiry     → auto-refresh after N time
Explicit purge → force-remove NOW via invalidation API (critical fixes)
```
---

### [019] Content Compression & Encoding
```
NEGOTIATION
─────────────────────────────────────────────────
Accept-Encoding (client's supported formats) → Content-Encoding (server's choice)

TEXT: gzip (safe default) vs brotli (better ratio, more CPU) — compress ONCE
      at build/deploy for static assets, amortized across millions of requests

IMAGES: lossy (JPEG, small, fine for photos) vs lossless (PNG, pixel-perfect,
        required for legal docs/transparency) vs modern (WebP/AVIF + fallback)

VIDEO CODEC TRADEOFF (not just compression ratio)
─────────────────────────────────────────────────
1. Encode cost   → server CPU/GPU
2. Decode cost   → USER'S device CPU/battery
3. Compatibility → may need fallback (H.264 baseline + newer codec)

WHERE: reverse proxy / CDN layer (Topics 016, 018) — transparent, centralized
```
---

### [020] Storage Engine Fundamentals
```
THE CONSTRAINT: RAM vs DISK SPEED GAP
─────────────────────────────────────────────────
RAM ~100ns | SSD random read ~100-150μs (1000x) | HDD seek ~10ms (100,000x)
→ minimize seeks, maximize sequential I/O — drives everything below

PAGES = fixed-size unit of disk I/O (4KB/8KB/16KB)
─────────────────────────────────────────────────
Tiny query still pulls a FULL page. Random access = many seeks (slow).
Sequential access = adjacent pages, prefetchable (fast).

BUFFER POOL (RAM cache)
─────────────────────────────────────────────────
Reads: buffer pool hit → return from RAM | miss → disk → cache → return
Writes: applied to in-memory page first (dirty), not flushed immediately

WAL (WRITE-AHEAD LOG) — durability without random-write cost
─────────────────────────────────────────────────
Write → WAL entry appended+fsynced (sequential, FAST) → ack to client
      → data page dirty in memory → [later] checkpoint flushes to disk
Crash before fsync → write lost. Crash after fsync → replay WAL, recovered.

WHY STILL FLUSH DATA PAGES (not WAL-replay forever)
─────────────────────────────────────────────────
Unbounded WAL → replay = entire write history = infeasible at scale
Checkpointing → materialized snapshot → recovery only replays SINCE
                 last checkpoint, not from the beginning

Buffer pool (RAM, read speed) ≠ Checkpointing (disk, bounds WAL replay)
— two separate mechanisms, easy to conflate

FORWARD LINKS
─────────────────────────────────────────────────
WAL → ACID Durability (024) | WAL shipping → Replication (039)
Sequential-write principle → LSM-Trees (023), Kafka
```
---

### [021] Relational Databases & SQL
```
RELATIONAL MODEL
─────────────────────────────────────────────────
Tables + rows + columns, related via primary/foreign keys

NORMALIZATION — store each fact ONCE
─────────────────────────────────────────────────
1NF → atomic values, no repeating groups in one column
2NF → no partial dependency on a composite key
3NF → no transitive dependency (non-key depending on non-key)
Default to 3NF; denormalize deliberately (Topic 005) for read speed/sharding

JOINS
─────────────────────────────────────────────────
Cheap on ONE machine (in-memory/page matching)
Expensive once SHARDED (network hop per join)
INNER / LEFT / RIGHT / FULL

SQL = declarative — query planner decides execution (uses Topic 020's
      buffer pool / page internals to decide what's cheap)

SCHEMA ENFORCEMENT
─────────────────────────────────────────────────
Fixed schema + types + constraints, enforced at write time —
opposite of MongoDB's flexible schema (Topic 005)

WHEN TO USE RELATIONAL (extends Topic 005)
─────────────────────────────────────────────────
Clear relationships + integrity matters + frequent joins + ACID > infinite
horizontal write scale → still the DEFAULT starting point
```
---

### [022] Indexing Deep Dive
```
FULL SCAN vs INDEX
─────────────────────────────────────────────────
Full table scan: O(n)          — check every row
B-Tree index lookup: O(log n)   — height stays tiny even at huge scale
                                   (10M rows → ~24 page reads)

CLUSTERED vs SECONDARY (NON-CLUSTERED)
─────────────────────────────────────────────────
Clustered   → row data physically stored in index order; ONE per table; 1 hop
Secondary   → separate structure pointing to row location; MANY per table; 2 hops
              (the "bookmark lookup" cost)

COMPOSITE INDEX — LEFTMOST PREFIX RULE
─────────────────────────────────────────────────
INDEX (A, B) helps: WHERE A=x | WHERE A=x AND B=y
INDEX (A, B) does NOT help: WHERE B=y alone

COVERING INDEX
─────────────────────────────────────────────────
Index contains ALL columns a query needs → index-only scan,
no bookmark lookup to the actual table at all

THE COST SIDE
─────────────────────────────────────────────────
Every index → slower writes (must update on every INSERT/UPDATE/DELETE)
            → more storage
Add when: high cardinality + frequently queried + read-favoring ratio
Avoid when: write-heavy table, low-cardinality column, already over-indexed
```
---

### [023] B-Trees vs LSM-Trees
```
B-TREE vs LSM-TREE
─────────────────────────────────────────────────
B-Tree:    in-place random writes (slow writes), ONE sorted structure (fast reads)
LSM-Tree:  sequential appends only (fast writes), MULTIPLE sorted structures (slower reads)

LSM WRITE PATH
─────────────────────────────────────────────────
Write → WAL (append) + memtable (in-memory, sorted)
Memtable full → flush as new immutable SSTable (sorted, sequential write)

LSM READ PATH
─────────────────────────────────────────────────
Check memtable → check newest SSTable (binary search WITHIN it, it IS sorted)
→ not found → check next SSTable → ... (key may be in an OLDER SSTable)
Cost: O(k × log n) — k = number of SSTables checked, not "no sorting"

COMPACTION
─────────────────────────────────────────────────
Merges multiple SSTables → fewer files to check + removes stale/duplicate/
deleted entries. Background cost that bounds read-side degradation.

BLOOM FILTERS (Topic 089 preview)
─────────────────────────────────────────────────
Per-SSTable structure: quickly says "definitely NOT here" → skip that
SSTable without a disk read

DECISION (extends Topic 005)
─────────────────────────────────────────────────
Write-heavy → LSM-Tree (Cassandra, RocksDB, LevelDB, HBase)
Read-heavy/balanced → B-Tree (Postgres, MySQL/InnoDB)
NOT strictly better either way — tradeoff based on read:write ratio
```
---

### [024] Transactions & ACID
```
ACID
─────────────────────────────────────────────────
Atomicity   → all-or-nothing; WAL/undo log enables rollback of incomplete txns
Consistency → valid state → valid state; schema constraints hold (Topic 021)
              ≠ CAP's Consistency (cross-node agreement, Topic 046) — different concept!
Isolation   → concurrent txns don't interfere (levels detailed in Topic 025)
Durability  → committed = survives crash; THIS IS WAL fsync-before-ack (Topic 020)

WHEN TO USE FULL TRANSACTIONS
─────────────────────────────────────────────────
Money/inventory/anything where partial writes cause real harm → YES
Analytics/logging/event data → often NO, cost > benefit

MECHANISM MAP
─────────────────────────────────────────────────
Atomicity   ← WAL/undo log
Consistency ← constraint checks (Topic 021)
Isolation   ← concurrency control (Topics 026/027)
Durability  ← WAL fsync (Topic 020)
```
---

### [025] Isolation Levels & Anomalies
```
THE ANOMALIES (name them, not the level that allows them)
─────────────────────────────────────────────────
Dirty Read           → read UNCOMMITTED data from another txn
Non-Repeatable Read  → re-read SAME ROW, value changed (other txn committed)
Phantom Read         → re-run SAME QUERY, ROW SET changed (insert/delete)
Lost Update          → two txns read same value pre-commit, both write,
                        one update silently overwritten (read+write not atomic)

FOUR ISOLATION LEVELS (progressively stricter, progressively costlier)
─────────────────────────────────────────────────
                    Dirty  NonRepeat  Phantom  LostUpdate
Read Uncommitted     ✗        ✗         ✗          ✗
Read Committed       ✓        ✗         ✗          ✗      ← Postgres default
Repeatable Read      ✓        ✓         ✗*         ✗      ← MySQL/InnoDB default
Serializable         ✓        ✓         ✓          ✓
(✓ = prevented, ✗ = possible; *Postgres's MVCC impl also blocks phantoms in practice)

WHY NOT ALWAYS SERIALIZABLE
─────────────────────────────────────────────────
Heavier locking (more blocking) OR abort/retry under contention (optimistic)
→ throughput cost. Pick level based on what YOUR business logic tolerates.

LOST UPDATE WALKTHROUGH (bank transfer)
─────────────────────────────────────────────────
A reads balance=100 → B reads balance=100 (still committed, A hasn't written)
→ A withdraws, writes 0, commits → B withdraws (based on ITS OWN read of 100),
writes 0, commits → A's withdrawal LOST, $200 left but balance shows one $100
Fix: Serializable OR explicit row lock (SELECT ... FOR UPDATE) — Topic 026

FORWARD LINKS
─────────────────────────────────────────────────
Locking mechanism → Topic 026 (2PL, Deadlocks)
Snapshot isolation impl → Topic 027 (MVCC)
```
---

### [026] Concurrency Control: Locks, 2PL, Deadlocks
```
LOCK TYPES
─────────────────────────────────────────────────
Shared (S)    → reading, compatible with other S-locks
Exclusive (X) → writing, incompatible with ANY other lock on that row

PREVENTING LOST UPDATE — THE TRAP
─────────────────────────────────────────────────
WRONG: S-lock to read, upgrade to X to write
  → both txns hold S concurrently, both read stale value,
    then BOTH block on upgrade → lock-upgrade DEADLOCK
RIGHT: X-lock AT READ TIME → SELECT ... FOR UPDATE
  → 2nd txn's READ itself blocks until 1st commits (sees NEW value)

TWO-PHASE LOCKING (2PL) — guarantees SERIALIZABILITY
─────────────────────────────────────────────────
Growing phase  → acquire only, release none
Shrinking phase → once you release ONE lock, acquire NONE more
Strict 2PL: hold ALL X-locks until commit/abort (not just shrinking
   phase start) → avoids CASCADING ROLLBACK (dirty read → chain of rollbacks)

DEADLOCKS
─────────────────────────────────────────────────
A holds Row1 wants Row2 | B holds Row2 wants Row1 → both wait forever
Detection: wait-for graph, cycle → abort a VICTIM, app retries
Prevention: fixed global lock-ACQUISITION ORDER → structurally impossible

DETECTION vs PREVENTION — the tradeoff
─────────────────────────────────────────────────
Neither strategy CAUSES more/fewer deadlocks (timing-dependent, not
strategy-dependent). Detection = flexible ordering, pays abort/retry
cost when cycles form. Prevention = zero deadlock risk, but forces a
fixed order → can over-conservatively block txns that'd never deadlock.

COST: more locking = safer, less concurrent → MVCC (027) is the
mostly-lock-free alternative
```
---

### [027] MVCC (Multi-Version Concurrency Control)
```
CORE IDEA
─────────────────────────────────────────────────
Keep MULTIPLE VERSIONS of each row instead of locking.
Readers read the OLD version; writer creates a NEW version elsewhere.
→ physically different data → NEVER need to block each other.
(Writers still conflict with OTHER writers on the same row — not eliminated)

MECHANISM (Postgres)
─────────────────────────────────────────────────
xmin = txn that created this row version
xmax = txn that superseded it (empty = still current)
Transaction takes a SNAPSHOT at start → sees only versions committed
  before its snapshot, hides versions superseded before its snapshot
UPDATE = mark old row's xmax, INSERT a new row version (no in-place edit)

WHY POSTGRES'S REPEATABLE READ BLOCKS PHANTOMS (resolves Topic 025 *)
─────────────────────────────────────────────────
Read Committed  → NEW snapshot EVERY STATEMENT
Repeatable Read → ONE snapshot for the WHOLE TRANSACTION
  → snapshot never advances → no new row can ever appear → no phantoms

MVCC ≠ AUTOMATIC LOST UPDATE PROTECTION
─────────────────────────────────────────────────
Read Committed: UPDATE re-applies against newest commit (EvalPlanQual)
  but naive app code (SELECT, compute in app, UPDATE) can still
  silently lose an update — DB doesn't know app's math was stale
Repeatable Read/Serializable: detects write-write conflict → ERRORS:
  "could not serialize access due to concurrent update" → app must retry
"Just use MVCC" is an INCOMPLETE answer — always name the isolation level

COST: VACUUM
─────────────────────────────────────────────────
Old versions not deleted immediately (still needed by open snapshots)
Background VACUUM reclaims them; falling behind → TABLE BLOAT

MVCC + LOCKING WORK TOGETHER (not alternatives)
─────────────────────────────────────────────────
MVCC → solves reader-writer blocking
Locking (026) → still needed for writer-writer conflicts
```
---

### [028] NoSQL Overview
```
FOUR CATEGORIES
─────────────────────────────────────────────────
Key-Value    → get/put by key, no query lang     → Redis, DynamoDB(KV)
Document     → JSON-like, flexible per-doc schema → MongoDB, Couchbase
Wide-Column  → diff columns/row, write-optimized  → Cassandra, HBase, Bigtable
Graph        → nodes+edges, relationship traversal → Neo4j

RELATIONAL vs NOSQL (extends 005/021)
─────────────────────────────────────────────────
Schema: fixed/write-time      vs  flexible/per-record
Consistency: ACID             vs  often eventual (CAP preview, 046)
Joins: first-class            vs  avoided by design (denormalize)
Scaling: vertical+bolted-on   vs  horizontal from the ground up

WHY NOSQL WRITES SCALE BETTER — actual mechanism
─────────────────────────────────────────────────
LEADERLESS/MULTI-MASTER replication → any node accepts writes
(NOT "the data model is different" — it's the replication architecture)
Relational: single-primary bottleneck for all writes

SCHEMA-ON-WRITE vs SCHEMA-ON-READ
─────────────────────────────────────────────────
Write (relational): structure enforced AT WRITE TIME
Read (document): no enforcement at write; app interprets AT READ TIME
  → 2 docs in same MongoDB collection CAN have different fields

THE TRAP: "write-heavy → MongoDB"
─────────────────────────────────────────────────
Category error — MongoDB(Document) = schema flexibility, NOT write
throughput. Wide-Column (Cassandra/DynamoDB) = the write-heavy answer.

THE BIGGER TRAP: "NoSQL is just more scalable"
─────────────────────────────────────────────────
Not an upgrade — a DIFFERENT TRADEOFF. Gains availability + write
throughput by GIVING UP strong consistency + joins. Name the cost.
```
---

### [029] Wide-Column Stores
```
DATA MODEL
─────────────────────────────────────────────────
Partition Key   → WHICH node(s)/replica set holds this data
Clustering Key  → ORDER of rows within a partition
Columns         → sparse, different rows can have different columns

WRITE THROUGHPUT = TWO COMPOUNDING MECHANISMS
─────────────────────────────────────────────────
1. LSM-Tree engine (023) per node    → fast sequential writes locally
2. Leaderless replication (cluster)  → ANY replica of THAT partition's
                                        replica set accepts writes
                                        (NOT "any node in the cluster")
Lose #1 → random writes, slow. Lose #2 → single-primary bottleneck,
          same outage risk as master-slave relational setups.

TUNABLE CONSISTENCY (Cassandra) — preview of Quorums (050)
─────────────────────────────────────────────────
ONE → fast, weak | QUORUM → majority, balanced | ALL → strong, slow

QUERY-DRIVEN DATA MODELING (vs Relational's model-data-first)
─────────────────────────────────────────────────
Relational: normalize data → joins handle any query
Wide-Column: model QUERIES first → 1 denormalized table PER access
             pattern, app keeps them in sync (no joins exist)
WHY 1 table can't serve 2 patterns: partition key = physical location.
Wrong partition key for a query → scan EVERY partition (unbounded, slow)

HOT PARTITIONS (preview of Shard Key, 043)
─────────────────────────────────────────────────
Low-cardinality/skewed partition key → one replica set overwhelmed,
                                          others idle

DECISION
─────────────────────────────────────────────────
Fits: known/fixed access patterns, massive writes, horizontal scale
Doesn't fit: ad-hoc queries, cross-entity transactions/joins, strong
             consistency required
```
---

### [030] Document Stores (MongoDB)
```
BUILDS ON 028's schema-on-read tradeoff. Key differentiators:

NESTING — documents support arrays/sub-documents; Wide-Column stays FLAT
  → fits naturally hierarchical entities (product+variants, nested prefs)

FLEXIBLE SECONDARY INDEXING — index ANY field, unlike Wide-Column's
  rigid partition-key-first-only access. Fits when query patterns are
  only MOSTLY known upfront (not rigidly fixed) — costs some write
  throughput vs a leaderless Wide-Column store.

EMBED vs REFERENCE — the core MongoDB modeling decision
─────────────────────────────────────────────────
Embed     → child always read WITH parent, BOUNDED size (addresses)
Reference → child LARGE/unbounded/independently queried (orders)
            → needs 2nd query ($lookup), not a real join

REPLICATION — MongoDB is NOT leaderless (unlike Cassandra!)
─────────────────────────────────────────────────
Replica set = ONE primary (all writes) + secondaries (replicate,
  read-serving). Primary dies → election. Still single-writer at
  any moment — caps write throughput below a leaderless Wide-Column store.
Sharding (shard key) = horizontal scale, same hot-shard risk as 029.

QUICK COMPARISON
─────────────────────────────────────────────────
              Relational      Document         Wide-Column
Structure     flat/normalized  nested/flexible  flat/sparse
Query flex    High (joins)     Medium (2nd idx) Low (PK-first only)
Write ceiling Lowest (1 leader) Medium(1/shard) Highest (leaderless)
Replication   Leader-follower  Leader-follower  Leaderless
```
---

### [031] Choosing a Database
```
THE FRAMEWORK — 6 QUESTIONS, IN ORDER
─────────────────────────────────────────────────
1. Access pattern: known/fixed vs ad-hoc/evolving?
2. Read:write ratio? (003)
3. Relationships/joins needed?
4. Consistency: strong vs eventual tolerable?
5. Schema shape: flat / nested / wide-sparse?
6. Scale ceiling: will 1 machine ever be insufficient?

DECISION TREE
─────────────────────────────────────────────────
Joins+strong consistency+moderate scale     → Relational (Postgres)
Massive writes+known pattern+eventual OK    → Wide-Column (Cassandra)
Nested/evolving+mostly-known queries        → Document (MongoDB)
Simple ultra-fast key lookups                → Key-Value (Redis)
Relationship traversal IS the query          → Graph (Neo4j)

POLYGLOT PERSISTENCE — real systems use MULTIPLE DBs
─────────────────────────────────────────────────
e.g. e-commerce: Postgres(orders) + Redis(cart) +
     Elasticsearch(search) + S3(images)
TRAP: knowing the principle ≠ applying it under pressure —
      instinct can still default to "1 DB for everything"

JUSTIFICATION FORMAT (extends 005)
─────────────────────────────────────────────────
"For [data/pattern], I'll use [X] because [property].
 Considered [Y], rejected because [Y's cost]. Matters because [impact]."

COMMON TRAP: familiarity/hype over requirement-match
─────────────────────────────────────────────────
"MongoDB because flexible" when need = write throughput (wrong)
"Cassandra because scales" when need = joins (wrong)
→ ALWAYS name the specific property needed BEFORE naming a DB

BEYOND DB CHOICE: some systems' hardest problem isn't storage
─────────────────────────────────────────────────
e.g. collaborative editor → real-time sync (WebSockets, 015) +
     conflict resolution (CRDTs/OT, 057) — DB just persists
```

### [032] Caching Fundamentals
```
WHAT: fast, small copy of hot data in front of a slower source
      of truth. Bet: 80/20 rule (hot set << total data), driven
      by locality of reference (temporal + spatial).

LAYERS (user → truth): browser → CDN → reverse proxy →
  app-local → distributed (Redis/Memcached) → DB buffer pool → disk

HIT RATIO = hits / (hits + misses) — THE key cache metric
  e.g. 20ms DB / 1ms hit @ 80% hit rate → avg = 4.8ms

WHY A CACHE HIT BEATS EVEN A GOOD INDEXED QUERY
─────────────────────────────────────────────────
NOT just "RAM > disk" (buffer pool is already RAM!)
Real reason: DB query still pays parsing + locking +
MVCC visibility checks (027) + WAL bookkeeping.
Cache = hashmap lookup by key. Skips all of it.

INVALIDATION — the actual hard problem
─────────────────────────────────────────────────
TTL: auto-expire after N sec. Bounds staleness, doesn't kill it.
Explicit invalidation: delete/update cache on write. Immediate,
  but every write path must remember to do it.
DISPLAY read (browsing) ≠ TRANSACTIONAL read (checkout) —
  same stale data can be fine for one, unacceptable for other.

GOOD CANDIDATES                BAD CANDIDATES
─────────────────────────────────────────────────
Read-heavy/write-light         Write-heavy
Expensive to compute           Needs read-your-own-write
Tolerates staleness            Huge + rarely accessed
→ cart fails 2 bad criteria at once (≈1:1 R:W + RYOW)

CACHE STAMPEDE (thundering herd)
─────────────────────────────────────────────────
Hot key expires → 1000s of concurrent misses → hammer DB at once
Fix: jittered TTLs, or lock so only 1 request refills

WHEN TO CACHE
─────────────────────────────────────────────────
Read-skewed + hot-set-small + staleness OK + DB is bottleneck
→ else: don't add complexity for no measured win
```

### [033] Caching Patterns
```
CACHE-ASIDE (lazy loading) — the default
─────────────────────────────────────────────────
Read miss → app queries DB → app populates cache
Write     → app writes DB → app DELETES cache entry (not overwrite —
            avoids a race). Skip the delete and the next read is a HIT
            returning the stale value until TTL.
DB always source of truth. No data-loss risk.

WRITE-THROUGH
─────────────────────────────────────────────────
Write → cache AND DB synchronously, ack after both
Always fresh, but 2x write latency. No data-loss risk.

WRITE-BEHIND (write-back)
─────────────────────────────────────────────────
Write → cache only, ack immediately, DB flushed async/batched
Fastest writes, reduced DB load, but DATA LOSS if cache crashes
before flush.

PICK BY DATA TYPE, NOT ONE SYSTEM-WIDE CHOICE
─────────────────────────────────────────────────
Product catalog         → cache-aside
User settings/prefs     → write-through (needs instant read-after-write)
View counters/analytics → write-behind (loss-tolerant, write-heavy)
```
---

### [034] Eviction Policies
```
LRU (default) — evict least-recently-ACCESSED item
─────────────────────────────────────────────────
O(1) via HashMap(find) + Doubly-Linked-List(reorder/evict)
Hashmap alone CANNOT do this — no ordering, would need O(n) scan
Exploits temporal locality directly. Redis default.

LFU — evict lowest access COUNT
─────────────────────────────────────────────────
Blind spot: stale popularity. Old viral item (10k hits, now cold)
outlasts a currently-active item (50 hits) — WRONG call.
Needs counter + decay to fix. More complex, marginal gain over LRU.

FIFO — evict oldest-INSERTED item
─────────────────────────────────────────────────
Simplest (just a queue), ignores access pattern entirely.
Rarely chosen when LRU is available.

TTL ≠ EVICTION POLICY — different axis
─────────────────────────────────────────────────
TTL = staleness (time-based, fixed clock from insertion by default)
Eviction = memory pressure (space-based, which key to remove when full)
STANDARD TTL DOES NOT REFRESH ON READ — hot item still expires at
TTL mark unless sliding/refresh-on-read TTL explicitly built (GETEX)

"CACHE FILLS UP" = global capacity event across MANY DIFFERENT keys,
NOT this one item being re-read (re-read = same slot, no new space)
```
---

### [035] Cache Problems (Stampede, Penetration, Avalanche)
```
DISTINGUISH BY TRIGGER (all 3 end in "DB gets hammered")
─────────────────────────────────────────────────
PENETRATION: key exists in NEITHER cache NOR DB — never populates, ever
STAMPEDE:    ONE hot key expires → 1000s of concurrent misses on IT
AVALANCHE:   MANY keys expire together, OR whole cache cluster dies

PENETRATION FIX
─────────────────────────────────────────────────
Cache the negative result (null/"NOT_FOUND", short TTL)
Bloom filter in front of DB — ONE-SIDED error:
  "might exist" (false positive OK) / "definitely NOT" (never false neg)
  → safe hard gate, never wrongly blocks a real key

STAMPEDE FIX
─────────────────────────────────────────────────
Mutex/lock: 1st miss queries DB, others WAIT for it (N DB calls → 1,
            but waiters are blocked — can itself bottleneck)
Logical/soft expiration: serve stale value NOW + refresh in background
            → nobody waits, better than mutex

AVALANCHE FIX (2 different causes!)
─────────────────────────────────────────────────
Cause: mass simultaneous TTL expiry → Fix: JITTER every TTL
       (base + random(0,N), not same TTL for a whole warmed batch)
Cause: cache cluster outage        → Fix: HA/replicated cache cluster
       + circuit breaker in front of DB + multi-tier caching (L1 local)

TRAP: don't reach for 1 fix (lock/jitter/bloom) for all 3 —
      match the fix to the STATED trigger
```
---

### [036] Distributed Caching with Redis/Memcached
```
REDIS DATA STRUCTURES (the real differentiator over plain KV)
─────────────────────────────────────────────────
STRING (+INCR/DECR atomic) · LIST (queues/feeds) · SET (membership)
HASH (object fields in one key) · ZSET (ranked, O(log n) — leaderboards,
rate limiters, anything ordered by a score)

REDIS vs MEMCACHED
─────────────────────────────────────────────────
Memcached: pure KV, multi-threaded, no persistence, no clustering — simplest
Redis: rich structures, single-thread/core (free atomicity), optional
       persistence, built-in clustering + replication, pub/sub, scripting
Redis is fast enough to serve AS A CACHE — NOT fast/durable enough to
BE a database. Real source of truth stays in a real DB.

PERSISTENCE
─────────────────────────────────────────────────
RDB = periodic snapshot (fast restart, loses since-last-snapshot data)
AOF = write log (durable, slower restart)
Both together = common real setup. STILL not ACID durability.

CLUSTERING
─────────────────────────────────────────────────
16384 fixed hash slots, slot = CRC16(key) % 16384
Each shard = primary + replicas (HA per shard)
Multi-key atomicity requires same slot → use hash tags {user123}:field

SHARP EDGES
─────────────────────────────────────────────────
Single-thread per instance → one slow command (KEYS *, big SORT) blocks all
Cross-shard multi-key ops are NOT atomic without hash tags
```
---

### [037] Cache Consistency & Invalidation
```
ORDER MATTERS
─────────────────────────────────────────────────
WRONG: delete cache → update DB → guaranteed staleness window
RIGHT: update DB → delete cache → narrower, but NOT zero, residual race

RESIDUAL RACE MITIGATIONS
─────────────────────────────────────────────────
Delayed double-delete: delete again after ~500ms-1s
Short TTL: self-heals any stale value that sneaks through
Versioned/CAS writes: reject overwriting cache with an older version (most robust)
Write-around: skip caching on write entirely, let next read repopulate normally

MULTIPLE CACHE COPIES
─────────────────────────────────────────────────
L1 (per-server local, NOT a node of the distributed cluster) + L2 (shared
distributed) + CDN edges = independent copies, structurally separate
One DELETE only clears one copy → need invalidation BROADCAST (pub/sub, CDN purge API)

THE BIG PICTURE
─────────────────────────────────────────────────
"Do multiple copies agree on current state?" = the same question
distributed consistency (048) and replication lag (040) answer.
Cache invalidation is a small instance of that general problem.
```
---

### [L001+L002] OOP Fundamentals + SOLID (LLD Session 1/6)
```
OOP 4 PILLARS
─────────────────────────────────────────────────
ENCAPSULATION: hide STATE, enforce invariants — "who can touch my data"
ABSTRACTION:   hide COMPLEXITY behind simple interface — "what to use me"
INHERITANCE:   is-a. Overused where has-a (composition) fits better (L007)
POLYMORPHISM:  same call, different runtime behavior (override) or
               different compile-time resolution (overload)
               → THE mechanism that makes Open/Closed possible

SOLID
─────────────────────────────────────────────────
S — Single Responsibility: 1 class = 1 reason to change
    (Order calc-total + save-to-db → split into Order + OrderRepository)
O — Open/Closed: extend without editing existing code
    (if/else on type → interface + polymorphism, new class ≠ touch old code)
L — Liskov Substitution: subclass must honor PARENT'S FULL CONTRACT
    (Square extends Rectangle breaks independent width/height — is-a
    grammatically, but NOT behaviorally substitutable)
I — Interface Segregation: small focused interfaces, not 1 fat one
    (Worker{work,eat} forces Robot to stub eat() → split Workable/Eatable)
D — Dependency Inversion: depend on ABSTRACTIONS not concretions
    (OrderService should depend on NotificationSender interface, not
    `new GmailSender()` directly) → DI (L014) is the TECHNIQUE for this

TRAP: SOLID letters aren't independent —
  O needs polymorphism (L001), D needs abstraction (L001),
  L is the formal correctness-check on an L001 inheritance choice
```
---

### [038] Vertical vs Horizontal Scaling
```
VERTICAL (up)   : bigger machine. Simple, no cross-node consistency issue.
                  Hard ceiling, single point of failure.
                  COST CURVE WORSE THAN LINEAR — bigger instances cost >2x for 2x capacity.
HORIZONTAL (out): more machines. Near-unlimited, redundancy built in.
                  Costs: network calls, partial failure, consistency BETWEEN NODES.

LAYER MATTERS
─────────────────────────────────────────────────
App/web tier (stateless) → horizontal is CHEAP (LB + more instances)
DB/storage tier (stateful) → horizontal is the HARD problem (→ Topics 039-043)

RULE: scale vertically until a real ceiling forces horizontal — not by default preference.
Real example: Stack Overflow ran huge vertically-scaled boxes for years — not everyone
must go horizontal on a fixed timeline.
```
---

### [039] Replication
```
WHY REPLICATE
─────────────────────────────────────────────────
Availability · Read scaling (often the PRIMARY reason) · Geo-locality · DR

TOPOLOGIES
─────────────────────────────────────────────────
Leader-Follower: one write path, N read replicas — default for relational DBs
Multi-Leader: multiple write-accepting nodes, per-region — needs conflict handling
Leaderless: any node accepts writes, reconciled via quorums (Cassandra/DynamoDB)

SYNC vs ASYNC (the core interview tradeoff)
─────────────────────────────────────────────────
Sync: leader waits for follower ack → no data loss, but +1 round-trip latency,
      can stall on a slow follower
Async: leader acks immediately → fast, but leader death before replication
       = ACKNOWLEDGED WRITE LOST
Semi-sync: wait for ONE follower, async to the rest — the common real compromise

FOLLOWERS ARE FOR
─────────────────────────────────────────────────
Read-scaling (often day-one reason) · failover target · isolated analytics load

SETS UP NEXT
─────────────────────────────────────────────────
Async replication → followers can fall behind → Replication Lag (Topic 040)
```
---

### [040] Replication Lag & Read-Your-Writes
```
WHAT IT IS: variable delay, leader-write → follower-visible. NEVER fixed.

CLASSIC ANOMALY: user writes (leader) → reads own data (lagging follower)
                 → looks MISSING

THREE NAMED GUARANTEES (each fixes ONE anomaly)
─────────────────────────────────────────────────
Read-Your-Writes: see your OWN writes → route to leader briefly, or to the
                  replica that got the write
Monotonic Reads: never go BACKWARDS → sticky-route a user to the SAME replica
Consistent Prefix Reads: causally-ordered writes stay ordered (shards/multi-leader)

APPLY TARGETED, NOT GLOBAL — fix only the reads that need it

COSMETIC vs CORRECTNESS STALENESS (the sharper test)
─────────────────────────────────────────────────
Cosmetic: stale value DISPLAYED, self-resolves, harmless (tweet not showing)
Correctness: stale value ACTED ON, consequence OUTLIVES the lag —
  duplicate charge (payment-status retry), oversold item (stock check),
  message delivered to a blocker (block-list check), rate-limit bypass
```
---

### [041] Partitioning & Sharding
```
WHY: Replication can't fix WRITE throughput or STORAGE capacity —
  all writes still hit 1 leader, that leader's disk holds ALL data.
  Sharding = split the DATA ITSELF across machines.

PARTITIONING + REPLICATION = ORTHOGONAL, COMPOSED TOGETHER
─────────────────────────────────────────────────
Sharding    → solves: storage capacity, write throughput
Replication → solves: availability, read scaling
EACH SHARD is itself a leader-follower replica set.
No per-shard replication = each shard is a NEW single point of failure.

3 STRATEGIES
─────────────────────────────────────────────────
RANGE-based (A-M / N-Z):  + efficient range queries
                           - hot-spotting (timestamp keys → latest shard hot)
HASH-based (hash(k)%N):    + even distribution, no hot-spot from skew
                           - range queries expensive (query ALL shards)
                           - changing N reshuffles ~ALL keys → Consistent
                             Hashing (042) fixes this
DIRECTORY-based (lookup):  + flexible rebalancing (update map, not formula)
                           - lookup service = new SPOF/bottleneck

SHARDING COSTS
─────────────────────────────────────────────────
Cross-shard joins = network calls (005)
Cross-shard transactions = need 2PC (054) / Saga (055), not free ACID
Hot partitions can STILL happen even with hashing (skewed key value)
Rebalancing = hard, live data movement (044)

TRAP: crediting per-shard replication with read-scaling ONLY —
      its PRIMARY job is availability (no SPOF per shard)
```
---

### [R01] Redis — Consolidated Module

> 📦 Consolidated 2026-08-31, **not yet taught.** Full lesson:
> [Topics/R01_Redis_Consolidated_Module.md](Topics/R01_Redis_Consolidated_Module.md) ·
> Quick revision: [Revision/Revision_R01_Redis.md](Revision/Revision_R01_Redis.md)
> Supersedes nothing — extends [036]'s Redis-as-cache treatment to all of Redis.

```
MODEL     one fast clerk · one clipboard · differently-shaped boxes · RAM · room can burn down
RULE      fast enough to serve AS a cache/coordination layer — NOT durable enough to BE the DB
WHY FAST  RAM · no query planner · single-threaded EXECUTION (free atomicity, no locks)
          · I/O threads since 6.0 (network only — the guarantee is unchanged)
NUMBERS   0.1–1 ms · 50–100k ops/sec/instance (500k–1M+ pipelined) · 16,384 slots
          · HLL ≤12 KB @ 0.81% error · keep nodes ≤25–50 GB (fork/failover/resync)

STRUCTURE → USE CASE
─────────────────────────────────────────────────
String  SET k v EX ttl NX · INCR → cached blob · counters · rate limit · LOCK · idempotency
Hash    HSET · HINCRBY          → SESSIONS · carts · per-field object updates
List    LPUSH / BRPOP           → simple job queue · capped activity feed
Set     SADD · SISMEMBER · SINTER → uniqueness · tags · mutual friends · dedup
ZSET    ZADD · ZREVRANGE · ZREVRANK → LEADERBOARDS · sliding-window limiter · delayed queue
                                      · presence · time-ordered feeds   ← the workhorse
Stream  XADD · XREADGROUP · XACK → queue WITH ack + redelivery ("Kafka-lite")
Bitmap  SETBIT · BITCOUNT       → daily-active-users (1 bit/user)
HLL     PFADD · PFCOUNT         → unique counts at scale, approximate
GEO     GEOADD · GEOSEARCH      → "near me"

CACHING (Redis layer over 032–037)
─────────────────────────────────────────────────
cache-aside: GET → miss → DB → SET EX ttl ; write: DB then DEL (never overwrite)
maxmemory-policy DEFAULT = noeviction → WRITES FAIL. Pure cache → allkeys-lru.
TTL does NOT refresh on read (GETEX opts in) · expiry = lazy + active sampling
UNLINK > DEL for big keys · jitter TTLs on bulk warm
stampede→SET NX EX mutex / logical expiry · penetration→negative cache + BF.EXISTS
avalanche→jitter + HA + circuit breaker
HOT KEY → L1 cache / key splitting / replicas / CDN.  SHARDING DOES NOT HELP.

BEYOND CACHING (where interviews live)
─────────────────────────────────────────────────
rate limit  String INCR (fixed) | ZSET (sliding) | Hash+Lua (token bucket) — SHARED counter
lock        SET res <uuid> NX PX ttl + Lua compare-and-delete release
            TTL mandatory · unique value mandatory · atomic release mandatory
            efficiency lock OK · correctness lock → fencing token / etcd-ZK / idempotency
session     Hash + TTL → app servers become STATELESS (not "better sticky sessions")
counters    INCR, flush to DB (write-behind — crash loses the un-flushed delta)
leaderboard ZSET: ZREVRANGE (top-K) + ZREVRANK (my rank), both server-side O(log n)
pub/sub     fire-and-forget, at-most-once — offline subscriber LOSES the message
streams     XADD/XREADGROUP/XACK + pending list + XCLAIM redelivery
queue       List (simple, lossy on worker crash) | Stream (ack + redelivery)
idempotency SET idem:{key} … NX EX — nil reply means duplicate
presence    SET presence:{u} 1 EX 30, or ZADD online <ts> {u} if you need the LIST
geo         GEOSEARCH … BYRADIUS … ASC COUNT n

DISTRIBUTED
─────────────────────────────────────────────────
replication COPIES · Sentinel PROMOTES (HA, no shards) · Cluster SPLITS + promotes
  → Sentinel and Cluster are ALTERNATIVES, never layered
Replication is ASYNC → an ACKNOWLEDGED write can be LOST on failover
  WAIT reduces the window, never removes it · min-replicas-to-write bounds the loss
Replicas scale READS only (stale) · writes scale ONLY by sharding
NEVER read locks or rate-limit counters from a replica
Cluster: slot = CRC16(key) mod 16384 · multi-key ops need SAME SLOT → hash tags {user:1}:*

PERSISTENCE
─────────────────────────────────────────────────
RDB  = fork+snapshot   → fast restart, lose MINUTES, fork latency + COW memory spike
AOF  = write log       → appendfsync always | EVERYSEC (default, lose ~1s) | no
Run BOTH. RESTARTABLE ≠ DURABLE. Cold restart = 100% miss = avalanche.

ATOMICITY / CONCURRENCY
─────────────────────────────────────────────────
every single command atomic (one thread, to completion)
MULTI/EXEC : no rollback on runtime errors, no read-then-branch. Isolation only.
WATCH      : optimistic CAS — EXEC returns nil if changed, CALLER retries
Lua EVAL   : atomic read-branch-write. Keep short. Same slot in Cluster.
pipelining ≠ transaction (throughput only)
App-side GET→modify→SET = LOST UPDATE race → use INCR/HINCRBY/WATCH/Lua

VS ALTERNATIVES
─────────────────────────────────────────────────
Memcached  simpler pure-KV, multi-threaded, no persistence/clustering
Postgres   durable · ACID · joins · ad-hoc queries · cheap per GB
Kafka      ON-DISK, long retention, full replay, partition parallelism, huge throughput
RabbitMQ   routing topologies, per-message acks, DEAD-LETTER QUEUES, priorities
etcd/ZK    consensus-backed CORRECTNESS locks
TRAP: "Redis Pub/Sub is like Kafka" — Streams is the Kafka-shaped one; Pub/Sub loses messages

FAILURE
─────────────────────────────────────────────────
no HA → avalanche · failover → lost acked writes + lock re-acquisition
maxmemory → errors (default) or eviction · hot key → one shard saturates
KEYS */big DEL/long Lua → blocks EVERY client · fork on big dataset → latency spike
cold restart → 100% miss
ALWAYS STATE: fail open or fail closed, per use case

ALWAYS SAY  which structure · what TTL · what happens when it dies · fail open/closed
NEVER SAY   "Redis can be the database" · "add shards for the hot key"
            "Pub/Sub is like Kafka" · "MULTI/EXEC rolls back"
```
---

### [042] Consistent Hashing
```
PROBLEM: naive hash(key) % N reshuffles almost ALL keys when N changes

THE RING: keys AND nodes hashed onto same circular space (0 to 2^32-1)
Key belongs to FIRST node found walking CLOCKWISE from its hash position

WHY IT WORKS: add/remove ONE node → only ~1/N of keys move (the ones
"local" to that node's slice) — everyone else untouched

VIRTUAL NODES (not optional in practice)
Each physical node placed at MANY (100-200+) INDEPENDENTLY HASHED points
→ balance comes from LAW OF LARGE NUMBERS over many random points,
  NOT from deliberate even spacing (which needs future positions known)
→ also spreads rebalancing load across many nodes, not one

DOESN'T SOLVE: hot KEYS (→ 043) · actual data-migration mechanics (→ 044)
              · replication (→ 039, separate decision, often combined:
                replicate to next N nodes clockwise)

RELATED: Redis Cluster's 16384 fixed hash slots (036) — same goal,
         simpler/more constrained variant vs a continuous ring
```
---

### [043] Choosing a Shard Key
```
FOUR CRITERIA
─────────────────────────────────────────────────
1. High cardinality — enough distinct values to spread across N shards
2. Even ACCESS distribution — not just even value distribution
3. Aligns with the DOMINANT query — that query should hit ONE shard
4. Avoid monotonic key + RANGE partitioning together (hash removes this)

THESE CAN CONFLICT — prioritize the DOMINANT query
─────────────────────────────────────────────────
e.g. TinyURL: user_id has good cardinality/distribution but fails to
match the dominant query (short_code→long_url) — wrong choice anyway.
Serve secondary query patterns via a separate index/table instead.

WORKED EXAMPLE — TinyURL: shard by short_code, NOT user_id
─────────────────────────────────────────────────
short_code: high cardinality + matches the ONLY real query (redirect)
user_id: would ease "list my URLs" but wrecks the hot redirect path
         into a scatter-gather

SHARD KEY ≠ HOT-KEY PROTECTION (same boundary as 042)
─────────────────────────────────────────────────
Even a perfect shard key can't stop ONE viral value from overloading
its shard. CACHING solves that, not a better shard key.
```
---

### [044] Rebalancing & Resharding
```
CONSISTENT HASHING (042) decides WHICH keys move.
REBALANCING = actually moving the bytes, live, no downtime.

2 ORGANIZING APPROACHES
─────────────────────────────────────────────────
Fixed over-partitioning (MongoDB chunks, Kafka): pre-split into MANY
  more partitions than nodes → rebalance = reassign WHOLE partitions
Dynamic partitioning: split when too big / merge when too small
  (B-tree-like) → adapts to data volume, more complex logic

LIVE MIGRATION MECHANICS
─────────────────────────────────────────────────
1. New node assigned a partition/range
2. Background bulk-copy from current owner → new owner
3. CURRENT OWNER STAYS AUTHORITATIVE during the copy (no downtime)
4. Catch up writes that landed DURING the copy
5. Atomic cutover once new owner fully caught up
6. Cleanup old copy

COPY SOURCE ON NODE FAILURE — surviving replica, NEVER the dead node
─────────────────────────────────────────────────
Dead node = unreachable = can't be a copy source, period.
Copy comes from the OTHER replicas that already held the data
(replication factor > 1, Topic 041) → restores RF back to normal.
No replication on that shard = data genuinely GONE till node returns.

GUARDRAIL: DON'T MAKE REBALANCING FULLY AUTOMATIC
─────────────────────────────────────────────────
15s GC pause on Node7 (500GB) → automatic rebalance = massive
unnecessary copy load on 9 healthy nodes, then Node7 comes back fine.
FIX: grace period (e.g. 5 min sustained down) or operator confirm
     before triggering a large rebalance.
```
---

### [098] Unique ID Generation (Snowflake, ULID)
```
WHY: sharding (041-044) breaks single auto-increment counter —
     1 shared counter across shards = the exact bottleneck sharding
     was meant to eliminate.

4 COMPETING PROPERTIES: unique, decentralized, sortable, compact
  — no single approach maximizes all 4

RANDOM UUID v4 — 122 random bits (6 reserved for version/variant)
  Collision: birthday paradox, 2^122 space → need ~2^61 UUIDs for
  50% collision chance. Negligible in practice.
  COST: fragments B-TREE inserts (022/023) — random insert point,
  not sortable, 128 bits = bigger than a 64-bit int.

SNOWFLAKE — 64 bits: [41 timestamp][10 machine][12 sequence]
  Decentralized AFTER one-time worker-ID assignment (not per-ID!)
  TIMESTAMP FIRST (not machine ID) → GLOBAL time-sortable:
    machine-ID-first would only sort WITHIN one machine's own stream
    (numeric order dominated by which machine, not when → breaks
    global chronological order across machines)
  CLOCK RISK: NTP step-correction can jump clock BACKWARD →
    reused timestamp → possible duplicate/out-of-order ID.
    Fix: track last-used timestamp, wait or error if clock regresses.

ULID — 128 bits: [48 timestamp][80 randomness]
  Like Snowflake (timestamp-first, sortable) but NO machine-ID field
  → ZERO coordination of any kind (not even startup worker-ID)
  Cost: bigger than Snowflake (128 vs 64 bits)

RANGE/BLOCK ALLOCATION — central service hands out ID RANGES
  (not single IDs) → reduces (not eliminates) coordination freq.
  Flickr/Instagram-style "ticket servers."

DECISION
─────────────────────────────────────────────────
No sharding, need order+simple    → auto-increment/sequence
Sharded, decentralized+compact+sortable → Snowflake
Sharded, decentralized+ZERO coordination, size less critical → ULID
Reduce (not eliminate) central coordination → range allocation
```
---

### [CS001] TinyURL / URL Shortener
```
ESTIMATION: 100M new URLs/mo → ~3.5M/day → ~40 write/s, ~4K read/s (100:1),
            ~10GB/mo → ~600GB/5yr storage

API: POST /urls {long_url, alias?, expiry?} → 201 {short_url} / 409 conflict
     GET /{short_code} → 302 Found, Location header (NOT 301 — analytics +
     immediate expiry/update visibility > browser/CDN caching efficiency)
     404 not found (410 Gone = more precise for expired)

DB: DynamoDB (PK=short_code) over Postgres — pure KV lookup, no joins ever
    needed, eventual consistency = cosmetic staleness (self-resolving),
    native horizontal write-scaling. Postgres WOULD work at today's scale —
    chose DynamoDB because it matches the access shape, not because forced to.

ID GENERATION: Snowflake [timestamp|machine ID|sequence], base62-encoded
  (URL-safe, no escaping unlike base64's +/=). Auto-increment REJECTED —
  contradicts the decentralized DB already chosen. UUID v4 REJECTED — not sortable.
  Custom alias uniqueness: DynamoDB conditional write
  (ConditionExpression: attribute_not_exists) — atomic check+write, ZERO race
  window (stronger than relational SELECT-then-INSERT).

ARCHITECTURE: Client → CDN (short TTL, viral-spike protection ONLY) → LB →
  App servers → Redis (cache-aside, READ path only — writes skip cache
  entirely since URL mappings are immutable, no invalidation race exists) →
  DynamoDB (sharded by short_code + per-shard replicas)

FAILURE HANDLING:
  Redis node dies → need SHARDING (capacity) AND REPLICATION (availability) —
    sharding alone does NOT survive a node dying
  DynamoDB shard unavailable → data comes from a SURVIVING REPLICA, never the
    dead node itself; needs replication factor >1; grace period before
    triggering rebalance (avoid overreacting to a transient blip)
  LB dies → managed cloud LB (self-healing) or DNS failover / floating VIP+VRRP

MONITORING: p99 latency, error rate, traffic vs capacity, saturation, CACHE
  HIT RATIO (leading indicator), per-link clicks (viral detection), per-KEY
  miss concentration (precise stampede signal — ≠ aggregate traffic)

SECURITY (the TinyURL-specific one): malicious URL/phishing screening before
  shortening + periodic re-scan — a shortener hides the destination, a
  natural phishing vector. Also: open redirect is this system's whole
  purpose, named explicitly. Snowflake IDs are sortable but NOT
  cryptographically unguessable (caveat if unlisted-link privacy mattered).
```
---

### [071] Rate Limiting & Throttling
```
WHY: every system has a capacity ceiling (003) — rate limiting enforces
     "no single client exceeds their fair share."
ENFORCE AT: client (advisory only, don't trust) → API Gateway (standard,
     centralizes once) → per-service (granular, needs shared state)

MULTI-SERVER TRAP: per-server in-memory counter → effective limit =
  N_servers × limit (10 servers × 100/min = 1000/min!) — MUST share
  state (Redis) across servers for the limit to mean anything.

5 ALGORITHMS
─────────────────────────────────────────────────
FIXED WINDOW      : count/window, reset at boundary. simple.
                    FLAW: ~2x limit can pass in a burst AT the boundary
SLIDING WINDOW LOG: log every timestamp, count in trailing window.
                    Accurate, no boundary flaw. Memory-expensive.
SLIDING WINDOW CTR: weight prev window's count by overlap % + current
                    window count. Good accuracy, LOW memory. Common.
TOKEN BUCKET      : bucket refills at rate R, each req spends 1 token.
                    ALLOWS BURSTS up to capacity, avg rate = R long-term.
LEAKY BUCKET      : requests queue, processed (leak) at fixed rate R.
                    NO BURSTS EVER — smooths everything to constant R.

TOKEN vs LEAKY (classic interview Q): burst-TOLERANT vs burst-ELIMINATING
  — not "better/worse", different goals (legit-burst-friendly UX vs
  protecting a downstream that truly can't handle ANY burst)

ATOMICITY: check-then-increment MUST be atomic (026's race pattern) —
  Redis INCR (single op) or Lua script for compound token-bucket logic.
  Non-atomic = 2 concurrent reqs both read count=9(limit10), both pass.

429 RESPONSE: Retry-After, X-RateLimit-Limit/Remaining/Reset headers
  → lets well-behaved clients back off correctly (ties to 069)

GRANULARITY: per-user/API-key (precise, needs auth) > per-IP (weak,
  NAT-shared or defeated by IP rotation) > global
```
---

### [CS003] Rate Limiter (compressed-track Case Study #2)
```
SCALE: 100M DAU × 50 calls = 5×10^9/day → ~58K avg, ~250K peak checks/s
STATE: 100-200 B/active client → 10-20 GB (TTL'd — only ACTIVE clients)
QPS FORCES CLUSTER, NOT MEMORY: 250K vs ~50-100K/node; each check is a WRITE
  → 8-10 primary shards; replicas = availability only, never read counters from them

DESIGN: gateway middleware (no extra hop) → ONE EVALSHA call → Redis Cluster
  key = rl:{rule}:{clientId}   Hash{tokens,last_refill}   TTL = capacity÷rate (LOSSLESS:
  expired = full bucket). /login keyed by IP (user not authenticated yet).
  Script runs INSIDE Redis (read→decide→write must be atomic — else Topic 026 race)
  ORDER: 1 now=Redis TIME  2 read/init  3 REFILL tokens=min(cap, tokens+Δt×rate)
         4 if tokens>=1 spend else reject, retry_after=(1-tokens)/rate  5 write+TTL
  ONE clock (shard's), not each gateway's. Route: CRC16(whole key) mod 16384.

FAILURE: Redis timeout SHORT (ms) → general endpoints FAIL OPEN; /login FAIL CLOSED
  w/ local in-memory fallback. Failover takes seconds; state after failover is
  over-permissive but BOUNDED (≤1 bucket), ONE-SIDED, SELF-CORRECTING.
HOT KEY (1 key=1 slot=1 shard=1 thread; more shards DON'T help):
  local token leasing > key splitting > dedicated shard
10x: gateway scales trivially; Redis is the bottleneck → ~80-100 shards + local
  "blocked-until" cache so blocked clients never hit Redis.
SECURITY: X-Forwarded-For spoof (trust only your LB's hop), botnet many-IP
  (per-account/global limits, CAPTCHA, WAF), NAT collateral, leaked key, limiter-as-DoS.
MONITOR: baseline (latency p99, traffic, errors, saturation) + FALLBACK RATE + per-rule 429 spike
TRAPS: "separate service = SPOF" is WRONG (replicate it); real reason = extra hop + ops burden.
```
---

### [058] Why Asynchronous Processing
```
SYNC = caller waits for the full result.  ASYNC = hand off, respond now (202 Accepted).
THE TEST: does the caller NEED this result to proceed?
  yes (charge card, stock check) -> SYNC   |   side effect (email, fanout, analytics) -> ASYNC

BUYS : low latency, time decoupling, load leveling, failure isolation+retries, independent scaling
COSTS: eventual consistency (040), more moving parts, delivery uncertainty (061),
       no instant result, UNBOUNDED BACKLOG if consumers are slower

QUEUE MATH: backlog = (arrival - service) x time ;  delay = backlog / service rate
  500/s in, 400/s out, 5 min -> 100 x 300 = 30,000 backlog -> 30,000 / 400 = 75 s wait
A queue buffers TEMPORARY spikes only - a permanent gap needs more workers.
Async replication (039) = the same tradeoff: fast ack, small loss risk, staleness.
```
---

### [056] Idempotency & Exactly-Once Semantics
```
LOST-RESPONSE PROBLEM: client can't tell "request lost" from "response lost"
  -> retry (risk double charge) or not (risk no charge) -> make retries SAFE.

IDEMPOTENT = N executions leave the SAME FINAL STATE (state, not response body)
  yes: balance=100, DELETE, PUT, ZADD(set member)   no: balance+=10, POST create, LPUSH, send email
  prefer naturally idempotent ops (ZADD over LPUSH)

IDEMPOTENCY KEY (POST needs it)
  client: ONE key per intent (UUID), REUSED on every retry (new key per retry = double charge)
  server: ATOMIC claim (DB unique constraint / Redis SET NX) -> do work -> STORE response;
          duplicate -> return stored response. Handle IN-PROGRESS (409), bind key to request
          hash (same key, different body = reject), expire after retention window (~24h).

CRASH WINDOW: charge then (separately) record -> crash between -> retry charges again
  FIX: effect + idempotency record in ONE DB transaction. External call? FORWARD the key.

EXACTLY-ONCE DELIVERY is mostly a myth over a network.
  at-least-once delivery + idempotent processing = EFFECTIVELY-ONCE
  (when a system says exactly-once, say WHAT and WHERE - e.g. Kafka's own transactions)
```
---

### [059] Message Queues (RabbitMQ model)
```
QUEUE = durable buffer between producer and consumer; BROKER runs it (RabbitMQ, SQS, ActiveMQ)
WORK QUEUE: many COMPETING CONSUMERS on one queue, each msg -> ONE worker (scale by adding workers)
PUB/SUB   : EXCHANGE copies a msg into several queues (one per service); each queue's workers share load

ACK (the key mechanism): broker keeps msg "in flight" until ACK; no ack (crash) -> REDELIVERED
  ack AFTER processing = AT-LEAST-ONCE (dupes possible -> consumers must be IDEMPOTENT, 056)
  ack BEFORE processing = AT-MOST-ONCE (crash loses the work)      SQS: visibility timeout
DURABILITY CHAIN: publisher confirm -> durable queue + persistent msgs (+ replication) -> consumer ack

FAILURE: retries with delay; POISON msg -> DEAD-LETTER QUEUE after N tries; ALERT on DLQ depth; msg TTL
ORDER  : not guaranteed with parallel consumers/retries -> same consumer per key / partitions (Kafka, 060)
CAPACITY: workers = arrival rate / per-worker rate (+headroom). 2000/s, 100/worker -> 20 min (~26);
          only 15 -> backlog +500/s. Monitor queue DEPTH and message AGE.

QUEUE vs KAFKA vs REDIS LIST: queue deletes on ack, no replay | Kafka retains a log, replay |
  Redis List pop+crash = LOST (no ack)
```
---

### [060] Log-Based Streaming (Kafka)
```
KAFKA = append-only RETAINED LOG, not a queue. Message gets an OFFSET; reading DOESN'T delete;
  each consumer holds its OWN OFFSET (bookmark) -> replay = move the bookmark back.
TOPIC -> PARTITIONS (each an ordered log; unit of scaling). ORDER ONLY WITHIN A PARTITION.
  key -> hash(key) % N partitions (same key = same partition = ordered). It's a SHARD KEY (041-043):
  hot key = hot partition; changing N remaps keys (042).

REPLICATION (039): leader + followers per partition (RF 3). ISR = caught-up followers.
  acks=0 fire&forget | acks=1 leader only (lost if leader dies first) | acks=all (+min.insync.replicas)
  durable. COST: latency + some availability (writes refused if too few in sync).

CONSUMER GROUPS: each partition -> ONE consumer in the group; parallelism <= partitions
  (6 partitions, 10 consumers = 4 idle). Separate groups each get EVERYTHING (pub/sub).
OFFSET COMMIT: after processing = at-least-once (idempotent consumers, 056); before = at-most-once.
LAG = latest offset - committed offset.   FAST: sequential appends, page cache, batching, compression.
RETENTION by time/size; COMPACTION keeps latest per key.
"EXACTLY-ONCE" = idempotent producer + transactions INSIDE Kafka only (061); outside still need 056.

STORAGE = rate x retention x replication.  5 MB/s x 86,400 x 7 x 3 = 9,072,000 MB ~ 9 TB (provision more)
KAFKA vs QUEUE: replay, many readers, high throughput, per-key order -> Kafka |
  task distribution + per-msg retry/delay/DLQ -> queue. Kafka: poison msg blocks its partition, DLQ is DIY.
```
---

### [061] Delivery Guarantees
```
A GUARANTEE BELONGS TO THE WHOLE PIPELINE:  Producer -(1)-> Broker -(2)-> stored -(3)-> Consumer
  hop1: broker stores, producer's ack LOST -> producer retries -> DUPLICATE
        fix: IDEMPOTENT PRODUCER (stable ID/sequence AND the broker dedupes on it)
  hop2: broker dies before persist/replicate -> LOSS   fix: acks=all, replication, persistence
  hop3: consumer works then crashes before ack/commit -> DUPLICATE  fix: IDEMPOTENT CONSUMER
  hop3b: ack/commit BEFORE work, then crash -> LOSS   fix: ack/commit AFTER processing

EFFECTIVELY-ONCE = at-least-once delivery + idempotent processing
  dedup key = PRODUCER-ASSIGNED stable ID (broker delivery tag CHANGES per delivery - unusable)
  record the ID in the SAME TRANSACTION as the effect (separate steps = crash window, 056)
KAFKA "EXACTLY-ONCE" = transactions (output + offset commit atomic) ONLY INSIDE KAFKA;
  external effects (DB, email, payment) still need idempotency.
DUAL-WRITE (DB + publish event, two systems) -> OUTBOX PATTERN (066).
DEDUP STORE SIZE = rate x window x bytes/ID : 2000/s x 86,400 x 50 B = 8.64 GB (fits one Redis node)
  - FINISH the arithmetic and state the implication. Replay can outlive the dedup window.

PICK: tolerable loss (metrics, pings) -> at-most-once | business events -> at-least-once + idempotent |
  exact in-Kafka pipeline -> transactions | notifications: low-value at-most-once, important at-least-once+dedup
```
---

### [062] Stream Processing
```
BATCH = process collected data later (hours)   STREAM = process continuously as events arrive (seconds)
STATELESS (filter/map, one event) vs STATEFUL (counts, joins; needs state)
WINDOWS: TUMBLING fixed no-overlap | SLIDING fixed overlapping (trending 10m every 1m) | SESSION by inactivity gap
EVENT TIME (happened) vs PROCESSING TIME (seen): late arrivals (phone in tunnel) -> bucket by EVENT time
WATERMARK = "events up to T have probably arrived"; passing window end closes it
  longer lateness allowance = more complete, later | shorter = faster, misses late data
  too late -> drop or side output for correction
CHECKPOINT state + offsets -> restart and replay; exactly-once only INSIDE the framework (061)
TOOLS: Kafka Streams (library) | Flink (true streaming) | Spark Structured Streaming (micro-batch)
LAMBDA = batch + stream | KAPPA = stream only, replay the log
SIZING: state ~ distinct keys, not events: 5,000/s x 600 s x 1 KB = 3 GB raw vs 200,000 x 60 B = 12 MB state
  (sanity-check units!)
PICK: seconds-level continuous -> stream | periodic reports -> batch | per-event only -> plain consumer
```
---

### [063] Event-Driven Architecture
```
EVENT = immutable PAST-tense fact (TweetPosted); producer doesn't know consumers -> LOOSE COUPLING
COMMAND = IMPERATIVE request to ONE service (SendEmail), sender expects it done
GAINS: decoupling, resilience (log buffers), independent scaling, replay
COSTS: eventual consistency | tracing -> CORRELATION ID + distributed tracing (NOT dedup ID)
       | duplicates -> idempotent consumer on dedup/event ID | schema evolution (optional fields, versions) | debugging (DLQ, lag)
CONSUMER DOWN: producer + others fine; resumes from committed offset; retention must outlast outage
STYLES: notification (thin, call-back) vs event-carried state transfer (fat, no call-back)
CHOREOGRAPHY (implicit flow, loose) vs ORCHESTRATION (explicit coordinator); money flows + failure ownership -> orchestration/Saga
DB + publish = dual-write -> OUTBOX (066)
PICK: need result now -> sync | many react -> event | one service job -> command/queue
```
---

### [065] CQRS
```
CQRS = separate WRITE model (normalized, authoritative, business rules) and READ model (denormalized, query-shaped, no rules)
SYNC: events (063) or CDC (066) -> read model is EVENTUALLY consistent
LEVELS: 1 same DB separate code | 2 read replicas | 3 separate stores (SQL + Redis/Elasticsearch) -> pick lightest that works
GAINS: scale reads/writes independently; per-use-case read shapes; right DB per side
COSTS: eventual consistency, more moving parts, sync/dual-write risk (outbox 066), overkill for simple CRUD
READ-YOUR-OWN-WRITE: show author's change locally or route their reads to primary for a few seconds
REBUILD a wiped read model: replay the log (060) or throttled backfill; lazy refill alone -> stampede (035)
CQRS != EVENT SOURCING (events as source of truth, replay to rebuild state); often paired, independent
PICK: reads >> writes with a different shape -> CQRS | simple CRUD -> single model
```
---

### [066] CDC & Outbox Pattern
```
DUAL-WRITE: DB + broker = two systems, no shared txn; crash between -> lost event. try/catch+retry doesn't help (retry code dies with the process)
OUTBOX: ONE transaction writes business row + outbox row; RELAY publishes outbox rows afterwards
  -> at-least-once -> consumers idempotent on EVENT_ID (not correlation ID) -> effectively-once
RELAY: polling (simple, load, latency) | CDC (read the WAL/binlog; cheap, commit-ordered, event-driven; Debezium)
CDC STANDALONE: stream table changes to search index, cache, warehouse, CQRS read models - app publishes nothing
OUTBOX (clean domain events, decoupled from schema) vs RAW TABLE CDC (row changes, exposes schema)
  best practice: outbox + CDC relay
BROKER DOWN: tweets succeed, outbox rows PILE UP, feeds stale; relay DRAINS backlog on recovery (burst); monitor outbox size/relay lag
CLEAN UP: delete/archive sent outbox rows
```
---

### [096] Object / Blob Storage
```
OBJECT = bytes + metadata, flat KEY in a BUCKET, HTTP API (PUT/GET/DELETE); no folders, no in-place edit (replace whole object)
BLOCK (EBS: DB/OS disk) | FILE (NFS: shared folders) | OBJECT (S3: photos/video/backups at scale)
PATTERN: DB keeps KEY + metadata; bytes live in object storage. NOT BLOBs in SQL, NOT app-server disks (stateful)
UPLOAD: client -> API (auth) -> PRE-SIGNED URL (signed for one key + op + expiry) -> client PUTs DIRECT to storage
  saves server bandwidth/CPU; upload-complete EVENT -> async workers (thumbnails, transcode, scan)
BIG FILES: MULTIPART (parallel parts, retry only failed, assemble)
SERVE: CDN in front; content-hashed/versioned keys = cache forever, new version = new key
DURABILITY (11 nines): redundancy across devices/AZs via replication or ERASURE CODING | AVAILABILITY is separate, lower
LIFECYCLE: hot -> infrequent -> archive -> delete; versioning guards overwrite/delete
SIZING: 50M x 2 MB = 10^14 B = 100 TB/day -> ~36.5 PB/yr. UNIT LADDER KB 10^3, MB 10^6, GB 10^9, TB 10^12, PB 10^15
```
---

---

### [R01b] News Feed Fan-Out & Redis Timelines
```
PULL (fan-out on READ): on app open fetch all followees, merge, sort, top 20. 500 followees x 100K loads/s = 50M lookups/s -> not feasible
PUSH (fan-out on WRITE): on tweet, copy tweet_id into EVERY follower's mailbox; read = one lookup. Default because reads >> writes
WRITE AMPLIFICATION: 1 tweet = 1 write PER FOLLOWER. 50M followers at ~1M writes/s = ~50 s for one tweet, mostly wasted
HYBRID: normal author -> push; celebrity (>~1M followers) -> push to NOBODY, merge at READ (~5 lookups, one per celebrity, vs ~500 for full pull)
        skip inactive users (rebuild on demand)
MAILBOX: Redis ZSET timeline:{uid}; member = tweet_id ONLY, score = ms timestamp (NOT raw 63-bit Snowflake: scores are doubles, exact to 2^53)
  ZADD (idempotent: duplicate Kafka delivery harmless) + ZREMRANGEBYRANK cap ~800; read ZREVRANGE 0 19; paginate by score, not offset
  ids only: no duplicate text storage, one source of truth (delete/edit once), small. Then HYDRATE from tweets DB; filter deleted at read
LAYERS: Kafka (+outbox) = delivery truck | fan-out workers = copy ids (idempotent consumers) | Redis ZSET = mailbox. Timeline = rebuildable CACHE
FLOW: tweets DB + outbox -> Kafka -> worker: follower lookup + celebrity check -> ZADD each follower -> reader: ZREVRANGE, merge celebs, hydrate
SIZING: 800 x 50 B = 40 KB/user x 10^8 = ~4 TB -> Redis Cluster by user_id
TWO "FAN-OUT"s: messaging (Kafka consumer groups) vs feed (copy id to followers)
```
---
