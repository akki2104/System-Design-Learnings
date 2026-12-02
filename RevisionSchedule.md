# Revision Schedule (Spaced Repetition Queue)

Sorted by due date. The mentor checks this at the start of every session.
Intervals: +1, +3, +7, +15, +30, +60, +90 days from completion date.

---

## ⏸️ NOT SCHEDULED — R01 Redis (Consolidated Module)

**Added 2026-08-31.** `Topics/R01_Redis_Consolidated_Module.md` and `Revision/Revision_R01_Redis.md`
exist and are cross-referenced. **Update 2026-10-06: PARTIALLY taught** (core concepts, data structures,
Redis-as-cache, Replication/Sentinel/Cluster, rate limiting + locks, persistence/atomicity); §4.8(c)-(l)
and §5-§24 deferred just-in-time. Spaced repetition is keyed to a *completion* date, so **no R01 rows
are added to the queue below** until the module is actually completed.

**When R01 is actually completed**, add the standard seven rows (+1/+3/+7/+15/+30/+60/+90 from the real
completion date, verified against the system date on that day — see the 2026-07-20 date-correction note
below for why that verification is not optional).

The R01 revision file is still usable *right now* as a pre-interview quick-revision sheet — it just
isn't part of the spaced-repetition queue yet.

---

## REVISION BLITZ — 2026-07-19 (DATE CORRECTED — was mislabeled 2026-07-13; see 2026-07-20 note below)

Full backlog cleared (18 topics: 001-002, 006-021). Individual scattered rows below are
NOT all individually marked — this block is the authoritative record for this pass.

**PASSED — interval advances (13 topics):** 001, 002, 006, 007, 008, 010, 012, 014, 016,
018, 019 (weak, see note), 020, 021

**FAILED — reset to +1 day, due 2026-07-20 (5 topics):** 009, 011, 013, 015, 017

> **DATE CORRECTION (2026-07-20):** this entire blitz was mislabeled "2026-07-13" —
> it actually happened on 2026-07-19 (confirmed via git commit timestamp). The mentor
> anchored to a stale date early in a long multi-day chat session and never re-verified
> it as real days passed. All due-dates in this file have been recalculated from the
> correct anchor dates (git commit timestamps used as ground truth). Topics 017-020 were
> also mislabeled — actually completed 2026-07-14; Topic 021 actually completed 2026-07-15.

| Topic | Result | Note |
|-------|--------|------|
| 001 | ✅ Pass | Minor: said "traceability" instead of "Traces" |
| 002 | ✅ Pass | |
| 006 | ✅ Pass | |
| 007 | ✅ Pass | |
| 008 | ✅ Pass | Soft — named right dimensions, missed precise "obsolete anyway" framing |
| 009 | ❌ RESET | Attributed DNS hierarchy to caching instead of scale/availability/management |
| 010 | ✅ Pass | Clean |
| 011 | ❌ RESET | 3rd TLS guarantee (Authentication) not recalled — RECURRING ×2 |
| 012 | ✅ Pass | Clean |
| 013 | ❌ RESET | gRPC browser blocker — wrong reason again, RECURRING ×2 |
| 014 | ✅ Pass | Clean |
| 015 | ❌ RESET | Short-polling latency-vs-waste mechanism — RECURRING ×2, PERSISTENT |
| 016 | ✅ Pass | Clean |
| 017 | ❌ RESET | Active vs passive health check — wrong mechanism (speed vs failure-type) |
| 018 | ✅ Pass | Clean |
| 019 | ⚠️ Pass (weak) | 2/3 codec costs named (up from 1/3) — decode-on-device still missing |
| 020 | ✅ Pass | |
| 021 | ✅ Pass | |

---

| Due Date | Topic ID | Title | Interval | Status |
|----------|----------|-------|----------|--------|
| 2026-06-29 | 001 | Introduction to System Design | +1 day | Done 2026-06-30 |
| 2026-06-29 | 002 | The System Design Interview Framework | +1 day | Done 2026-06-30 |
| 2026-07-01 | 002 | The System Design Interview Framework | +3 days | Done 2026-07-01 |
| 2026-07-05 | 002 | The System Design Interview Framework | +7 days | Done 2026-07-11 |
| 2026-07-13 | 002 | The System Design Interview Framework | +15 days | Pending |
| 2026-07-28 | 002 | The System Design Interview Framework | +30 days | Pending |
| 2026-07-01 | 001 | Introduction to System Design | +3 days | Done 2026-07-01 |
| 2026-07-05 | 001 | Introduction to System Design | +7 days | Done 2026-07-11 |
| 2026-07-13 | 001 | Introduction to System Design | +15 days | Pending |
| 2026-07-28 | 001 | Introduction to System Design | +30 days | Pending |

| 2026-07-01 | 003 | Back-of-the-Envelope Estimation | +1 day | Failed 2026-07-01 — reset |
| 2026-07-02 | 003 | Back-of-the-Envelope Estimation | +1 day (reset) | Done 2026-07-11 |
| 2026-07-01 | 004 | Non-Functional Requirements | +1 day | Done 2026-07-01 |
| 2026-07-03 | 004 | Non-Functional Requirements | +3 days | Done 2026-07-11 |
| 2026-07-07 | 004 | Non-Functional Requirements | +7 days | Done 2026-07-11 |
| 2026-07-15 | 004 | Non-Functional Requirements | +15 days | Pending |
| 2026-07-30 | 004 | Non-Functional Requirements | +30 days | Pending |
| 2026-08-29 | 004 | Non-Functional Requirements | +60 days | Pending |
| 2026-09-28 | 004 | Non-Functional Requirements | +90 days | Pending |
| 2026-07-03 | 003 | Back-of-the-Envelope Estimation | +3 days | Done 2026-07-11 |
| 2026-07-07 | 003 | Back-of-the-Envelope Estimation | +7 days | Done 2026-07-11 |
| 2026-07-15 | 003 | Back-of-the-Envelope Estimation | +15 days | Pending |
| 2026-07-30 | 003 | Back-of-the-Envelope Estimation | +30 days | Pending |
| 2026-08-29 | 003 | Back-of-the-Envelope Estimation | +60 days | Pending |
| 2026-09-28 | 003 | Back-of-the-Envelope Estimation | +90 days | Pending |

