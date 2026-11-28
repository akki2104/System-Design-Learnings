# Progress Tracker

## Dashboard
```
Last Updated    : 2026-11-29
Current Module  : Module 6 — Messaging, Streaming & Async (learner chose to cover the whole module as
                  the prerequisite batch for Case Study #3, Twitter / News Feed)
Current Topic   : 058, 056, 059, 060, 061, 062 done. Next: 063 Event-Driven Architecture. Remaining order: 063, 065,
                  066, 096, then the deferred R01 Redis pieces, then Case Study #3 (064 skipped).
Topics Mastered : 0 / 114 (HLD)   0 / 19 (LLD)   0 / 54 (Case Studies)
Topics Completed: 52 HLD (001-044, 056, 058, 059, 060, 061, 062, 071, 098) — MODULES 1, 2 & 3 COMPLETE, MODULE 4 THEORY COMPLETE
                  + 2 LLD (L001, L002 — LLD Session 1/6, see tracker below)
                  + 2 Case Studies (CS001 TinyURL; CS003 Rate Limiter = compressed-track #2 —
                    see CaseStudies/)
Track R (Tech)  : R01 Redis — 🟡 PARTIALLY TAUGHT (2026-09-27 → 2026-10-06). NOT completed, NOT
                  mastered, NO spaced-repetition rows yet. Taught: core concepts, data structures,
                  Redis-as-cache, Replication/Sentinel/Cluster, rate limiting + locks (§4.8 a,b),
                  persistence/atomicity (§4.9). Deferred JIT (learner's choice, 2026-10-06): §4.8
                  (c)-(l) and §5-§24 — teach before the case study that needs each (#3 Twitter,
                  #4 WhatsApp, #5 Notification, #9 Uber, #13 Leaderboard).
Revisions Due   : 013 (+1d, PERSISTENT ×3), 025 (+1d, reset) both due 2026-07-23 — now well overdue. Learner revises on own cadence.
Top Weak Areas  : NEW PERSISTENT x2 - leaves back-of-envelope arithmetic unevaluated (058 Q2, 061 Q5): finish the multiplication and state the implication. PERSISTENT (×3, needs mnemonic drill not re-explanation) — 013 gRPC browser blocker (3rd different wrong reason). PERSISTENT (×3, teaching method changed to numeric example) — 015 short-polling latency-vs-waste. PERSISTENT ×2, now confirmed in CS001 too — reads-in-write-QPS/estimation formula (skipped ÷86400, 10x storage slip). PERSISTENT (×2, needs 60s drill next session) — 032 display-vs-transactional staleness. PERSISTENT ×2 (CS1+CS2) — monitoring answers lead with specific counts and skip the baseline four (latency/traffic/errors/saturation) — drill before Case Study #3. New (CS2): placed atomic logic outside the datastore (re-created the race); "memory forces Cluster" (only QPS does); wrong "SPOF" rationale for a separate service; keyed /login by user ID. New (CS001): a recurring first-pass pattern of plausible-but-imprecise answers on mechanism questions (301/302, cache-skip in redirect narration, auto-increment contradicting the chosen DB, Redis sharding-vs-replication, DynamoDB rebalance source, CDN scaling-axis conflation, monitoring baseline-signals gap) — all self-corrected same-turn once precisely named; watch whether the "check against what I decided two steps ago" habit forms by Case Study #2. 043 clean pass but needed a nudge to supply the requested conflicting-criteria example. 042 virtual-node placement mischaracterized as "equidistant" (self-corrected). 041 credited per-shard replication only with read-scaling, omitted its primary availability/SPOF-prevention role. 040 cosmetic-vs-correctness staleness gap (self-corrected). 037 L1-cache-as-cluster-node mix-up (self-corrected). 036 "Redis fast enough to BE a database" inversion (self-corrected). 034 hashmap-alone-for-LRU + TTL-refreshes-on-read misconceptions (both corrected). 033 first-pass cache-aside write path omitted cache invalidation (self-corrected). 031 polyglot-persistence-under-pressure gap. 035, 039, 044, 098, L001, L002: clean passes, no new gaps.

── SEQUENCING TRACK v3 (adopted 2026-08-17) ────────────────────────────
Mode            : Case-study-driven JIT theory (Master Guide §0.2) — supersedes v2's
                  "finish all theory, then case studies" ordering. Teach only a case
                  study's specific missing prerequisites just-in-time (full lessons,
                  full tracking files, committed/pushed), then run the case study
                  learner-driven (Section 10.3). Reversible to v2 sequencing on request.
Trigger         : Aug 17 status check — v2 target date (Aug 18) arrived with case
                  studies 0/14 and mocks 0/3 despite theory ~60% done. Real bottleneck
                  was zero case-study reps, not remaining theory.
In progress     : Pre-TinyURL prerequisite batch (038-044, 098) — ALL DONE.
                  Case Study #1 (TinyURL) — COMPLETE 2026-09-26, full guided
                  whiteboard session, see CaseStudies/CS001_TinyURL.md.
                  Pre-Case-Study-#2 (Rate Limiter) batch now in progress:
                  071 (Rate Limiting) ✅ done. R01 Redis (CS2-relevant slice) ✅ done
                  2026-10-06. Case Study #2 (Rate Limiter) next.
Scope reference : TopicPriority.md's tiers (MUST/SKIM/SKIP) and Schedule.md's content
                  (case-study list, time budgets) remain authoritative — v3 changes
                  ORDERING only, not scope.

── COMPRESSED TRACK v2 (adopted 2026-07-25; scope reference under v3) ──
Target Date     : 2026-08-18  (revised from 2026-08-09; +9 days) — effectively passed;
                  see Aug 17 status check. Real remaining work ≈ 44 hours (computed from
                  TopicPriority.md time budgets: ~19.7h MUST theory, ~4.9h SKIM theory,
                  ~11.8h case studies, ~3.8h LLD, ~3.75h mocks). Actual pace since adoption
                  has run ~7x slower than the ~2.25h/day assumed (≈6.9h of lesson content
                  completed in 23 days). No new fixed target date set — v3 tracks by
                  hours-of-work-remaining rather than a calendar date until a real
                  interview-driven deadline is named.
Remaining work  : 35 🔴 must-topics · 26 🟡 skims · 26 ⚫ skipped
                  + 19 case studies (2 done; list revised 2026-10-25) + 6 LLD sessions + 3 mocks  ≈ 51 hrs (original estimate) + ~4.75 h for the 5 added case studies
Priority source : TopicPriority.md — mentor MUST show the Topic Briefing Card
                  (Master Guide §0.1) before every topic. Learner decides
                  full / quick / skip; deviations logged with schedule impact.

LLD Interleave  : (rule added 2026-08-02) Mentor suggests an LLD session ~every 2-3 HLD
  Tracker         topics; learner opts in ("LLD session") or continues HLD — never forced.
                  Pulls from the COMPRESSED 6-session list only (Schedule.md Phase 5:
                  L001+L002, L004, L008, L009+L010, L011, L019), not the full 19-lesson list.
                  Phase 5 (Aug 15-16) remains the default fallback if none are taken early.
                  LLD Sessions Done: 1 / 6 — Session 1 (L001 OOP + L002 SOLID) completed
                  2026-08-13, clean 3/3 pass, confidence 5/5. Next up in order: L004 (UML
                  Class+Sequence). Next suggestion due: ~after Topic 040-041 (2-3 HLD topics
                  from here, currently at 037/038).
────────────────────────────────────────────────────────────────────────

Overall Interview Readiness : 6%

Learner Profile : Some exposure — knows terms like CDN, load balancer; not design-confident yet.
                  Learns best from worked examples + scorecards. Wants every concept tied to
                  named tech choices: which DB/queue, why, and why NOT the alternatives (→ TechChoices.md).
                  Actively audits lesson completeness — asks "is this covered enough / are we
                  missing something" and catches real gaps (e.g. normalization forms, 2026-07-13).
                  PROCESS RULE: Topics/NNN_*.md must be a complete superset of the live chat,
                  never a shortened re-summary — cross-check master guide keywords before finalizing.
Target          : General product-based companies (FAANG-adjacent, to be refined)
Timeline Target : ~4 weeks new content + 2 weeks revision = INTERVIEW READY by ~mid-August 2026

── ACCELERATED TRACK ──────────────────────────────────────────────────
Session Cadence : 5–6 × 90-min sessions per week (15 hrs/week total)
Topics per session: 3–6 topics batched by theme (not one-by-one)
Mastery gate    : Applied only to 30 core high-signal topics (not all 114)
Case Studies    : 20–25 highest-signal ones (not all 54)
LLD             : 8 essential lessons (SOLID + Patterns + Concurrency)

Week 1 : Modules 0–3  (Networking, Storage, Caching)
Week 2 : Modules 4–6  (Scaling, Distributed Systems, Messaging)
Week 3 : Modules 7–10 (Reliability, Security, Building Blocks) + first 8 Case Studies
Week 4 : Module 11 + LLD essentials + 10 more Case Studies + 2 Mock Interviews
Wk 5–6 : Revision + 5 more Case Studies + company-flavored mocks
───────────────────────────────────────────────────────────────────────
```

---