| 2026-07-09 | 005 | How to Reason About Tradeoffs | +1 day | Done 2026-07-11 |
| 2026-07-11 | 005 | How to Reason About Tradeoffs | +3 days | Done 2026-07-11 |
| 2026-07-15 | 005 | How to Reason About Tradeoffs | +7 days | Pending |
| 2026-07-23 | 005 | How to Reason About Tradeoffs | +15 days | Pending |
| 2026-08-07 | 005 | How to Reason About Tradeoffs | +30 days | Pending |
| 2026-09-06 | 005 | How to Reason About Tradeoffs | +60 days | Pending |
| 2026-10-06 | 005 | How to Reason About Tradeoffs | +90 days | Pending |

| 2026-07-10 | 006 | The Client–Server Model | +1 day | Done 2026-07-11 |
| 2026-07-12 | 006 | The Client–Server Model | +3 days | Pending |
| 2026-07-16 | 006 | The Client–Server Model | +7 days | Pending |
| 2026-07-24 | 006 | The Client–Server Model | +15 days | Pending |
| 2026-08-08 | 006 | The Client–Server Model | +30 days | Pending |
| 2026-09-07 | 006 | The Client–Server Model | +60 days | Pending |
| 2026-10-07 | 006 | The Client–Server Model | +90 days | Pending |
| 2026-07-10 | 007 | IP, Ports, Sockets | +1 day | Done 2026-07-11 |
| 2026-07-12 | 007 | IP, Ports, Sockets | +3 days | Pending |
| 2026-07-16 | 007 | IP, Ports, Sockets | +7 days | Pending |
| 2026-07-24 | 007 | IP, Ports, Sockets | +15 days | Pending |
| 2026-08-08 | 007 | IP, Ports, Sockets | +30 days | Pending |
| 2026-09-07 | 007 | IP, Ports, Sockets | +60 days | Pending |
| 2026-10-07 | 007 | IP, Ports, Sockets | +90 days | Pending |

| 2026-07-10 | 008 | TCP vs UDP | +1 day | Done 2026-07-11 |
| 2026-07-12 | 008 | TCP vs UDP | +3 days | Pending |
| 2026-07-16 | 008 | TCP vs UDP | +7 days | Pending |
| 2026-07-24 | 008 | TCP vs UDP | +15 days | Pending |
| 2026-08-08 | 008 | TCP vs UDP | +30 days | Pending |
| 2026-09-07 | 008 | TCP vs UDP | +60 days | Pending |
| 2026-10-07 | 008 | TCP vs UDP | +90 days | Pending |

<!-- Rows are added here after each topic is Completed -->

| 2026-07-10 | 009 | DNS | +1 day | Done 2026-07-11 |
| 2026-07-12 | 009 | DNS | +3 days | Pending |
| 2026-07-16 | 009 | DNS | +7 days | Pending |
| 2026-07-24 | 009 | DNS | +15 days | Pending |
| 2026-08-08 | 009 | DNS | +30 days | Pending |
| 2026-09-07 | 009 | DNS | +60 days | Pending |
| 2026-10-07 | 009 | DNS | +90 days | Pending |

| 2026-07-10 | 010 | HTTP/1.1, HTTP/2, HTTP/3 | +1 day | Done 2026-07-11 |
| 2026-07-13 | 011 | HTTPS & TLS | +1 day | Pending |
| 2026-07-12 | 010 | HTTP/1.1, HTTP/2, HTTP/3 | +3 days | Pending |
| 2026-07-16 | 010 | HTTP/1.1, HTTP/2, HTTP/3 | +7 days | Pending |
| 2026-07-24 | 010 | HTTP/1.1, HTTP/2, HTTP/3 | +15 days | Pending |
| 2026-08-08 | 010 | HTTP/1.1, HTTP/2, HTTP/3 | +30 days | Pending |
| 2026-09-07 | 010 | HTTP/1.1, HTTP/2, HTTP/3 | +60 days | Pending |
| 2026-10-07 | 010 | HTTP/1.1, HTTP/2, HTTP/3 | +90 days | Pending |

| 2026-07-15 | 011 | HTTPS & TLS | +3 days | Pending |
| 2026-07-19 | 011 | HTTPS & TLS | +7 days | Pending |
| 2026-07-27 | 011 | HTTPS & TLS | +15 days | Pending |
| 2026-08-11 | 011 | HTTPS & TLS | +30 days | Pending |
| 2026-09-10 | 011 | HTTPS & TLS | +60 days | Pending |
| 2026-10-10 | 011 | HTTPS & TLS | +90 days | Pending |

| 2026-07-13 | 012 | REST API Design | +1 day | Pending |
| 2026-07-15 | 012 | REST API Design | +3 days | Pending |
| 2026-07-19 | 012 | REST API Design | +7 days | Pending |
| 2026-07-27 | 012 | REST API Design | +15 days | Pending |
| 2026-08-11 | 012 | REST API Design | +30 days | Pending |
| 2026-09-10 | 012 | REST API Design | +60 days | Pending |
| 2026-10-10 | 012 | REST API Design | +90 days | Pending |

| 2026-07-13 | 013 | RPC & gRPC | +1 day | Pending |
| 2026-07-15 | 013 | RPC & gRPC | +3 days | Pending |
| 2026-07-19 | 013 | RPC & gRPC | +7 days | Pending |
| 2026-07-27 | 013 | RPC & gRPC | +15 days | Pending |
| 2026-08-11 | 013 | RPC & gRPC | +30 days | Pending |
| 2026-09-10 | 013 | RPC & gRPC | +60 days | Pending |
| 2026-10-10 | 013 | RPC & gRPC | +90 days | Pending |

| 2026-07-13 | 014 | GraphQL | +1 day | Pending |
| 2026-07-14 | 015 | WebSockets, SSE, Polling, Long Polling | +1 day | Pending |
| 2026-07-16 | 015 | WebSockets, SSE, Polling, Long Polling | +3 days | Pending |
| 2026-07-20 | 015 | WebSockets, SSE, Polling, Long Polling | +7 days | Pending |
| 2026-07-28 | 015 | WebSockets, SSE, Polling, Long Polling | +15 days | Pending |
| 2026-08-12 | 015 | WebSockets, SSE, Polling, Long Polling | +30 days | Pending |
| 2026-09-11 | 015 | WebSockets, SSE, Polling, Long Polling | +60 days | Pending |
| 2026-10-11 | 015 | WebSockets, SSE, Polling, Long Polling | +90 days | Pending |

| 2026-07-14 | 016 | Forward Proxy, Reverse Proxy, API Gateway | +1 day | Pending |
| 2026-07-16 | 016 | Forward Proxy, Reverse Proxy, API Gateway | +3 days | Pending |
| 2026-07-20 | 016 | Forward Proxy, Reverse Proxy, API Gateway | +7 days | Pending |
| 2026-07-28 | 016 | Forward Proxy, Reverse Proxy, API Gateway | +15 days | Pending |
| 2026-08-12 | 016 | Forward Proxy, Reverse Proxy, API Gateway | +30 days | Pending |
| 2026-09-11 | 016 | Forward Proxy, Reverse Proxy, API Gateway | +60 days | Pending |
| 2026-10-11 | 016 | Forward Proxy, Reverse Proxy, API Gateway | +90 days | Pending |
| 2026-07-15 | 014 | GraphQL | +3 days | Pending |
| 2026-07-19 | 014 | GraphQL | +7 days | Pending |
| 2026-07-27 | 014 | GraphQL | +15 days | Pending |
| 2026-08-11 | 014 | GraphQL | +30 days | Pending |
| 2026-09-10 | 014 | GraphQL | +60 days | Pending |
| 2026-10-10 | 014 | GraphQL | +90 days | Pending |

| 2026-07-14 | 017 | Load Balancers | +1 day | Pending |
| 2026-07-16 | 017 | Load Balancers | +3 days | Pending |
| 2026-07-20 | 017 | Load Balancers | +7 days | Pending |
| 2026-07-28 | 017 | Load Balancers | +15 days | Pending |
| 2026-08-12 | 017 | Load Balancers | +30 days | Pending |
| 2026-09-11 | 017 | Load Balancers | +60 days | Pending |
| 2026-10-11 | 017 | Load Balancers | +90 days | Pending |

| 2026-07-14 | 018 | CDN | +1 day | Pending |
| 2026-07-16 | 018 | CDN | +3 days | Pending |
| 2026-07-20 | 018 | CDN | +7 days | Pending |
| 2026-07-28 | 018 | CDN | +15 days | Pending |
| 2026-08-12 | 018 | CDN | +30 days | Pending |
| 2026-09-11 | 018 | CDN | +60 days | Pending |
| 2026-10-11 | 018 | CDN | +90 days | Pending |

| 2026-07-14 | 019 | Content Compression & Encoding | +1 day | Pending |
| 2026-07-16 | 019 | Content Compression & Encoding | +3 days | Pending |
| 2026-07-20 | 019 | Content Compression & Encoding | +7 days | Pending |
| 2026-07-28 | 019 | Content Compression & Encoding | +15 days | Pending |
| 2026-08-12 | 019 | Content Compression & Encoding | +30 days | Pending |
| 2026-09-11 | 019 | Content Compression & Encoding | +60 days | Pending |
| 2026-10-11 | 019 | Content Compression & Encoding | +90 days | Pending |

| 2026-07-14 | 020 | Storage Engine Fundamentals | +1 day | Pending |
| 2026-07-16 | 020 | Storage Engine Fundamentals | +3 days | Pending |
| 2026-07-20 | 020 | Storage Engine Fundamentals | +7 days | Pending |
| 2026-07-28 | 020 | Storage Engine Fundamentals | +15 days | Pending |
| 2026-08-12 | 020 | Storage Engine Fundamentals | +30 days | Pending |
| 2026-09-11 | 020 | Storage Engine Fundamentals | +60 days | Pending |
| 2026-10-11 | 020 | Storage Engine Fundamentals | +90 days | Pending |