## Session Log
| Date | What Was Covered | What's Next |
|------|-----------------|-------------|
| 2026-06-28 | Bootstrap complete + Topic 001 (Introduction to System Design) — Completed. Key mistakes: NFR vs Solution confusion, FR vs NFR distinction. | Topic 002 — The System Design Interview Framework |
| 2026-06-28 | Topic 002 (The System Design Interview Framework) — Completed. Key mistakes: CAP not a clarifying question; missed channel FR; missed reliability NFR. | Topic 003 — Back-of-the-Envelope Estimation |
| 2026-06-30 | Topic 003 (Back-of-the-Envelope Estimation) — Completed. Got QPS and bandwidth correct on two practice systems. Storage errors: used peak instead of avg QPS; forgot ×365 for multi-year. Implication answers were generic. Confidence: 3/5. | Topics 001 + 002 overdue revisions, then Topic 004 |
| 2026-06-30 | Topic 004 (Non-Functional Requirements) — Completed. Strong tradeoff reasoning (Zomato PM question). Graceful degradation instincts good. Weak: missing p99 percentile on latency NFRs; warm-up NFRs vague before drilling. Confidence: 3/5. | Revisions 001+002+003+004 due tomorrow, then Topic 005 |
| 2026-07-08 | Topic 005 (How to Reason About Tradeoffs) — Completed after a multi-day gap (learner requested TechChoices.md playbook — added to curriculum standard). Correctly applied read/write decision tree to Twitter and WhatsApp. Fixed mid-lesson: conflated MongoDB flexible-schema with Cassandra write-throughput; attributed join cost to data volume instead of sharding. Mastery check passed. Confidence: 3/5. | Revisions overdue (001,002,003,004,005) — batch next session; then Topics 006+007 |
| 2026-07-09 | Topics 006 (Client-Server Model) + 007 (IP, Ports, Sockets) — Completed as survey batch, entering Module 1. Clean understanding of role-asymmetry and failure propagation (006); minor correction on socket 5-tuple mechanics (007 — thought "socket ID" was separate from the tuple). Confidence: 4/5 both. | Revisions still overdue (001-005) — batch soon; then Topic 008 TCP vs UDP |
| 2026-07-09 | Topic 008 (TCP vs UDP) — Completed same session as 006+007. Clean pass on the core decision framework AND the trap question (stock trading system — correctly rejected UDP despite "needs speed" framing). No mistakes logged. Confidence: 4/5. Learner has deferred all revisions (001-007) to this weekend by choice. | Topic 009 (DNS) — continue Module 1; revision catch-up this weekend |
| 2026-07-09 | Topic 009 (DNS) — Completed same session. Clean pass on TTL/migration reasoning, no mistakes logged. Confidence: 4/5. | Topic 010 (HTTP/1.1, HTTP/2, HTTP/3) — continue Module 1; revision catch-up still due this weekend (001-009) |
| 2026-07-09 | Topic 010 (HTTP/1.1, HTTP/2, HTTP/3) — Completed same session (5 topics in one day: 006-010). Correctly traced app-level HOL blocking (HTTP/1.1) and identified the cause; needed the transport-level HOL blocking mechanism (HTTP/2 on TCP) explained fully, then passed mastery check on why HTTP/3 needed a new transport (QUIC). Confidence: 4/5. Git identity for this repo switched to akki2104 (personal GitHub) per learner request — local config only, not global. | Topic 011 (HTTPS & TLS); big revision catch-up (001-010) still due this weekend |
| 2026-07-11 | Revision Blitz — all 10 topics (001-010) covered. Avg vs peak QPS CLEARED. Persistent new weak area: reads in write QPS formula (×2). New mistakes: Port 80/443 swapped; DNS chain missing browser+OS cache; HTTP/3 HoL mechanism confused; Tradeoff steps 1-2 missing; P2P difficulty too vague. Clean passes: TCP/UDP, NFR template, series availability, Postgres read vs write trigger, CAP forbidden questions. Topic 007 updated with port 80/443 reference table. | Topic 011 — HTTPS & TLS |
| 2026-07-12 | Topic 011 (HTTPS & TLS) — Completed. Correctly identified MITM as the HTTP threat and PCI-DSS as the reason for end-to-end TLS on payment APIs. Good grasp of the 3 TLS guarantees and why the handshake switches from asymmetric to symmetric. Didn't know authentication was the third guarantee (required prompting). Confidence: 3-4/5. | Topic 012 — REST API Design |
| 2026-07-12 | Topic 012 (REST API Design) — Completed same session as 011. Strong grasp of statelessness and the cursor-vs-offset pagination correctness argument (self-derived the duplicate/skip mechanism correctly). Corrected: idempotency defined by response code instead of final state; URL design exercise had collection/ID ordering reversed and modeled "like" as a PATCH field instead of a sub-resource. Clean on 401 vs 403. Confidence: 4/5. | Topic 013 — RPC & gRPC |
| 2026-07-12 | Topic 013 (RPC & gRPC) — Completed same session as 011+012. Good grasp of gRPC's HTTP/2 + protobuf combo and the four streaming patterns. Corrected: attributed gRPC's browser incompatibility to protobuf's unreadability (secondary reason) instead of the actual hard blocker — browsers can't control HTTP/2 trailers, while native mobile apps can use gRPC directly. Confidence: 4/5. | Topic 014 — GraphQL |
| 2026-07-12 | Topic 014 (GraphQL) — Completed same session. Learner requested a pacing change: explain the full topic uninterrupted, ask all questions at the end (saved as standing behavioral preference). Correctly identified over-fetching, the caching problem (no fixed URL), and correctly self-diagnosed that GraphQL's N+1 problem moves server-side — but did not know the DataLoader/batching fix, which was explained fully. Confidence: 4/5. | Topic 015 — WebSockets, SSE, Polling, Long Polling |
| 2026-07-13 | Topic 015 (WebSockets, SSE, Polling, Long Polling) — Completed, following the uninterrupted-explanation-then-questions pacing preference. Strong performance on directionality reasoning (SSE vs WebSockets) and the collaborative-editor design question (clean interview-sentence answer). Needed sharpening: short-polling latency-vs-waste mechanism (clients × frequency framing), long-polling's second unsolved limitation (re-request overhead), and the precise reason WebSocket upgrades concern firewalls (protocol Upgrade support, not "no indefinite connections"). Confidence: 4/5. | Topic 016 — Forward Proxy, Reverse Proxy, API Gateway; big revision backlog (001-002,006-014) due later today |
| 2026-07-13 | Topic 016 (Forward Proxy, Reverse Proxy, API Gateway) — Completed same session as 015. Clean 4/4 on all checkpoint questions, including the load-balancer-classification trap and the reverse-proxy-vs-API-Gateway distinction. No mistakes logged. Confidence: 4/5. | Topic 017 — Load Balancers; big revision backlog (001-002,006-015) still due later today |
| 2026-07-14 | Topic 017 (Load Balancers) — Completed. Learner confirmed revision cadence: revises on weekends or whenever he feels enough is covered, not strictly on RevisionSchedule.md due dates (saved as standing preference — backlog will keep being surfaced but not pushed). Clean on health checks (correctly identified passive checks catch functional failures active pings miss) and on why sticky sessions undercut horizontal scaling. Needed clarification: initially conflated IP Hash and Redis-backed sessions as the same solution — clarified they're different mechanisms (routing trick vs true statelessness) with different tradeoffs. Confidence: 4/5. | Topic 018 — CDN |
| 2026-07-14 | Topic 018 (CDN) — Completed same session. Clean 4/4 on all checkpoint questions — correctly tied edge servers back to Topic 016 (reverse proxy) and GeoDNS back to Topic 009, correctly chose Push CDN for a zero-cold-cache-miss launch scenario, and correctly used explicit purge (not TTL wait) for a critical fix. No mistakes logged. Confidence: 4/5. | Topic 019 — Content Compression & Encoding (final Module 1 topic) |
| 2026-07-14 | Topic 019 (Content Compression & Encoding) — Completed same session. MODULE 1 COMPLETE (Topics 006-019). Clean on Accept-Encoding/Content-Encoding negotiation, the "compress once, serve millions" amortization insight, and lossy/lossless distinction with a correct legal-document example. Partial on the video codec trap: correctly flagged CPU/encode cost but missed decode cost (on the USER's device) and compatibility/fallback needs as the other two dimensions. Confidence: 4/5. | Topic 020 — Storage Engine Fundamentals (begins MODULE 2 — Data Storage Foundations) |
| 2026-07-14 | Topic 020 (Storage Engine Fundamentals) — Completed, opening Module 2. Clean on the page-as-I/O-unit mechanism and the precise data-loss distinction between crash-before-fsync vs crash-after-fsync. Correctly explained buffer pool's role but conflated it with checkpointing when asked why data pages are still flushed to disk instead of relying on WAL replay forever — clarified as two separate mechanisms (read speed vs bounded recovery time). Confidence: 4/5. | Topic 021 — Relational Databases & SQL |
| 2026-07-15 | Topic 021 (Relational Databases & SQL) — Completed. PROCESS ISSUE: chat lesson initially covered normalization only as philosophy, skipping the formal 1NF/2NF/3NF forms the master guide explicitly names for this topic — learner proactively asked "is this covered enough," caught the gap, and it was taught in full afterward. Learner then raised a broader, valid concern that chat content sometimes doesn't fully match what lands in Topics/NNN_*.md files. Standing process fix saved to memory: the .md file must be a complete superset of the live chat, never a shortened re-summary; cross-check master guide keywords before finalizing. Once corrected, learner constructed his OWN 2NF/3NF violation examples correctly (stronger signal than reciting memorized ones) and gave clean answers on join cost and the normalize-vs-denormalize practical rule. Confidence: 3-4/5. | Topic 022 — Indexing Deep Dive |
| 2026-07-19 | REVISION BLITZ — full backlog cleared, 18 topics (001-002, 006-021). 13 passed/advanced, 5 RESET to +1 day: 009 (DNS hierarchy reasoning — new miss), 011 (TLS Authentication guarantee — PERSISTENT ×2), 013 (gRPC browser blocker — PERSISTENT ×2, different wrong reason each time), 015 (short-polling latency-vs-waste — PERSISTENT ×2), 017 (active/passive health checks — new miss, explained as speed not failure-type). 019 passed but weak (codec costs 1/3→2/3, improving). Full scorecard in RevisionSchedule.md's blitz block. | Reset revisions (009,011,013,015,017) due 2026-07-20; then Topic 022 — Indexing Deep Dive |
| 2026-07-20 | DATE CORRECTION — learner caught that all dates from Topic 017 onward through the Revision Blitz were mislabeled "2026-07-13" (mentor anchored to a stale date early in this long multi-day chat and never re-verified it as real days passed). Corrected via git commit timestamps: 017-020 → 2026-07-14, 021 → 2026-07-15, Revision Blitz → 2026-07-19. All revision due-dates recalculated from correct anchors. Process fix saved to memory: verify the real system date before writing any date, every time. | Continue with Topic 023 — B-Trees vs LSM-Trees |
| 2026-07-20 | Topic 022 (Indexing Deep Dive) — Completed same session. Excellent performance — clean 4/4 including the bookmark-lookup mechanism (Q2) and the write-heavy indexing trap (Q4, correctly recommended minimal/zero secondary indexes given a 500:1 write:read ratio). Q1's initial answer was correct but light on mechanism (why binary search applies to a B-Tree) — sharpened with the "tree height stays ~log₂(n) regardless of table size" explanation during feedback. No mistakes logged. Confidence: 4-5/5. | Topic 023 — B-Trees vs LSM-Trees |
| 2026-07-20 | Topic 023 (B-Trees vs LSM-Trees) — Completed same session. Core misconception surfaced and corrected: believed SSTables were unsorted, so LSM reads couldn't binary search — corrected that SSTables ARE sorted (the name says so), and the real read cost is checking MULTIPLE sorted structures, not losing sorting within one. Q1 (B-Tree random writes) only half-answered initially, missing why LSM avoids the same cost. Q4 (LSM not "strictly better") was clean and correct on the first try. Confidence: 3/5. | Topic 024 — Transactions & ACID |
| 2026-07-20 | Topic 024 (Transactions & ACID) — Completed same session. Clean 4/4 pass — correctly distinguished ACID Consistency from CAP Consistency (a common interview trap), correctly identified Durability as literally the WAL mechanism from Topic 020 rather than something new, and gave well-reasoned answer on when to skip transactions (analytics/logging). No mistakes logged. Confidence: 4-5/5. | Topic 025 — Isolation Levels & Anomalies |
| 2026-07-20 | Topic 025 (Isolation Levels & Anomalies) — Completed same session. Correctly identified the minimum isolation level (Repeatable Read) for a non-repeatable-read scenario and correctly reasoned through why Read Committed doesn't prevent a double-spend race (named it as "both commit before either reads the other's write") — but initially named the anomaly by the isolation level that permits it instead of its actual name; corrected to Non-Repeatable Read and additionally taught Lost Update (the anomaly the bank-transfer race actually is) as a superset addition beyond the master guide's three named anomalies, since it directly completes the reasoning. Confidence: 4/5. | Topic 026 — Concurrency Control: Locks, 2PL, Deadlocks |
| 2026-07-22 | Revision session — 9 topics (009,011,013,015,017,022,023,024,025). 7 passed/advanced (011 and 017 RESOLVED after being persistent); 2 reset: 013 (gRPC browser blocker, PERSISTENT ×3, needs mnemonic drill not re-explanation), 025 (1st revision, failed both sub-questions). | Reset revisions (013,015,025) due 2026-07-23; then Topic 026 |
| 2026-07-25 | Topic 026 (Concurrency Control: Locks, 2PL, Deadlocks) — Completed. Correctly explained Strict 2PL's cascading-rollback rationale and the flexibility-vs-safety shape of the detection-vs-prevention tradeoff. Corrected: proposed a shared-lock-then-upgrade sequence for preventing Lost Update, which actually risks a lock-upgrade deadlock (fix: exclusive lock at read time via SELECT...FOR UPDATE); also said deadlock detection "causes" more deadlocks than prevention (corrected — deadlock occurrence is timing-dependent, not strategy-dependent). Confidence: 4/5. | Topic 027 — MVCC |
| 2026-07-25 | Topic 027 (MVCC) — Completed same session. Strong pass, no mistakes logged. Correctly explained why readers/writers never block each other (different physical row versions), correctly reasoned through why Repeatable Read's fixed per-transaction snapshot prevents re-reads from seeing concurrent commits, and correctly identified (with a request for elaboration) that MVCC alone doesn't prevent Lost Update — Postgres's extra write-conflict detection does the actual work depending on isolation level. Confidence: 4/5. Closes out the Topics 020/024/025/026/027 transactions-and-concurrency arc. | Topic 028 — NoSQL Overview |
| 2026-07-25 | COMPRESSED TRACK v2 ADOPTED — new TopicPriority.md created (tier system: 🔴 MUST/🟡 SKIM/⚫ SKIP for all remaining topics), target date revised 2026-08-09 → 2026-08-18, case studies trimmed 54→14, LLD trimmed 19→6 sessions. New process requirement: show a Topic Briefing Card (tier/time/complexity/why) before every topic going forward. | Topic 028 — NoSQL Overview, with Briefing Card shown first |
| 2026-07-26 | Topic 028 (NoSQL Overview) — Completed. First topic taught under the new Briefing Card protocol (🔴 MUST, 40m, Medium). Clean pass on all 3 checkpoints: correctly identified "write-heavy → MongoDB" as a category error (Wide-Column is the actual fit), correctly named leaderless/multi-master replication as the real mechanism behind NoSQL write throughput (not "the data model"), and correctly defined schema-on-write vs schema-on-read. No mistakes logged. Confidence: 4-5/5. | Topic 029 — Wide-Column Stores |
| 2026-07-26 | Topic 029 (Wide-Column Stores) — Completed same session (🔴 MUST, 45m, Med-Hard). Excellent pass — precisely distinguished "leaderless replication" (any replica of the specific partition's replica set) from "any node in the cluster," correctly reasoned through why LSM-Tree and leaderless replication are independently necessary (losing either reintroduces a specific known cost), and correctly concluded two tables are needed for two access patterns (sharpened with the underlying reason: a partition key can only efficiently serve one query shape). No mistakes logged. Confidence: 4-5/5. Third clean lesson in a row. | Topic 030 — Document Stores (🟡 SKIM) |
| 2026-07-26 | Topic 030 (Document Stores) — Completed same session (🟡 SKIM tier — shaped live-session pace only). Learner corrected mentor's initial compromise: gave a condensed Topics file and skipped the Revision file, citing tier. Learner clarified tiers are for HIS calibration of attention/time, never a reason to shorten documentation — standing rule saved to memory. Topic 030 was then rebuilt to full depth: nesting vs flat columns, flexible secondary indexing, embed-vs-reference modeling decision, and MongoDB's leader-follower (NOT leaderless) replication model as a genuine contrast with Cassandra. Full revision file created. | Topic 031 — Choosing a Database |
| 2026-07-30 | Topic 031 (Choosing a Database) — Completed (🔴 MUST, 45m, Medium). MODULE 2 COMPLETE (Topics 020-031). Delivered the 6-question decision framework, decision tree, polyglot persistence, and interview justification format, then posed a practice scenario (real-time collaborative document editor). Learner correctly rejected Wide-Column with good reasoning, but defaulted to using ONE document store for both content storage AND full-text search — the exact polyglot-persistence trap just taught, showing that knowing a principle and applying it under pressure are different skills. Also missed that the system's actual hardest problem (concurrent edit conflict resolution) isn't a database choice at all. Both corrected in detail. Confidence: 4/5. | Topic 032 — Caching Fundamentals (begins MODULE 3 — Caching) |
| 2026-07-31 | Topic 032 (Caching Fundamentals) — Completed (🔴 MUST, 35m, Easy), opening MODULE 3 — Caching. Covered hit/miss/hit-ratio, why a cache hit beats even a well-indexed DB query (DB overhead — parsing/locking/MVCC checks/WAL — not just RAM-vs-disk), the invalidation problem (TTL vs explicit), good/bad caching candidates, and cache stampede. Learner correctly rejected the shopping cart as a caching candidate and correctly identified stale pricing as unacceptable, with the right fix (explicit invalidation) — but reasoning leaned on UX vibes rather than naming the specific framework criteria (read:write ratio, read-your-own-write), and treated "acceptable staleness" as one fixed property instead of splitting by display-read vs transactional-read use. Both sharpened in feedback. Confidence: 4/5. | Topic 033 — Caching Patterns (cache-aside, write-through, write-behind) |
| 2026-07-31 | Topic 032 merged (parallel-session lesson combined with this session's version — no content lost) and Topic 033 (Caching Patterns) completed in a parallel session (🔴 MUST, per commit history). Covered cache-aside/write-through/write-behind mechanics; first-pass answer on the cache-aside write path initially omitted cache invalidation, self-corrected within the same session when reconciled against a later answer. A master-guide clarification was also added this session: file state showing a topic complete (e.g. from a parallel session) is never a substitute for this session grading its own live checkpoint answers before advancing — MUST-topic no-confirmation-to-start is separate from the Mastery Check gate. | Topic 034 — Eviction Policies |
| 2026-08-02 | Topic 034 (Eviction Policies) — Completed (🟡 SKIM, 8m, Easy — full documentation depth maintained per standing rule). Covered LRU (hashmap+doubly-linked-list mechanism), LFU (stale-popularity blind spot), FIFO, and TTL vs eviction-policy as orthogonal mechanisms. Two corrections needed: (1) claimed a hashmap alone could mimic LRU — corrected that ordering requires the linked list, hashmap alone can't identify "least recently used" without an O(n) scan; (2) assumed TTL automatically refreshes on every read — corrected that standard TTL is a fixed clock from insertion, sliding/refresh-on-read TTL is opt-in, not default. Also asked a good clarifying question (how does "cache fills up" apply to one repeatedly-read item) — answered: it's a global-capacity event across many distinct keys, not this item's own re-reads. Confidence: 4/5. Status check this session also surfaced the schedule gap: Schedule.md v2 expected ~056-069 by 2026-08-02; actual position was 033/034 — flagged as BEHIND in the dashboard (updated from the previously-stale "ON TRACK" claim). | Topic 035 — Cache Problems (stampede, penetration, avalanche) |
| 2026-08-02 | Topic 035 (Cache Problems) — Completed same session (🔴 MUST, 45m, Med-Hard). Covered the three distinct failure modes and their triggers: cache penetration (key never existed in cache or DB — fix: cache negative results + Bloom filter), cache stampede (one hot key expires under concurrent load — fix: mutex/lock or logical/soft expiration), and cache avalanche (mass simultaneous TTL expiry, or a total cache-cluster outage — fix: jittered TTLs for the former, HA cache cluster + circuit breaker + multi-tier caching for the latter). Clean 3/3 pass — correctly classified a gaming-leaderboard scenario as avalanche with the jitter fix, correctly explained the Bloom filter's one-sided error (false positives possible, never false negatives) as why it's a penetration-only fix, and correctly explained why logical expiration avoids the blocking downside of a plain mutex. No mistakes logged. Confidence: 5/5. | Topic 036 — Distributed Caching with Redis/Memcached |
| 2026-08-04 to 2026-08-06 | Topics 036 (Distributed Caching with Redis/Memcached, completed 2026-08-04) and 037 (Cache Consistency & Invalidation, completed 2026-08-06) — completed in parallel sessions, closing out MODULE 3 — Caching (032-037). Topic 034 also got a small addendum this window: naming Redis's actual `maxmemory-policy` config values (allkeys-lru, allkeys-lfu, volatile-ttl, etc.) as a stronger interview answer than "I'd evict old stuff." New weak areas logged: 036 briefly inverted "Redis is fast enough to act like a database" into treating it as a durable primary store (self-corrected, same family as Topic 032's durable-store trap); 037 mixed up an in-process L1 cache with a distributed cluster node, attributing their structural separation to replication lag instead of physical placement (self-corrected on a nudge). | Topic 038 — Vertical vs Horizontal Scaling (begins MODULE 4 — Scaling & Distributing Data) |
| 2026-08-13 | Status check surfaced the widening schedule gap (Schedule.md v2 Phase 4 expected case studies starting today; actual position still Topic 038/theory) — flagged, not yet acted on. Learner then opted to take the standing LLD-interleave suggestion: **LLD Session 1/6 — L001 (OOP Fundamentals) + L002 (SOLID Principles)**, per the compressed 6-session list (🔴 MUST, ~50m combined). Covered all four OOP pillars (with the encapsulation-vs-abstraction distinction emphasized) and all five SOLID letters, tying each back to the OOP pillar it depends on (O↔polymorphism, D↔abstraction, L↔inheritance-soundness-check). Clean 3/3 pass: correctly identified a RubberDuck.fly()-override as a Liskov violation, correctly split a dual-purpose ReportGenerator via Single Responsibility (with a forward-looking generic sender name), and produced a strong self-constructed parking-lot example distinguishing encapsulation from abstraction. No mistakes logged. Confidence: 5/5. | Topic 038 — Vertical vs Horizontal Scaling; next LLD session (L004 UML) suggested after ~2-3 more HLD topics |
| 2026-08-17 | Status check pulled Sequencing Track v3 (adopted this day, see dashboard) — case-study-driven JIT theory supersedes v2's phase ordering, since v2's Aug 18 target arrived with 0/14 case studies despite theory ~60% done. Same window: Topic 038 (Vertical vs Horizontal Scaling) initially saved as a thin stub despite the exact "tier shapes pace, not depth" correction already made once before (Topic 030) — caught and fixed, then codified directly into SYSTEM_DESIGN_MASTER_GUIDE.md so it can't recur a third time. Topic 039 (Replication) completed same window, clean 5/5 pass (motivations for replication, sync/async/semi-sync tradeoff, leader-follower vs multi-leader vs leaderless). | Topic 040 — Replication Lag & Read-Your-Writes |
| 2026-08-20 | Topic 040 (Replication Lag & Read-Your-Writes) — Completed (🔴 MUST, 45m, Med-Hard), part of the pre-TinyURL prerequisite batch. Covered the read-your-writes/monotonic-reads/consistent-prefix-reads anomaly trio and, going beyond the original scope, the cosmetic-vs-correctness staleness distinction (a stale read merely displayed and self-resolving vs one acted upon with a consequence — duplicate charge, oversell, message to a blocker — that outlives the lag). First answer to "give a correctness bug" reached for a display-only example (tweet not appearing); self-corrected with a strong original example (blocked user's message still reaching the blocker via a lagging replica) once the distinction was explained. Confidence: 5/5. | Topic 041 — Partitioning & Sharding |
| 2026-08-22 | Topic 041 (Partitioning & Sharding) — Completed (🔴 MUST, 50m, Med-Hard), part of the pre-TinyURL prerequisite batch. Covered why replication alone can't fix write-throughput/storage limits, the three partitioning strategies (range/hash/directory) with their tradeoffs, partitioning+replication as orthogonal-but-composed, and sharding's costs (cross-shard joins/transactions, hot partitions, rebalancing). Clean on the rebalancing-cost mechanism (naive `%N` reshuffle) and the timestamp-hot-partition mechanism; one gap on the "why do you need both sharding and per-shard replication" question — credited replication only with read-scaling, omitting its primary role (preventing each shard from being a new single point of failure). Corrected in detail. Confidence: 4/5. | Topic 042 — Consistent Hashing (next in the pre-TinyURL batch) |
| 2026-09-27 → 2026-10-06 | **R01 Redis Consolidated Module — PARTIALLY TAUGHT** (live, in chunks, each mapped to its source topic per the learner's request). Taught: §1-3 (incl. the flash-sale incident, backfilled after the learner caught that it had been referenced but never taught), §4.1-4.4, §4.5 data structures, §4.6 Redis-as-cache, §4.7 Replication/Sentinel/Cluster, §4.8(a) rate limiting + (b) distributed locks, §4.9 persistence/atomicity. Strong: single-thread = free atomicity (not the main speed source), ZSET leaderboard, token-bucket race + Lua fix, Lua vs MULTI/EXEC vs WATCH. One real error logged: `noeviction` described as a read failure (it fails WRITES). **Pedagogy issue (mentor's fault):** §4.7 was first delivered using undefined jargon ("quorum", "leader election" — Module 5 vocabulary not yet taught) and the learner could not follow; rebuilt as three small plain-language pieces (replication / Sentinel / Cluster) with a check after each, which landed. Lesson: do not assume Module 5 vocabulary in earlier-sequenced material. Learner also asked directly whether the rest of R01 was needed for Case Study #2 — it is not; chose to defer §4.8(c)-(l) and §5-§24 to just-in-time before the case studies that need them. R01 stays NOT completed / NOT mastered / no spaced-repetition rows. | Case Study #2 — Rate Limiter (learner-driven) |
| 2026-10-24 | **Case Study #2 (Rate Limiter) — COMPLETE** (file `CaseStudies/CS003_Rate_Limiter.md`, 18 sections; compressed-track #2). Learner-driven. **Strong:** scoping questions (7), clean estimation (CS1's order-of-magnitude slips did NOT recur — "count the zeros twice" worked), correct token-bucket/Redis reasoning, correct TTL-lossless reasoning, honest asking for help. **Weak:** (1) first diagram put the Lua logic inside the gateway, re-creating the race; plus 3 logic bugs (check before refill, `>1` vs `>=1`, `+= min(cap, …)` overflow); (2) said memory forced Cluster — only QPS does; (3) rejected a separate service as a "SPOF" (wrong; the real reasons are the extra hop and operational burden); (4) keyed `/login` by user ID though the user isn't authenticated yet; (5) failover-window behaviour and hot-key fixes had to be supplied; (6) monitoring again missed the baseline signals — now PERSISTENT ×2 with CS1; (7) "it depends" on fail-open/closed until pushed to commit. **Process notes:** learner said they were not confident in the underlying module mid-session — Step 4 was taught by the mentor (token bucket + Lua walk-through, revising Topic 071/R01 Part 6) before they could answer; the learner also asked whether the rest of R01 mattered for CS2 (it doesn't — deferred JIT). At the learner's request the mentor answered the final security question and closed the case study. Confidence: 3/5. | Case Study #3 (Twitter / News Feed) — first identify its missing prerequisites (JIT) |
| 2026-11-04 | Topic 058 (Why Asynchronous Processing) — Completed (🔴 MUST, 25m, Easy), first topic of the Module 6 batch (prerequisites for Case Study #3 Twitter/News Feed). Learner chose to cover all of Module 6 (skipping 064 Event Sourcing), plus 056 Idempotency and 096 Object Storage, deadlines set aside. Covered sync vs async, benefits/costs, queue backlog math. Clean 3/3: all four order-flow steps classified correctly on the does-the-caller-need-the-result test; backlog computed correctly (30,000) but the delay (75 s) was left unfinished; three costs of async named. Confidence: 5/5. | Topic 059 — Message Queues |
| 2026-11-05 | Topic 056 (Idempotency & Exactly-Once Semantics) — Completed (🔴 MUST, 45m, Med-Hard), taught ahead of 059 at the learner's request. Covered the lost-response problem, idempotent vs non-idempotent operations, the idempotency-key pattern (one key per intent reused on retries, atomic claim, store response, in-progress handling, request-hash binding, retention window), the crash window (effect + record in one transaction; forward the key to external providers), and why exactly-once delivery is effectively-once. Clean 4/4: all six operations classified correctly, key flow and new-key consequence correct, crash window and fix correct (loosely worded), at-least-once + idempotency = effectively-once stated. Confidence: 5/5. | Topic 059 — Message Queues |
| 2026-11-09 | Topic 059 (Message Queues) — Completed (🔴 MUST, 40m, Medium), Module 6 batch for Case Study #3. Covered producers/brokers/consumers, work queues with competing consumers vs pub/sub via exchanges, acknowledgements (ack after processing = at-least-once, ack before = at-most-once), the durability chain (publisher confirms, persistent/replicated queues), poison messages and dead-letter queues, ordering limits, backpressure, and queue vs Kafka vs Redis List. Clean 4/4: redelivery plus idempotent consumers, ack semantics, worker sizing (20 minimum, 500/s backlog at 15), and DLQ after N retries. Added a Message-queue decision box to TechChoices.md. Confidence: 5/5. | Topic 060 — Log-Based Streaming (Kafka) |
| 2026-11-28 | Topic 060 (Log-Based Streaming / Kafka) — Completed (🔴 MUST, 55m, Hard), Module 6 batch for Case Study #3. Covered the retained append-only log and offsets, topics/partitions and per-partition ordering, partition key as a shard key (hot keys, repartitioning), leader/follower replication with acks=0/1/all and in-sync replicas, consumer groups (parallelism capped by partitions, separate groups independent), offset commits mirroring queue acks, consumer lag, retention/compaction, Kafka vs queue. Mostly clean: consumer-group, key/ordering, acks=1 loss and 9 TB storage answers all correct (no estimation slip); Q1 named only "Kafka stores logs" and skipped the offset half, which was filled in. Updated the message-queue decision box in TechChoices.md with a Kafka row. Confidence: 4/5. | Topic 061 — Delivery Guarantees |
| 2026-11-28 | Topic 061 (Delivery Guarantees) — Completed (🔴 MUST, 40m, Med-Hard), Module 6 batch for Case Study #3. Tied together the earlier pieces (056, 059, 060): a guarantee belongs to the whole pipeline; duplicates from lost producer acks and consumer crashes, loss from broker failure or acking early; effectively-once = at-least-once + an idempotent consumer keyed on a producer-assigned ID recorded in the same transaction as the effect; Kafka transactions are exactly-once only inside Kafka; the dual-write problem and the outbox pattern (066 preview). Good: Q1 (both hops), Q2 (payment example for what Kafka doesn't cover), Q3 (atomic record + stable ID). Gaps: Q4(c) picked at-most-once for notifications without naming the kind; Q5 left unevaluated (8.64 GB) — now PERSISTENT x2 with 058 Q2. Confidence: 4/5. | Topic 062 — Stream Processing |
| 2026-11-29 | Topic 062 (Stream Processing) — Completed (🟡 SKIM, 10m, Hard), Module 6 batch for Case Study #3. Batch vs stream, stateless vs stateful, tumbling/sliding/session windows, event time vs processing time, watermarks and the lateness tradeoff, checkpointing, Flink/Kafka Streams/Spark, Lambda vs Kappa; state scales with distinct keys (3 GB raw vs 12 MB). Good: Q1, Q2, watermark re-check. Gaps: Q4 dropped a zero and a unit (PERSISTENT x3 arithmetic); event-time concept needed a concrete re-explanation. Confidence: 4/5. | Topic 063 — Event-Driven Architecture |
| 2026-07-22 | BIG REVISION SESSION — 9 overdue topics covered (009, 011, 013, 015, 017, 022, 023, 024, 025), following the new "cover the full topic, not just weak points" protocol. Two real wins: 011's TLS-guarantee gap and 017's health-check-mechanism gap both RESOLVED after persisting across 2 prior attempts. Two topics remain PERSISTENT and now need a different remediation approach: 013's gRPC browser blocker has produced a 3rd distinct wrong reason across 3 sessions — flagging for a mnemonic-first drill instead of more conceptual re-teaching. 015's short-polling latency-vs-waste mechanism failed a 3rd time with the same shallow answer — switched teaching method to a concrete numeric walkthrough (10,000 clients × poll-interval change) rather than re-explaining the concept abstractly; retest with a similarly concrete question next time. New minor gaps: 009 still missing "management" as DNS's 3rd hierarchy reason; 017 forgot the basic L4 vs L7 distinction; 025 (first revision) got both sub-questions wrong — non-repeatable-vs-phantom distinguishing axis, and the isolation-level decision framing was too vague — RESET to +1 day. 022, 023, 024 all passed clean. | Topic 026 — Concurrency Control: Locks, 2PL, Deadlocks; retest 013/015 with new approaches next revision cycle |
| 2026-09-16 to 2026-09-17 | Topics 042 (Consistent Hashing, completed 2026-09-16) and 043 (Choosing a Shard Key, completed 2026-09-17) — completed in a parallel session (both 🔴 MUST, both confidence 5/5). 042 covered the hash-ring mechanism, why it minimizes reshuffling to ~1/N of keys, and virtual nodes for load balancing — one self-corrected slip describing virtual-node placement as deliberately "equidistant" instead of many independently-hashed random points. 043 covered shard-key selection criteria (cardinality, distribution, query alignment) and that a shard key can't fix hot-key problems (caching's job, not partitioning's) — clean on definitions, needed a nudge to volunteer the requested worked example. HLD table rows for both were backfilled this session since the parallel session's update had left them stale. | Topic 044 — Rebalancing & Resharding |
| 2026-09-19 | Topic 044 (Rebalancing & Resharding) — Completed (🟡 SKIM, condensed live pace per tier, full documentation retained), the final topic in the pre-TinyURL prerequisite batch (038-044 all done; only 098 Unique ID Generation remains before Case Study #1). Covered the two rebalancing organization styles (fixed over-partitioning vs dynamic split/merge), the live-migration mechanics (current owner stays authoritative during background copy, catch-up, atomic cutover), and the operator-gating guardrail against automatic rebalancing on transient node blips. Clean pass, plus a genuinely sharp follow-up question that caught an imprecision in the mentor's own explanation: a failure-triggered rebalance copies from a SURVIVING REPLICA, never the dead node itself (which is unreachable) — folded into the lesson file as its own section, directly reinforcing why per-partition replication (Topic 041) exists at all. Confidence: 5/5. | Topic 098 — Unique ID Generation (Snowflake, ULID) — last prerequisite before Case Study #1 (TinyURL) |
| 2026-09-21 | Topic 098 (Unique ID Generation: Snowflake, ULID) — Completed (🔴 MUST, 40m, Medium). **This closes out the entire pre-TinyURL prerequisite batch — Case Study #1 (TinyURL) begins next, learner-driven per Sequencing Track v3.** Covered why sharding breaks single auto-increment, random UUID v4 (122 bits of randomness, birthday-paradox collision math, B-tree fragmentation cost), Snowflake's [timestamp|machine|sequence] structure and its clock-jump-backward risk (NTP step corrections), and ULID as a zero-coordination timestamp-first alternative. Clean 3/3 pass on the checkpoint questions, plus two excellent self-driven follow-up questions: how UUID generation actually works (answered: 122 random bits + birthday paradox) and what an NTP clock-jump-backward actually is (answered with the mechanism and Snowflake's guard against it) — then a sharp clarifying push-back on why timestamp must lead the bit layout rather than machine ID, resolved with a worked numeric counterexample showing machine-ID-first only sorts within one machine's own stream, not globally. Confidence: 5/5. | Case Study #1 — TinyURL / URL Shortener (learner-driven whiteboard session) |
| 2026-09-26 | **Case Study #1 (TinyURL) — COMPLETE**, run in a parallel session as the first full guided whiteboard session under Sequencing Track v3 (see `CaseStudies/CS001_TinyURL.md` for the full 18-section artifact). Landed on DynamoDB + Snowflake IDs (base62-encoded) + Redis cache-aside + 302 redirects, with two deep dives (short-code generation, custom-alias collision handling via DynamoDB conditional writes). Confidence: 4/5. Honest scorecard flagged a real pattern: several first-pass answers were plausible but imprecise (auto-increment briefly proposed despite contradicting the already-chosen DynamoDB architecture, Redis failure-handling conflating sharding with replication, a QPS/storage estimation slip on ÷86,400 and a 10x order-of-magnitude error) — all self-corrected same-turn once precisely named, flagged as a pattern to watch by Case Study #2, not just one-off slips. This session picked up from here: confirmed CS001 stands as final (no redundant redo), then chose to proceed with Case Study #2 (Rate Limiter)'s JIT prerequisite batch — Topic 071 + R01 Redis folded in together, per TopicPriority.md's own recommendation, with an explicit instruction to treat overlapping R01 content as full revision, never skipped, and to clearly flag which underlying topic each R01 section maps back to. | Topic 071 — Rate Limiting & Throttling |
| 2026-09-27 | Topic 071 (Rate Limiting & Throttling) — Completed (🔴 MUST, 55m, Med-Hard), first half of the pre-Case-Study-#2 batch. Covered the multi-server shared-state trap (per-server counters multiply the effective limit), all five algorithms (Fixed Window's boundary-burst flaw, Sliding Window Log/Counter, Token Bucket vs Leaky Bucket as the classic burst-tolerant-vs-burst-eliminating distinction), the atomicity requirement tying back to Topic 026's race-condition pattern, and 429 response headers. Clean 3/3 pass — correctly chose token bucket for a burst-tolerant payment API, correctly explained Redis INCR's atomicity fixing the check-then-increment race, and correctly computed the N×limit multiplier (10 servers × 100/min = 1000/min) for the shared-state trap. No mistakes logged. Confidence: 5/5. | R01 — Redis Consolidated Module (folded into this same batch, taught next) |
| 2026-08-31 | **Repository work only — NO teaching, NO topic completed.** Full-repo Redis audit and consolidation at the learner's request. Audited every Redis mention (28 files; substantive coverage in 032-037 caching, 017 sessions, 028/031 DB choice, TechChoices, CheatSheets, Glossary). Created `Topics/R01_Redis_Consolidated_Module.md` (Track R — Technology Deep Dives, ~1-1.5 days, full 24-step structure) and `Revision/Revision_R01_Redis.md`. Gaps filled that the scattered coverage lacked: why Redis is fast (incl. the Redis-6 I/O-threading nuance), the full data-structure→use-case map (Streams, Bitmap, HyperLogLog, Geo), Redis BEYOND caching (rate limiting, distributed locks + the Redlock/fencing-token debate, sessions, counters, leaderboards, Pub/Sub, Streams, queues, idempotency, presence, geospatial), replication vs Sentinel vs Cluster stated as a three-way distinction, async-replication write loss on failover, `maxmemory-policy` defaults, hot keys/hot shards/big keys, MULTI/EXEC vs WATCH vs Lua, Redis vs Memcached/DB/Kafka/RabbitMQ, seven worked system placements, and labelled reported-vs-practice interview questions. Cross-reference pointers added to 017, 028, 031, 032-037; new decision boxes in TechChoices.md; 23 terms in Glossary.md; cheat sheet in CheatSheets.md. **No spaced-repetition entries scheduled — those start only on actual completion.** | Learner's call: schedule R01 as a standalone 1-1.5 day block, or fold it into the pre-Case-Study-#2 (Rate Limiter) prerequisite batch. Otherwise Topic 042 — Consistent Hashing remains next in the pre-TinyURL batch |

---

## HLD Topics

| ID | Title | Status | Start | Completed | Mastered | Rev# | Last Rev | Next Due | Conf | Diff | Weak Areas |
|----|-------|--------|-------|-----------|----------|------|----------|----------|------|------|------------|
| 001 | Introduction to System Design | Completed | 2026-06-28 | 2026-06-28 | — | 4 | 2026-07-19 | 2026-08-18 | 4 | Easy | Blitz pass — minor: said "traceability" instead of "Traces" |
| 002 | The System Design Interview Framework | Completed | 2026-06-28 | 2026-06-28 | — | 4 | 2026-07-19 | 2026-08-18 | 4 | Easy | Blitz pass — clean |
| 003 | Back-of-the-Envelope Estimation | Completed | 2026-06-30 | 2026-06-30 | — | 3 | 2026-07-11 | 2026-07-15 | 2 | Easy-Med | Reads in write QPS formula (RECURRING ×2 — persistent); avg vs peak CLEARED |
| 004 | Non-Functional Requirements | Completed | 2026-06-30 | 2026-06-30 | — | 3 | 2026-07-11 | 2026-07-15 | 3 | Medium | Missing p99 percentile on latency; initial NFRs were vague |
| 005 | How to Reason About Tradeoffs | Completed | 2026-07-08 | 2026-07-08 | — | 2 | 2026-07-11 | 2026-07-15 | 3 | Medium | Tradeoff method steps 1-2 missing in revision; Postgres/write confusion fully corrected |
| 006 | The Client–Server Model | Completed | 2026-07-09 | 2026-07-09 | — | 2 | 2026-07-19 | 2026-08-03 | 4 | Easy | Blitz pass — clean |
| 007 | IP, Ports, Sockets | Completed | 2026-07-09 | 2026-07-09 | — | 2 | 2026-07-19 | 2026-08-03 | 4 | Easy | Blitz pass — clean (5-tuple recalled precisely) |
| 008 | TCP vs UDP | Completed | 2026-07-09 | 2026-07-09 | — | 2 | 2026-07-19 | 2026-08-03 | 4 | Medium | Blitz pass (soft) — named right dimensions, missed precise "obsolete anyway" framing |
| 009 | DNS | Completed | 2026-07-09 | 2026-07-09 | — | 2 | 2026-07-22 | 2026-07-29 | 3 | Easy | Improved — named scale+availability correctly, still missing "management" as 3rd reason |
| 010 | HTTP/1.1, HTTP/2, HTTP/3 | Completed | 2026-07-09 | 2026-07-09 | — | 2 | 2026-07-19 | 2026-08-03 | 4 | Med-Hard | Blitz pass — clean, HOL blocking mechanism solid |
| 011 | HTTPS & TLS | Completed | 2026-07-12 | 2026-07-12 | — | 1 | 2026-07-22 | 2026-07-25 | 4 | Medium | RESOLVED — all 3 TLS guarantees recalled cleanly, no longer persistent |
| 012 | REST API Design | Completed | 2026-07-12 | 2026-07-12 | — | 1 | 2026-07-19 | 2026-07-22 | 4 | Medium | Blitz pass — clean cursor-pagination reasoning |
| 013 | RPC & gRPC | Completed | 2026-07-12 | 2026-07-12 | — | 0 | 2026-07-22 (FAILED) | 2026-07-23 | 3 | Medium | RESET — gRPC browser blocker wrong for a 3RD different reason. PERSISTENT ×3 — needs mnemonic drill, not re-explanation |
| 014 | GraphQL | Completed | 2026-07-12 | 2026-07-12 | — | 1 | 2026-07-19 | 2026-07-22 | 4 | Medium | Blitz pass — clean N+1/DataLoader recall |
| 015 | WebSockets, SSE, Polling, Long Polling | Completed | 2026-07-13 | 2026-07-13 | — | 0 | 2026-07-19 (FAILED) | 2026-07-20 (TODAY) | 3 | Medium | RESET — short-polling latency-vs-waste mechanism wrong AGAIN. PERSISTENT ×2, needs dedicated drill. |
| 016 | Forward Proxy, Reverse Proxy, API Gateway | Completed | 2026-07-13 | 2026-07-13 | — | 1 | 2026-07-19 | 2026-07-22 | 4 | Easy | Blitz pass — clean |
| 017 | Load Balancers | Completed | 2026-07-14 | 2026-07-14 | — | 1 | 2026-07-22 | 2026-07-25 | 4 | Medium | RESOLVED — health check distinction now correct; NEW minor gap: forgot L4 vs L7 core difference |
| 018 | CDN | Completed | 2026-07-14 | 2026-07-14 | — | 1 | 2026-07-19 | 2026-07-22 | 4 | Easy | Blitz pass — clean |
| 019 | Content Compression & Encoding | Completed | 2026-07-14 | 2026-07-14 | — | 1 | 2026-07-19 | 2026-07-22 | 4 | Easy | Blitz pass (weak) — codec costs improved 1/3→2/3, decode-on-device still missing, watch next pass |
| 020 | Storage Engine Fundamentals | Completed | 2026-07-14 | 2026-07-14 | — | 1 | 2026-07-19 | 2026-07-22 | 4 | Medium | Blitz pass — clean checkpointing/WAL reasoning |
| 021 | Relational Databases & SQL | Completed | 2026-07-15 | 2026-07-15 | — | 1 | 2026-07-19 | 2026-07-22 | 4 | Med-Hard | Blitz pass — excellent self-constructed 3NF example |
| 022 | Indexing Deep Dive | Completed | 2026-07-20 | 2026-07-20 | — | 1 | 2026-07-22 | 2026-07-25 | 4-5 | Med-Hard | Revision pass clean — bookmark-lookup mechanism solid |
| 023 | B-Trees vs LSM-Trees | Completed | 2026-07-20 | 2026-07-20 | — | 1 | 2026-07-22 | 2026-07-25 | 4 | Medium | Revision pass clean — LSM read-stopping reasoning solid |
| 024 | Transactions & ACID | Completed | 2026-07-20 | 2026-07-20 | — | 1 | 2026-07-22 | 2026-07-25 | 4-5 | Med-Hard | Revision pass clean — ACID-vs-CAP consistency and WAL rollback both solid |
| 025 | Isolation Levels & Anomalies | Completed | 2026-07-20 | 2026-07-20 | — | 0 | 2026-07-22 (FAILED) | 2026-07-23 | 3 | Med-Hard | RESET (1st revision) — non-repeatable vs phantom distinguishing axis wrong; isolation-level decision framing too vague |
| 026 | Concurrency Control: Locks, 2PL, Deadlocks | Completed | 2026-07-25 | 2026-07-25 | — | 0 | — | 2026-07-26 | 4 | Med-Hard | Proposed shared-then-upgrade locking for Lost Update (risks lock-upgrade deadlock; corrected to X-lock at read time); said detection "causes" more deadlocks than prevention (corrected — timing-dependent, not strategy-dependent) |
| 027 | MVCC | Completed | 2026-07-25 | 2026-07-25 | — | 0 | — | 2026-07-26 | 4 | Med-Hard | None — clean pass, correctly self-identified that MVCC alone doesn't prevent Lost Update and asked for the completing mechanism (Postgres's isolation-level-dependent write-conflict detection) |
| 028 | NoSQL Overview | Completed | 2026-07-26 | 2026-07-26 | — | 0 | — | 2026-07-27 | 4-5 | Medium | None — clean pass on all 3 checkpoints (write-heavy category error, leaderless replication mechanism, schema-on-write vs schema-on-read) |
| 029 | Wide-Column Stores | Completed | 2026-07-26 | 2026-07-26 | — | 0 | — | 2026-07-27 | 4-5 | Med-Hard | None — clean pass on all 3 checkpoints (leaderless precision, LSM+replication interdependence, partition-key/one-table-per-query reasoning) |
| 030 | Document Stores | Completed | 2026-07-26 | 2026-07-26 | — | 0 | — | 2026-07-27 | 4 | Easy | Full lesson + revision file (tier only shaped live-session pace, not documentation depth). Clean understanding of nesting, flexible secondary indexing, embed-vs-reference, and MongoDB's leader-follower (not leaderless) replication model |
| 031 | Choosing a Database | Completed | 2026-07-30 | 2026-07-30 | — | 0 | — | 2026-07-31 | 4 | Medium | Practice scenario: used one document store for both content storage AND full-text search (polyglot persistence not applied under pressure, despite just learning it); missed that the system's hardest problem (concurrent edit conflict resolution) isn't a DB choice at all — both corrected |
| 032 | Caching Fundamentals | Completed | 2026-07-31 | 2026-07-31 | — | 0 | — | 2026-08-01 | 4 | Easy | Correct on cart rejection and stale-price call, but reasoning leaned on UX vibes over named criteria (read:write ratio, read-your-own-write); also treated staleness acceptability as fixed rather than display-vs-transactional-read dependent — both sharpened |
| 033 | Caching Patterns | Completed | 2026-07-31 | 2026-07-31 | — | 0 | — | 2026-08-01 | 4 | Medium | First-pass cache-aside write path omitted cache invalidation, self-corrected same session |
| 034 | Eviction Policies | Completed | 2026-08-02 | 2026-08-02 | — | 0 | — | 2026-08-03 | 4 | Easy | Claimed hashmap alone could mimic LRU (missed the linked-list ordering role); assumed TTL auto-refreshes on read (it doesn't by default) — both corrected |
| 035 | Cache Problems | Completed | 2026-08-02 | 2026-08-02 | — | 0 | — | 2026-08-03 | 5 | Med-Hard | None — clean pass on all 3 (avalanche classification, Bloom filter one-sided-error reasoning, logical-expiration-vs-mutex distinction) |
| 036 | Distributed Caching with Redis/Memcached | Not Started | — | — | — | 0 | — | — | — | — | — |
| 037 | Cache Consistency & Invalidation | Not Started | — | — | — | 0 | — | — | — | — | — |
| 038 | Vertical vs Horizontal Scaling | Not Started | — | — | — | 0 | — | — | — | — | — |
| 039 | Replication | Not Started | — | — | — | 0 | — | — | — | — | — |
| 040 | Replication Lag & Read Consistency | Not Started | — | — | — | 0 | — | — | — | — | — |
| 041 | Partitioning & Sharding | Completed | 2026-08-22 | 2026-08-22 | — | 0 | — | 2026-08-23 | 4 | Med-Hard | Credited per-shard replication only with read-scaling, omitted its primary availability/SPOF-prevention role — corrected |
| 042 | Consistent Hashing | Completed | 2026-09-16 | 2026-09-16 | — | 0 | — | 2026-09-17 | 5 | Med-Hard | Described virtual-node placement as "equidistant" spacing instead of many independently-hashed random points — self-corrected once the contradiction (requires knowing future node positions) was pointed out |
| 043 | Choosing a Shard Key | Completed | 2026-09-17 | 2026-09-17 | — | 0 | — | 2026-09-18 | 5 | Medium | Definitions were correct but needed a nudge to volunteer the requested conflicting-criteria worked example |
| 044 | Rebalancing & Resharding | Completed | 2026-09-19 | 2026-09-19 | — | 0 | — | 2026-09-20 | 5 | Medium | None — clean pass, plus a sharp follow-up question that caught an imprecision in the mentor's own explanation (copy source during a failure-triggered rebalance) |
| 045 | Why Distributed Systems Are Hard | Not Started | — | — | — | 0 | — | — | — | — | — |
| 046 | CAP Theorem | Not Started | — | — | — | 0 | — | — | — | — | — |
| 047 | PACELC | Not Started | — | — | — | 0 | — | — | — | — | — |
| 048 | Consistency Models | Not Started | — | — | — | 0 | — | — | — | — | — |
| 049 | Time, Clocks & Ordering | Not Started | — | — | — | 0 | — | — | — | — | — |
| 050 | Quorums | Not Started | — | — | — | 0 | — | — | — | — | — |
| 051 | Consensus & Leader Election | Not Started | — | — | — | 0 | — | — | — | — | — |
| 052 | Raft | Not Started | — | — | — | 0 | — | — | — | — | — |
| 053 | Paxos | Not Started | — | — | — | 0 | — | — | — | — | — |
| 054 | Distributed Transactions: 2PC & 3PC | Not Started | — | — | — | 0 | — | — | — | — | — |
| 055 | Sagas & Compensating Transactions | Not Started | — | — | — | 0 | — | — | — | — | — |
| 056 | Idempotency & Exactly-Once Semantics | Completed | 2026-11-05 | 2026-11-05 | - | 0 | - | 2026-11-06 | 5 | Med-Hard | None - clean pass; Q3 crash-window answer correct but loosely worded |
| 057 | Conflict Resolution & CRDTs | Not Started | — | — | — | 0 | — | — | — | — | — |
| 058 | Why Asynchronous Processing | Completed | 2026-11-04 | 2026-11-04 | — | 0 | — | 2026-11-05 | 5 | Easy | None - clean pass; Q2 arithmetic stopped one step short (state the resulting delay, not just the backlog) |
| 059 | Message Queues | Completed | 2026-11-09 | 2026-11-09 | - | 0 | - | 2026-11-10 | 5 | Medium | None - clean pass on ack semantics, capacity math, and dead-letter handling |
| 060 | Log-Based Streaming (Kafka) | Completed | 2026-11-28 | 2026-11-28 | - | 0 | - | 2026-11-29 | 4 | Hard | Q1 named only 'Kafka stores logs' - the replay mechanism is retention + a per-consumer offset (bookmark); rest clean |
| 061 | Delivery Guarantees | Completed | 2026-11-28 | 2026-11-28 | - | 0 | - | 2026-11-29 | 4 | Med-Hard | Left sizing arithmetic unevaluated (2nd time, with 058 Q2); chose at-most-once for notifications without naming the kind; hop-1 fix needs a deduplicating broker, not just a reused ID |
| 062 | Stream Processing | Completed | 2026-11-29 | 2026-11-29 | - | 0 | - | 2026-11-30 | 4 | Hard | Dropped a zero and a unit in sizing (3rd arithmetic slip, PERSISTENT); event time vs processing time needed a concrete example; watermark initially unanswered but re-check correct |
| 063 | Event-Driven Architecture | Not Started | — | — | — | 0 | — | — | — | — | — |
| 064 | Event Sourcing | Not Started | — | — | — | 0 | — | — | — | — | — |
| 065 | CQRS | Not Started | — | — | — | 0 | — | — | — | — | — |
| 066 | Change Data Capture & Outbox Pattern | Not Started | — | — | — | 0 | — | — | — | — | — |
| 067 | Availability Math (SLA/SLO/SLI) | Not Started | — | — | — | 0 | — | — | — | — | — |
| 068 | Fault Tolerance & Redundancy | Not Started | — | — | — | 0 | — | — | — | — | — |
| 069 | Timeout, Retry, Backoff | Not Started | — | — | — | 0 | — | — | — | — | — |
| 070 | Circuit Breaker & Bulkhead | Not Started | — | — | — | 0 | — | — | — | — | — |
| 071 | Rate Limiting & Throttling | Completed | 2026-09-27 | 2026-09-27 | — | 0 | — | 2026-09-28 | 5 | Med-Hard | None — clean pass on token-bucket selection, Redis INCR atomicity, and the N×limit multi-server trap |
| 072 | Load Shedding & Backpressure | Not Started | — | — | — | 0 | — | — | — | — | — |
| 073 | Graceful Degradation & Failover | Not Started | — | — | — | 0 | — | — | — | — | — |
| 074 | Disaster Recovery (RPO/RTO) | Not Started | — | — | — | 0 | — | — | — | — | — |
| 075 | Health Checks, Heartbeats, Failure Detection | Not Started | — | — | — | 0 | — | — | — | — | — |
| 076 | Monitoring & Metrics | Not Started | — | — | — | 0 | — | — | — | — | — |
| 077 | Logging at Scale | Not Started | — | — | — | 0 | — | — | — | — | — |
| 078 | Distributed Tracing | Not Started | — | — | — | 0 | — | — | — | — | — |
| 079 | Alerting & On-Call | Not Started | — | — | — | 0 | — | — | — | — | — |
| 080 | Security Fundamentals | Not Started | — | — | — | 0 | — | — | — | — | — |
| 081 | Authentication vs Authorization | Not Started | — | — | — | 0 | — | — | — | — | — |
| 082 | Sessions, Cookies, Tokens, JWT | Not Started | — | — | — | 0 | — | — | — | — | — |
| 083 | OAuth 2.0 & OIDC | Not Started | — | — | — | 0 | — | — | — | — | — |
| 084 | Encryption | Not Started | — | — | — | 0 | — | — | — | — | — |
| 085 | Secrets Management & Certificate Rotation | Not Started | — | — | — | 0 | — | — | — | — | — |
| 086 | API Security | Not Started | — | — | — | 0 | — | — | — | — | — |
| 087 | Multi-Tenancy & Data Isolation | Not Started | — | — | — | 0 | — | — | — | — | — |
| 088 | Privacy, Compliance & Data Residency | Not Started | — | — | — | 0 | — | — | — | — | — |
| 089 | Bloom Filters | Not Started | — | — | — | 0 | — | — | — | — | — |
| 090 | HyperLogLog | Not Started | — | — | — | 0 | — | — | — | — | — |
| 091 | Count-Min Sketch | Not Started | — | — | — | 0 | — | — | — | — | — |
| 092 | Geospatial Indexing | Not Started | — | — | — | 0 | — | — | — | — | — |
| 093 | Full-Text Search & Inverted Indexes | Not Started | — | — | — | 0 | — | — | — | — | — |
| 094 | Elasticsearch / OpenSearch | Not Started | — | — | — | 0 | — | — | — | — | — |
| 095 | Time-Series Databases | Not Started | — | — | — | 0 | — | — | — | — | — |
| 096 | Object/Blob Storage | Not Started | — | — | — | 0 | — | — | — | — | — |
| 097 | Distributed File Systems | Not Started | — | — | — | 0 | — | — | — | — | — |
| 098 | Unique ID Generation | Completed | 2026-09-21 | 2026-09-21 | — | 0 | — | 2026-09-22 | 5 | Medium | None — clean pass, plus a sharp clarifying question on timestamp-first vs machine-ID-first bit ordering (resolved with a worked counterexample) |
| 099 | Distributed Locks & Leases | Not Started | — | — | — | 0 | — | — | — | — | — |
| 100 | Service Discovery & Service Mesh | Not Started | — | — | — | 0 | — | — | — | — | — |
| 101 | Configuration & Feature Flags at Scale | Not Started | — | — | — | 0 | — | — | — | — | — |
| 102 | Monolith vs Microservices vs Modular Monolith | Not Started | — | — | — | 0 | — | — | — | — | — |
| 103 | Service Decomposition & DDD Basics | Not Started | — | — | — | 0 | — | — | — | — | — |
| 104 | API Gateway & BFF | Not Started | — | — | — | 0 | — | — | — | — | — |
| 105 | Serverless & FaaS | Not Started | — | — | — | 0 | — | — | — | — | — |
| 106 | Containers & Docker | Not Started | — | — | — | 0 | — | — | — | — | — |
| 107 | Orchestration & Kubernetes | Not Started | — | — | — | 0 | — | — | — | — | — |
| 108 | CI/CD & Deployment Strategies | Not Started | — | — | — | 0 | — | — | — | — | — |
| 109 | Infrastructure as Code & Environments | Not Started | — | — | — | 0 | — | — | — | — | — |
| 110 | Cloud Building Blocks | Not Started | — | — | — | 0 | — | — | — | — | — |
| 111 | The Full HLD Playbook (Capstone Refresher) | Not Started | — | — | — | 0 | — | — | — | — | — |
| 112 | Estimation Mastery Drill | Not Started | — | — | — | 0 | — | — | — | — | — |
| 113 | Bottleneck Hunting & Evolution | Not Started | — | — | — | 0 | — | — | — | — | — |
| 114 | Cost Reasoning in Design | Not Started | — | — | — | 0 | — | — | — | — | — |
| **R01** | **Redis — Consolidated Module** (Track R) | **Consolidated — Ready to Learn** | — | — | — | 0 | — | — | — | Med-Hard | Not yet taught. Files exist + cross-referenced. Known incoming traps carried from 036/034/033/032/017/037 are pre-listed in the revision file |

---

## LLD Topics

| ID | Title | Status | Start | Completed | Mastered | Rev# | Last Rev | Next Due | Conf | Diff | Weak Areas |
|----|-------|--------|-------|-----------|----------|------|----------|----------|------|------|------------|
| L001 | OOP Fundamentals | Completed | 2026-08-13 | 2026-08-13 | — | 0 | — | 2026-08-14 | 5 | Easy | None — clean pass, strong self-constructed encapsulation-vs-abstraction example (parking lot) |
| L002 | SOLID Principles | Completed | 2026-08-13 | 2026-08-13 | — | 0 | — | 2026-08-14 | 5 | Medium | None — clean pass on Liskov violation, SRP split with forward-looking generic sender name |
| L003 | GRASP Principles | Not Started | — | — | — | 0 | — | — | — | — | — |
| L004 | UML: Class Diagrams | Not Started | — | — | — | 0 | — | — | — | — | — |
| L005 | UML: Sequence Diagrams | Not Started | — | — | — | 0 | — | — | — | — | — |
| L006 | UML: State & Activity Diagrams | Not Started | — | — | — | 0 | — | — | — | — | — |
| L007 | Design Principles (DRY, KISS, YAGNI…) | Not Started | — | — | — | 0 | — | — | — | — | — |
| L008 | Creational Patterns | Not Started | — | — | — | 0 | — | — | — | — | — |
| L009 | Structural Patterns | Not Started | — | — | — | 0 | — | — | — | — | — |
| L010 | Behavioral Patterns | Not Started | — | — | — | 0 | — | — | — | — | — |
| L011 | Concurrency & Thread Safety | Not Started | — | — | — | 0 | — | — | — | — | — |
| L012 | Concurrency Patterns | Not Started | — | — | — | 0 | — | — | — | — | — |
| L013 | Domain & Object Modeling | Not Started | — | — | — | 0 | — | — | — | — | — |
| L014 | Dependency Injection & IoC | Not Started | — | — | — | 0 | — | — | — | — | — |
| L015 | Clean Code & Code Smells | Not Started | — | — | — | 0 | — | — | — | — | — |
| L016 | Refactoring Techniques | Not Started | — | — | — | 0 | — | — | — | — | — |
| L017 | Testing & Testability | Not Started | — | — | — | 0 | — | — | — | — | — |
| L018 | Conducting & Surviving Design Reviews | Not Started | — | — | — | 0 | — | — | — | — | — |
| L019 | The Machine-Coding Round Playbook | Not Started | — | — | — | 0 | — | — | — | — | — |

---

## Case Studies

| ID | Title | Tier | Status | Completed | Mastered | Conf | Notes |
|----|-------|------|--------|-----------|----------|------|-------|
| CS001 | TinyURL / URL Shortener | 1 | Completed | 2026-09-26 | — | 4 | Compressed-track #1; DynamoDB+Snowflake+Redis cache-aside+302 |
| CS002 | Pastebin | 1 | Not Started | — | — | — | — |
| CS003 | Rate Limiter | 1 | Completed | 2026-10-24 | — | 3 | Compressed-track #2; token bucket in Redis Lua, Cluster sized by QPS; Steps 4,6,7 needed heavy mentor help |
| CS004 | Key-Value Store / Distributed Cache | 1 | Not Started | — | — | — | — |
| CS005 | Unique ID Generator | 1 | Not Started | — | — | — | — |
| CS006 | Web Crawler | 1 | Not Started | — | — | — | — |
| CS007 | Notification System | 1 | Not Started | — | — | — | — |
| CS008 | Consistent Hashing Service | 1 | Not Started | — | — | — | — |
| CS009 | Nearby Friends / Proximity Service | 1 | Not Started | — | — | — | — |
| CS010 | Leaderboard / Top-K Service | 1 | Not Started | — | — | — | — |
| CS011 | Twitter/X Timeline & News Feed | 2 | Not Started | — | — | — | — |
| CS012 | Instagram | 2 | Not Started | — | — | — | — |
| CS013 | Facebook News Feed (Fanout Deep Dive) | 2 | Not Started | — | — | — | — |
| CS014 | WhatsApp / Messenger | 2 | Not Started | — | — | — | — |
| CS015 | Discord / Slack | 2 | Not Started | — | — | — | — |
| CS016 | YouTube | 2 | Not Started | — | — | — | — |
| CS017 | Netflix | 2 | Not Started | — | — | — | — |
| CS018 | Dropbox / Google Drive | 2 | Not Started | — | — | — | — |
| CS019 | Google Docs (Collaborative Editing) | 2 | Not Started | — | — | — | — |
| CS020 | Typeahead / Search Autocomplete | 2 | Not Started | — | — | — | — |
| CS021 | Search Engine | 2 | Not Started | — | — | — | — |
| CS022 | E-commerce / Amazon Product System | 2 | Not Started | — | — | — | — |
| CS023 | BookMyShow / Ticketmaster | 2 | Not Started | — | — | — | — |
| CS024 | Hotel/Flight Booking (Airbnb-style) | 2 | Not Started | — | — | — | — |
| CS025 | Spotify | 2 | Not Started | — | — | — | — |
| CS026 | Uber / Lyft (Ride Matching) | 3 | Not Started | — | — | — | — |
| CS027 | DoorDash / Food Delivery | 3 | Not Started | — | — | — | — |
| CS028 | Google Maps | 3 | Not Started | — | — | — | — |
| CS029 | Payment Gateway (Stripe-style) | 3 | Not Started | — | — | — | — |
| CS030 | Digital Wallet (Paytm/Google Pay) | 3 | Not Started | — | — | — | — |
| CS031 | Stock Exchange / Trading System | 3 | Not Started | — | — | — | — |
| CS032 | Ad Click Aggregation / Ad Serving | 3 | Not Started | — | — | — | — |
| CS033 | Live Sports Score (Real-Time Fanout) | 3 | Not Started | — | — | — | — |
| CS034 | Zoom / Video Conferencing | 3 | Not Started | — | — | — | — |
| CS035 | Ride ETA & Surge Pricing | 3 | Not Started | — | — | — | — |
| CS036 | Distributed Logging / Log Aggregation | 4 | Not Started | — | — | — | — |
| CS037 | Metrics & Monitoring (Datadog-style) | 4 | Not Started | — | — | — | — |
| CS038 | Distributed Task Scheduler / Cron | 4 | Not Started | — | — | — | — |
| CS039 | Workflow / Orchestration Engine | 4 | Not Started | — | — | — | — |
| CS040 | Analytics Platform (Clickstream → OLAP) | 4 | Not Started | — | — | — | — |
| CS041 | Recommendation Engine | 4 | Not Started | — | — | — | — |
| CS042 | Distributed Message Queue (Kafka-lite) | 4 | Not Started | — | — | — | — |
| CS043 | Distributed File System (GFS/HDFS-style) | 4 | Not Started | — | — | — | — |
| CS044 | Object Storage (S3-style) | 4 | Not Started | — | — | — | — |
| CS045 | Email Service | 4 | Not Started | — | — | — | — |
| CS046 | Calendar System | 4 | Not Started | — | — | — | — |
| CS047 | Auction System | 4 | Not Started | — | — | — | — |
| CS048 | Inventory Management System | 4 | Not Started | — | — | — | — |
| CS049 | CRM / Multi-Tenant Platform | 4 | Not Started | — | — | — | — |
| CS050 | Web Analytics / A/B Testing Platform | 4 | Not Started | — | — | — | — |
| CS051 | Code Deployment / CI-CD System | 4 | Not Started | — | — | — | — |
| CS052 | Online Code Judge / Sandbox | 4 | Not Started | — | — | — | — |
| CS053 | Collaborative Whiteboard | 4 | Not Started | — | — | — | — |
| CS054 | Content Moderation Pipeline | 4 | Not Started | — | — | — | — |