| 2026-07-14 | 021 | Relational Databases & SQL | +1 day | Pending |
| 2026-07-16 | 021 | Relational Databases & SQL | +3 days | Pending |
| 2026-07-20 | 021 | Relational Databases & SQL | +7 days | Pending |
| 2026-07-28 | 021 | Relational Databases & SQL | +15 days | Pending |
| 2026-08-12 | 021 | Relational Databases & SQL | +30 days | Pending |
| 2026-09-11 | 021 | Relational Databases & SQL | +60 days | Pending |
| 2026-10-11 | 021 | Relational Databases & SQL | +90 days | Pending |

---

## RESET ROWS — failed 2026-07-19 revision blitz (date-corrected), interval reset to +1 day

| 2026-07-20 | 009 | DNS | +1 day (reset) | Pending — DUE TODAY |
| 2026-07-20 | 011 | HTTPS & TLS | +1 day (reset) | Pending — DUE TODAY — PERSISTENT (2nd fail) |
| 2026-07-20 | 013 | RPC & gRPC | +1 day (reset) | Pending — DUE TODAY — PERSISTENT (2nd fail) |
| 2026-07-20 | 015 | WebSockets, SSE, Polling, Long Polling | +1 day (reset) | Pending — DUE TODAY — PERSISTENT (2nd fail) |
| 2026-07-20 | 017 | Load Balancers | +1 day (reset) | Pending — DUE TODAY |

| 2026-07-21 | 022 | Indexing Deep Dive | +1 day | Pending |
| 2026-07-23 | 022 | Indexing Deep Dive | +3 days | Pending |
| 2026-07-27 | 022 | Indexing Deep Dive | +7 days | Pending |
| 2026-08-04 | 022 | Indexing Deep Dive | +15 days | Pending |
| 2026-08-19 | 022 | Indexing Deep Dive | +30 days | Pending |
| 2026-09-18 | 022 | Indexing Deep Dive | +60 days | Pending |
| 2026-10-18 | 022 | Indexing Deep Dive | +90 days | Pending |

---

> **NOTE (2026-07-20):** many scattered "Pending" rows above (for topics 001-002, 006-021)
> show due-dates computed from the ORIGINAL (correct at the time) completion dates and
> are mostly still valid — only the entries affected by the date-mislabeling bug are the
> REVISION BLITZ block and RESET ROWS above, both now corrected. Progress.md's HLD table
> is the authoritative source for each topic's actual "Next Due" date going forward —
> refer to it, not to individually hunting through this file's scattered rows.

| 2026-07-21 | 023 | B-Trees vs LSM-Trees | +1 day | Pending |
| 2026-07-23 | 023 | B-Trees vs LSM-Trees | +3 days | Pending |
| 2026-07-27 | 023 | B-Trees vs LSM-Trees | +7 days | Pending |
| 2026-08-04 | 023 | B-Trees vs LSM-Trees | +15 days | Pending |
| 2026-08-19 | 023 | B-Trees vs LSM-Trees | +30 days | Pending |
| 2026-09-18 | 023 | B-Trees vs LSM-Trees | +60 days | Pending |
| 2026-10-18 | 023 | B-Trees vs LSM-Trees | +90 days | Pending |

| 2026-07-21 | 024 | Transactions & ACID | +1 day | Pending |
| 2026-07-23 | 024 | Transactions & ACID | +3 days | Pending |
| 2026-07-27 | 024 | Transactions & ACID | +7 days | Pending |
| 2026-08-04 | 024 | Transactions & ACID | +15 days | Pending |
| 2026-08-19 | 024 | Transactions & ACID | +30 days | Pending |
| 2026-09-18 | 024 | Transactions & ACID | +60 days | Pending |
| 2026-10-18 | 024 | Transactions & ACID | +90 days | Pending |

| 2026-07-21 | 025 | Isolation Levels & Anomalies | +1 day | Pending |
| 2026-07-23 | 025 | Isolation Levels & Anomalies | +3 days | Pending |
| 2026-07-27 | 025 | Isolation Levels & Anomalies | +7 days | Pending |
| 2026-08-04 | 025 | Isolation Levels & Anomalies | +15 days | Pending |
| 2026-08-19 | 025 | Isolation Levels & Anomalies | +30 days | Pending |
| 2026-09-18 | 025 | Isolation Levels & Anomalies | +60 days | Pending |
| 2026-10-18 | 025 | Isolation Levels & Anomalies | +90 days | Pending |

---

## REVISION SESSION — 2026-07-22 (9 topics: covering full topic content, not just weak points)

**PASSED — interval advances (7 topics):** 009 (weak, see note), 011 (RESOLVED, persistent cleared),
017 (RESOLVED, persistent cleared), 022, 023, 024 — all clean

**FAILED — reset to +1 day, due 2026-07-23 (2 topics):** 013 (PERSISTENT ×3), 025 (1st revision, failed)

| Topic | Result | Note |
|-------|--------|------|
| 009 | ✅ Pass (weak) | Scale + availability correct; still missing "management" as 3rd DNS reason |
| 011 | ✅ Pass — RESOLVED | All 3 TLS guarantees clean. No longer persistent. |
| 013 | ❌ RESET | Browser gRPC blocker: 3rd DIFFERENT wrong reason across 3 sessions. PERSISTENT ×3 — needs mnemonic drill next time, not conceptual re-explanation. |
| 015 | (not due — already reset 2026-07-20, next due 2026-07-21, covered separately) | — |
| 017 | ✅ Pass — RESOLVED | Health check functional-failure distinction now correct. New minor gap: forgot L4 vs L7. |
| 022 | ✅ Pass | Clean — bookmark lookup mechanism solid |
| 023 | ✅ Pass | Clean — LSM read-stopping reasoning solid |
| 024 | ✅ Pass | Clean — ACID-vs-CAP consistency, WAL rollback both solid |
| 025 | ❌ RESET | First revision failed both sub-questions — non-repeatable/phantom axis wrong, isolation-level decision framing too vague |

> **Note on 015:** also drilled in this session (persistent ×3 — same shallow "wasted requests" answer).
> Teaching method switched to a concrete numeric walkthrough. Reset to +1 day, due 2026-07-23.

| 2026-07-23 | 013 | RPC & gRPC | +1 day (reset, 3rd time) | Pending — PERSISTENT, needs mnemonic drill |
| 2026-07-23 | 015 | WebSockets, SSE, Polling, Long Polling | +1 day (reset, 3rd time) | Pending — PERSISTENT, numeric approach tried |
| 2026-07-23 | 025 | Isolation Levels & Anomalies | +1 day (reset) | Pending — first revision failed |

| 2026-07-26 | 026 | Concurrency Control: Locks, 2PL, Deadlocks | +1 day | Pending |
| 2026-07-28 | 026 | Concurrency Control: Locks, 2PL, Deadlocks | +3 days | Pending |
| 2026-08-01 | 026 | Concurrency Control: Locks, 2PL, Deadlocks | +7 days | Pending |
| 2026-08-09 | 026 | Concurrency Control: Locks, 2PL, Deadlocks | +15 days | Pending |
| 2026-08-24 | 026 | Concurrency Control: Locks, 2PL, Deadlocks | +30 days | Pending |
| 2026-09-23 | 026 | Concurrency Control: Locks, 2PL, Deadlocks | +60 days | Pending |
| 2026-10-23 | 026 | Concurrency Control: Locks, 2PL, Deadlocks | +90 days | Pending |

| 2026-07-26 | 027 | MVCC | +1 day | Pending |
| 2026-07-28 | 027 | MVCC | +3 days | Pending |
| 2026-08-01 | 027 | MVCC | +7 days | Pending |
| 2026-08-09 | 027 | MVCC | +15 days | Pending |
| 2026-08-24 | 027 | MVCC | +30 days | Pending |
| 2026-09-23 | 027 | MVCC | +60 days | Pending |
| 2026-10-23 | 027 | MVCC | +90 days | Pending |

| 2026-07-27 | 028 | NoSQL Overview | +1 day | Pending |
| 2026-07-29 | 028 | NoSQL Overview | +3 days | Pending |
| 2026-08-02 | 028 | NoSQL Overview | +7 days | Pending |
| 2026-08-10 | 028 | NoSQL Overview | +15 days | Pending |
| 2026-08-25 | 028 | NoSQL Overview | +30 days | Pending |
| 2026-09-24 | 028 | NoSQL Overview | +60 days | Pending |
| 2026-10-24 | 028 | NoSQL Overview | +90 days | Pending |

| 2026-07-27 | 029 | Wide-Column Stores | +1 day | Pending |
| 2026-07-29 | 029 | Wide-Column Stores | +3 days | Pending |
| 2026-08-02 | 029 | Wide-Column Stores | +7 days | Pending |
| 2026-08-10 | 029 | Wide-Column Stores | +15 days | Pending |
| 2026-08-25 | 029 | Wide-Column Stores | +30 days | Pending |
| 2026-09-24 | 029 | Wide-Column Stores | +60 days | Pending |
| 2026-10-24 | 029 | Wide-Column Stores | +90 days | Pending |

| 2026-07-27 | 030 | Document Stores | +1 day | Pending |
| 2026-07-29 | 030 | Document Stores | +3 days | Pending |
| 2026-08-02 | 030 | Document Stores | +7 days | Pending |
| 2026-08-10 | 030 | Document Stores | +15 days | Pending |
| 2026-08-25 | 030 | Document Stores | +30 days | Pending |
| 2026-09-24 | 030 | Document Stores | +60 days | Pending |
| 2026-10-24 | 030 | Document Stores | +90 days | Pending |

| 2026-07-31 | 031 | Choosing a Database | +1 day | Pending |
| 2026-08-02 | 031 | Choosing a Database | +3 days | Pending |
| 2026-08-06 | 031 | Choosing a Database | +7 days | Pending |
| 2026-08-14 | 031 | Choosing a Database | +15 days | Pending |
| 2026-08-29 | 031 | Choosing a Database | +30 days | Pending |
| 2026-09-28 | 031 | Choosing a Database | +60 days | Pending |
| 2026-10-28 | 031 | Choosing a Database | +90 days | Pending |

| 2026-08-01 | 032 | Caching Fundamentals | +1 day | Pending |
| 2026-08-03 | 032 | Caching Fundamentals | +3 days | Pending |
| 2026-08-07 | 032 | Caching Fundamentals | +7 days | Pending |
| 2026-08-15 | 032 | Caching Fundamentals | +15 days | Pending |
| 2026-08-30 | 032 | Caching Fundamentals | +30 days | Pending |
| 2026-09-29 | 032 | Caching Fundamentals | +60 days | Pending |
| 2026-10-29 | 032 | Caching Fundamentals | +90 days | Pending |

| 2026-08-01 | 033 | Caching Patterns | +1 day | Pending |
| 2026-08-03 | 033 | Caching Patterns | +3 days | Pending |
| 2026-08-07 | 033 | Caching Patterns | +7 days | Pending |
| 2026-08-15 | 033 | Caching Patterns | +15 days | Pending |
| 2026-08-30 | 033 | Caching Patterns | +30 days | Pending |
| 2026-09-29 | 033 | Caching Patterns | +60 days | Pending |
| 2026-10-29 | 033 | Caching Patterns | +90 days | Pending |

| 2026-08-03 | 034 | Eviction Policies | +1 day | Pending |
| 2026-08-05 | 034 | Eviction Policies | +3 days | Pending |
| 2026-08-09 | 034 | Eviction Policies | +7 days | Pending |
| 2026-08-17 | 034 | Eviction Policies | +15 days | Pending |
| 2026-09-01 | 034 | Eviction Policies | +30 days | Pending |
| 2026-10-01 | 034 | Eviction Policies | +60 days | Pending |
| 2026-10-31 | 034 | Eviction Policies | +90 days | Pending |

| 2026-08-03 | 035 | Cache Problems | +1 day | Pending |
| 2026-08-05 | 035 | Cache Problems | +3 days | Pending |
| 2026-08-09 | 035 | Cache Problems | +7 days | Pending |
| 2026-08-17 | 035 | Cache Problems | +15 days | Pending |
| 2026-09-01 | 035 | Cache Problems | +30 days | Pending |
| 2026-10-01 | 035 | Cache Problems | +60 days | Pending |
| 2026-10-31 | 035 | Cache Problems | +90 days | Pending |

| 2026-08-05 | 036 | Distributed Caching with Redis/Memcached | +1 day | Pending |
| 2026-08-07 | 036 | Distributed Caching with Redis/Memcached | +3 days | Pending |
| 2026-08-11 | 036 | Distributed Caching with Redis/Memcached | +7 days | Pending |
| 2026-08-19 | 036 | Distributed Caching with Redis/Memcached | +15 days | Pending |
| 2026-09-03 | 036 | Distributed Caching with Redis/Memcached | +30 days | Pending |
| 2026-10-03 | 036 | Distributed Caching with Redis/Memcached | +60 days | Pending |
| 2026-11-02 | 036 | Distributed Caching with Redis/Memcached | +90 days | Pending |

| 2026-08-07 | 037 | Cache Consistency & Invalidation | +1 day | Pending |
| 2026-08-09 | 037 | Cache Consistency & Invalidation | +3 days | Pending |
| 2026-08-13 | 037 | Cache Consistency & Invalidation | +7 days | Pending |
| 2026-08-21 | 037 | Cache Consistency & Invalidation | +15 days | Pending |
| 2026-09-05 | 037 | Cache Consistency & Invalidation | +30 days | Pending |
| 2026-10-05 | 037 | Cache Consistency & Invalidation | +60 days | Pending |
| 2026-11-04 | 037 | Cache Consistency & Invalidation | +90 days | Pending |

| 2026-08-14 | L001 | OOP Fundamentals | +1 day | Pending |
| 2026-08-16 | L001 | OOP Fundamentals | +3 days | Pending |
| 2026-08-20 | L001 | OOP Fundamentals | +7 days | Pending |
| 2026-08-28 | L001 | OOP Fundamentals | +15 days | Pending |
| 2026-09-12 | L001 | OOP Fundamentals | +30 days | Pending |
| 2026-10-12 | L001 | OOP Fundamentals | +60 days | Pending |
| 2026-11-11 | L001 | OOP Fundamentals | +90 days | Pending |

| 2026-08-14 | L002 | SOLID Principles | +1 day | Pending |
| 2026-08-16 | L002 | SOLID Principles | +3 days | Pending |
| 2026-08-20 | L002 | SOLID Principles | +7 days | Pending |
| 2026-08-28 | L002 | SOLID Principles | +15 days | Pending |
| 2026-09-12 | L002 | SOLID Principles | +30 days | Pending |
| 2026-10-12 | L002 | SOLID Principles | +60 days | Pending |
| 2026-11-11 | L002 | SOLID Principles | +90 days | Pending |

| 2026-08-18 | 038 | Vertical vs Horizontal Scaling | +1 day | Pending |
| 2026-08-20 | 038 | Vertical vs Horizontal Scaling | +3 days | Pending |
| 2026-08-24 | 038 | Vertical vs Horizontal Scaling | +7 days | Pending |
| 2026-09-01 | 038 | Vertical vs Horizontal Scaling | +15 days | Pending |
| 2026-09-16 | 038 | Vertical vs Horizontal Scaling | +30 days | Pending |
| 2026-10-16 | 038 | Vertical vs Horizontal Scaling | +60 days | Pending |
| 2026-11-15 | 038 | Vertical vs Horizontal Scaling | +90 days | Pending |

| 2026-08-18 | 039 | Replication | +1 day | Pending |
| 2026-08-20 | 039 | Replication | +3 days | Pending |
| 2026-08-24 | 039 | Replication | +7 days | Pending |
| 2026-09-01 | 039 | Replication | +15 days | Pending |
| 2026-09-16 | 039 | Replication | +30 days | Pending |
| 2026-10-16 | 039 | Replication | +60 days | Pending |
| 2026-11-15 | 039 | Replication | +90 days | Pending |

| 2026-08-21 | 040 | Replication Lag & Read-Your-Writes | +1 day | Pending |
| 2026-08-23 | 040 | Replication Lag & Read-Your-Writes | +3 days | Pending |
| 2026-08-27 | 040 | Replication Lag & Read-Your-Writes | +7 days | Pending |
| 2026-09-04 | 040 | Replication Lag & Read-Your-Writes | +15 days | Pending |
| 2026-09-19 | 040 | Replication Lag & Read-Your-Writes | +30 days | Pending |
| 2026-10-19 | 040 | Replication Lag & Read-Your-Writes | +60 days | Pending |
| 2026-11-18 | 040 | Replication Lag & Read-Your-Writes | +90 days | Pending |

| 2026-08-23 | 041 | Partitioning & Sharding | +1 day | Pending |
| 2026-08-25 | 041 | Partitioning & Sharding | +3 days | Pending |
| 2026-08-29 | 041 | Partitioning & Sharding | +7 days | Pending |
| 2026-09-06 | 041 | Partitioning & Sharding | +15 days | Pending |
| 2026-09-21 | 041 | Partitioning & Sharding | +30 days | Pending |
| 2026-10-21 | 041 | Partitioning & Sharding | +60 days | Pending |
| 2026-11-20 | 041 | Partitioning & Sharding | +90 days | Pending |

| 2026-09-17 | 042 | Consistent Hashing | +1 day | Pending |
| 2026-09-19 | 042 | Consistent Hashing | +3 days | Pending |
| 2026-09-23 | 042 | Consistent Hashing | +7 days | Pending |
| 2026-10-01 | 042 | Consistent Hashing | +15 days | Pending |
| 2026-10-16 | 042 | Consistent Hashing | +30 days | Pending |
| 2026-11-15 | 042 | Consistent Hashing | +60 days | Pending |
| 2026-12-15 | 042 | Consistent Hashing | +90 days | Pending |

| 2026-09-18 | 043 | Choosing a Shard Key | +1 day | Pending |
| 2026-09-20 | 043 | Choosing a Shard Key | +3 days | Pending |
| 2026-09-24 | 043 | Choosing a Shard Key | +7 days | Pending |
| 2026-10-02 | 043 | Choosing a Shard Key | +15 days | Pending |
| 2026-10-17 | 043 | Choosing a Shard Key | +30 days | Pending |
| 2026-11-16 | 043 | Choosing a Shard Key | +60 days | Pending |
| 2026-12-16 | 043 | Choosing a Shard Key | +90 days | Pending |

| 2026-09-20 | 044 | Rebalancing & Resharding | +1 day | Pending |
| 2026-09-22 | 044 | Rebalancing & Resharding | +3 days | Pending |
| 2026-09-26 | 044 | Rebalancing & Resharding | +7 days | Pending |
| 2026-10-04 | 044 | Rebalancing & Resharding | +15 days | Pending |
| 2026-10-19 | 044 | Rebalancing & Resharding | +30 days | Pending |
| 2026-11-18 | 044 | Rebalancing & Resharding | +60 days | Pending |
| 2026-12-18 | 044 | Rebalancing & Resharding | +90 days | Pending |

| 2026-09-22 | 098 | Unique ID Generation (Snowflake, ULID) | +1 day | Pending |
| 2026-09-24 | 098 | Unique ID Generation (Snowflake, ULID) | +3 days | Pending |
| 2026-09-28 | 098 | Unique ID Generation (Snowflake, ULID) | +7 days | Pending |
| 2026-10-06 | 098 | Unique ID Generation (Snowflake, ULID) | +15 days | Pending |
| 2026-10-21 | 098 | Unique ID Generation (Snowflake, ULID) | +30 days | Pending |
| 2026-11-20 | 098 | Unique ID Generation (Snowflake, ULID) | +60 days | Pending |
| 2026-12-20 | 098 | Unique ID Generation (Snowflake, ULID) | +90 days | Pending |

| 2026-09-28 | 071 | Rate Limiting & Throttling | +1 day | Pending |
| 2026-09-30 | 071 | Rate Limiting & Throttling | +3 days | Pending |
| 2026-10-04 | 071 | Rate Limiting & Throttling | +7 days | Pending |
| 2026-10-12 | 071 | Rate Limiting & Throttling | +15 days | Pending |
| 2026-10-27 | 071 | Rate Limiting & Throttling | +30 days | Pending |
| 2026-11-26 | 071 | Rate Limiting & Throttling | +60 days | Pending |
| 2026-12-26 | 071 | Rate Limiting & Throttling | +90 days | Pending |

| 2026-11-05 | 058 | Why Asynchronous Processing | +1 day | Pending |
| 2026-11-07 | 058 | Why Asynchronous Processing | +3 days | Pending |
| 2026-11-11 | 058 | Why Asynchronous Processing | +7 days | Pending |
| 2026-11-19 | 058 | Why Asynchronous Processing | +15 days | Pending |
| 2026-12-04 | 058 | Why Asynchronous Processing | +30 days | Pending |
| 2027-01-03 | 058 | Why Asynchronous Processing | +60 days | Pending |
| 2027-02-02 | 058 | Why Asynchronous Processing | +90 days | Pending |

| 2026-11-06 | 056 | Idempotency & Exactly-Once Semantics | +1 day | Pending |
| 2026-11-08 | 056 | Idempotency & Exactly-Once Semantics | +3 days | Pending |
| 2026-11-12 | 056 | Idempotency & Exactly-Once Semantics | +7 days | Pending |
| 2026-11-20 | 056 | Idempotency & Exactly-Once Semantics | +15 days | Pending |
| 2026-12-05 | 056 | Idempotency & Exactly-Once Semantics | +30 days | Pending |
| 2027-01-04 | 056 | Idempotency & Exactly-Once Semantics | +60 days | Pending |
| 2027-02-03 | 056 | Idempotency & Exactly-Once Semantics | +90 days | Pending |

| 2026-11-10 | 059 | Message Queues | +1 day | Pending |
| 2026-11-12 | 059 | Message Queues | +3 days | Pending |
| 2026-11-16 | 059 | Message Queues | +7 days | Pending |
| 2026-11-24 | 059 | Message Queues | +15 days | Pending |
| 2026-12-09 | 059 | Message Queues | +30 days | Pending |
| 2027-01-08 | 059 | Message Queues | +60 days | Pending |
| 2027-02-07 | 059 | Message Queues | +90 days | Pending |

| 2026-11-29 | 060 | Log-Based Streaming (Kafka) | +1 day | Pending |
| 2026-12-01 | 060 | Log-Based Streaming (Kafka) | +3 days | Pending |
| 2026-12-05 | 060 | Log-Based Streaming (Kafka) | +7 days | Pending |
| 2026-12-13 | 060 | Log-Based Streaming (Kafka) | +15 days | Pending |
| 2026-12-28 | 060 | Log-Based Streaming (Kafka) | +30 days | Pending |
| 2027-01-27 | 060 | Log-Based Streaming (Kafka) | +60 days | Pending |
| 2027-02-26 | 060 | Log-Based Streaming (Kafka) | +90 days | Pending |

| 2026-11-29 | 061 | Delivery Guarantees | +1 day | Pending |
| 2026-12-01 | 061 | Delivery Guarantees | +3 days | Pending |
| 2026-12-05 | 061 | Delivery Guarantees | +7 days | Pending |
| 2026-12-13 | 061 | Delivery Guarantees | +15 days | Pending |
| 2026-12-28 | 061 | Delivery Guarantees | +30 days | Pending |
| 2027-01-27 | 061 | Delivery Guarantees | +60 days | Pending |
| 2027-02-26 | 061 | Delivery Guarantees | +90 days | Pending |

| 2026-11-30 | 062 | Stream Processing | +1 day | Pending |
| 2026-12-02 | 062 | Stream Processing | +3 days | Pending |
| 2026-12-06 | 062 | Stream Processing | +7 days | Pending |
| 2026-12-14 | 062 | Stream Processing | +15 days | Pending |
| 2026-12-29 | 062 | Stream Processing | +30 days | Pending |
| 2027-01-28 | 062 | Stream Processing | +60 days | Pending |
| 2027-02-27 | 062 | Stream Processing | +90 days | Pending |

| 2026-11-30 | 063 | Event-Driven Architecture | +1 day | Pending |
| 2026-12-02 | 063 | Event-Driven Architecture | +3 days | Pending |
| 2026-12-06 | 063 | Event-Driven Architecture | +7 days | Pending |
| 2026-12-14 | 063 | Event-Driven Architecture | +15 days | Pending |
| 2026-12-29 | 063 | Event-Driven Architecture | +30 days | Pending |
| 2027-01-28 | 063 | Event-Driven Architecture | +60 days | Pending |
| 2027-02-27 | 063 | Event-Driven Architecture | +90 days | Pending |

| 2026-11-30 | 065 | CQRS | +1 day | Pending |
| 2026-12-02 | 065 | CQRS | +3 days | Pending |
| 2026-12-06 | 065 | CQRS | +7 days | Pending |
| 2026-12-14 | 065 | CQRS | +15 days | Pending |
| 2026-12-29 | 065 | CQRS | +30 days | Pending |
| 2027-01-28 | 065 | CQRS | +60 days | Pending |
| 2027-02-27 | 065 | CQRS | +90 days | Pending |

| 2026-11-30 | 066 | CDC & Outbox Pattern | +1 day | Pending |
| 2026-12-02 | 066 | CDC & Outbox Pattern | +3 days | Pending |
| 2026-12-06 | 066 | CDC & Outbox Pattern | +7 days | Pending |
| 2026-12-14 | 066 | CDC & Outbox Pattern | +15 days | Pending |
| 2026-12-29 | 066 | CDC & Outbox Pattern | +30 days | Pending |
| 2027-01-28 | 066 | CDC & Outbox Pattern | +60 days | Pending |
| 2027-02-27 | 066 | CDC & Outbox Pattern | +90 days | Pending |

| 2026-11-30 | 096 | Object/Blob Storage | +1 day | Pending |
| 2026-12-02 | 096 | Object/Blob Storage | +3 days | Pending |
| 2026-12-06 | 096 | Object/Blob Storage | +7 days | Pending |
| 2026-12-14 | 096 | Object/Blob Storage | +15 days | Pending |
| 2026-12-29 | 096 | Object/Blob Storage | +30 days | Pending |
| 2027-01-28 | 096 | Object/Blob Storage | +60 days | Pending |
| 2027-02-27 | 096 | Object/Blob Storage | +90 days | Pending |

| 2026-12-03 | R01b | News Feed Fan-Out & Redis Timelines | +1 day | Pending |
| 2026-12-05 | R01b | News Feed Fan-Out & Redis Timelines | +3 days | Pending |
| 2026-12-09 | R01b | News Feed Fan-Out & Redis Timelines | +7 days | Pending |
| 2026-12-17 | R01b | News Feed Fan-Out & Redis Timelines | +15 days | Pending |
| 2027-01-01 | R01b | News Feed Fan-Out & Redis Timelines | +30 days | Pending |
| 2027-01-31 | R01b | News Feed Fan-Out & Redis Timelines | +60 days | Pending |
| 2027-03-02 | R01b | News Feed Fan-Out & Redis Timelines | +90 days | Pending |
