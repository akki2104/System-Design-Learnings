# Topic 096: Object / Blob Storage (S3 model)

**Module:** 9 (storage/media) — taught early in the batch of prerequisites for Case Study #3 — Twitter / News Feed
**Tier:** 🔴 MUST
**Completed:** 2026-11-29
**Confidence:** 4/5

---

## 1. Why This Topic Exists

A user attaches a 4 MB photo to a tweet. Where does it go?

- **In the SQL DB as a BLOB column:** bloats the DB, slows backups and replication, wastes expensive DB I/O on dumb bytes; the DB isn't built to stream large files.
- **On the app server's disk:** the next request may hit a server that doesn't have it, disks fill up, and servers become stateful (replicating files between servers wastes their resources).
- **In object storage** — what it's for. Appears in almost every design that handles files.

---

## 2. What Object Storage Is

A flat store of **objects**: bytes + metadata, addressed by a **key**, inside a **bucket**.

```
bucket "tweet-media"
  key "u/42/2026/11/photo-9f3a.jpg" → [bytes] + metadata (content-type, size, tags)
```
- **No real folders:** "/" is just a character in the key.
- **No in-place edit:** write a whole object, read a whole object (or a byte range), delete it; overwrite replaces it entirely.
- Accessed over **HTTP APIs** (PUT/GET/DELETE), not mounted like a disk.
- Examples: Amazon S3, Google Cloud Storage, Azure Blob; open-source MinIO, Ceph.

| Storage type | Shape | Use |
|---|---|---|
| **Block** (EBS) | Raw disk attached to one server | Databases, OS disks |
| **File** (NFS/EFS) | Shared hierarchical folders | Shared file systems between servers |
| **Object** (S3) | Flat key → blob over HTTP | Photos, videos, backups, logs, static assets at huge scale |

---

## 3. Durability, Availability, Consistency

- **Durability** (will the bytes survive?): S3 advertises 11 nines. Mechanism: each object is stored redundantly across multiple devices and **availability zones**, via replication or **erasure coding** (split into fragments + parity; any enough fragments rebuild the object; more space-efficient than 3 full copies). Multi-region needs explicit cross-region replication.
- **Availability** (can I read it right now?): separate and lower (e.g. 99.99%).
- **Consistency:** S3 now offers strong read-after-write; older systems were eventually consistent — state carefully.

---

## 4. Core Pattern: Metadata in the DB, Bytes in Object Storage

```
DB (small, queryable):                          Object storage (big, dumb):
tweet_id, author_id, text,                      "u/42/2026/11/photo-9f3a.jpg"
media_key, size, content_type, created_at
```
The DB stores the **key (pointer)**; the bytes live in the bucket.

---

## 5. Upload Flow: Pre-signed URLs

Naive: client → API server → storage means every byte passes through your servers.

```
1. Client → API: "upload photo.jpg (4 MB, image/jpeg)"
2. API checks authn/authz/limits, generates a short-lived SIGNED URL for ONE key + operation (e.g. 10 min)
3. API → Client: URL + key
4. Client PUTs the bytes DIRECTLY to storage
5. Storage emits an "upload complete" event → processing / DB update
```
- **Saves:** your servers never carry the bytes (bandwidth, CPU, connections).
- **Safe because:** auth is checked before the URL is issued, **and** the URL is cryptographically signed for a specific key, operation and expiry; the client can't alter it and holds no credentials.
- Same idea for **private downloads:** an expiring pre-signed GET URL.

---

## 6. Large Files: Multipart Upload

One 2 GB request over a flaky link fails and restarts from zero. Instead: split into parts (e.g. 8 MB), upload **in parallel**, retry **only failed parts**, then "complete" so the store assembles them. Gains: speed, resumability.

---

## 7. Serving Files: CDN in Front

```
User → CDN edge (cached copy) ── miss ──► Object storage (origin)
```
Content-hashed or versioned keys (`photo-9f3a.jpg`) can be cached for a very long time with no invalidation; a new version is a new key.

---

## 8. Storage Classes and Lifecycle

| Class | Use | Trade |
|---|---|---|
| Standard (hot) | Frequent access | Highest storage cost, fast |
| Infrequent access | Occasional | Cheaper storage, retrieval fee |
| Archive/cold (Glacier) | Rare, compliance | Cheapest; retrieval minutes to hours |

A **lifecycle policy** automates transitions (e.g. IA after 30 days, archive after 90, delete after 365). Also **versioning** (guard against accidental overwrite/delete) and expiry of abandoned multipart uploads.

---

## 9. Processing After Upload (pays off Module 6)

```
upload complete → storage event → queue/Kafka → workers (thumbnails, virus scan, transcode) → results saved as new objects
```
Event-driven (063), async (058), idempotent workers (056/061).

---

## 10. Worked Example: Tweet with a Photo

```
1. Client asks API for an upload URL (auth + rate limit, key created, pre-signed PUT returned)
2. Client PUTs the photo directly to the bucket
3. Client posts the tweet with media_key
4. Tweet row stores media_key + metadata; TweetPosted flows via outbox/Kafka (066)
5. A worker generates thumbnails (additional key variants)
6. Timelines render images via CDN URLs built from the key
```

---

## 11. Sizing

```
Example: 100M tweets/day, 20% with a photo, 500 KB → 20×10^6 × 5×10^5 B = 10^13 B = 10 TB/day, ~3.65 PB/year.
Learner's: 50M uploads/day × 2 MB = 50×10^6 × 2×10^6 B = 10^14 B = 100 TB/day  (10^12 = 1 TB, so 10^14 = 100 TB; NOT 10 TB)
           × 365 ≈ 36.5 PB/year
Meaning: far beyond a database; object storage, with LIFECYCLE TIERING of old data to cheaper classes to control cost.
UNIT LADDER: KB 10^3, MB 10^6, GB 10^9, TB 10^12, PB 10^15.
```

---

## 12. Decision Box

```
Photos, videos, backups, large unstructured files   → object storage
Structured, queryable data                           → database; store only the object KEY
Database files / OS disk                             → block storage
Shared filesystem between servers                    → file storage
Client uploads                                        → pre-signed URL, direct to storage
Big file upload                                       → multipart
Serve media globally                                  → CDN in front
Rarely accessed data                                  → lifecycle to cheaper tiers
```
**Interview sentence:** "Media goes in object storage like S3; the DB holds only the object key and metadata. Clients upload directly with a short-lived pre-signed URL so my servers never carry the bytes, big files use multipart, and an upload event triggers async workers for thumbnails. Reads go through a CDN, and a lifecycle policy tiers old data to cheaper storage."

---

## 13. Common Mistakes

| Mistake | Correction |
|---|---|
| Images as BLOBs in the SQL DB | Bytes in object storage, key + metadata in the DB |
| Proxying uploads through API servers | Pre-signed URL, direct to storage |
| Treating "/" as real folders | Keys are flat strings |
| Expecting in-place edits | Objects are replaced whole; use versioning |
| Confusing durability with availability | Survives vs reachable right now |
| Huge file in one request | Multipart upload |
| Serving everything from the bucket | CDN + content-hashed keys |
| Everything on the hot tier forever | Lifecycle policies |
| Unit slips in sizing | Use the unit ladder; 10^14 B = 100 TB |

---

## 14. Real Interview Questions

1. "Where do you store images/videos, and why not the database?"
2. "How does upload work without proxying through your servers?"
3. "How do you upload a very large file reliably?"
4. "Durability vs availability? How does S3 get 11 nines?"
5. "How much storage per year, and how do you control cost?"

---

## 15. Revision Questions
See `Revision/Revision_096.md`.

## 16. Summary
- Files go in object storage (flat key → blob over HTTP); the DB keeps only the key and metadata.
- Pre-signed URLs let clients upload/download directly; the signature scopes key, operation and expiry; servers never carry bytes.
- Multipart upload gives parallelism and resumability for large files.
- Durability comes from redundancy across devices/AZs (replication or erasure coding); availability is separate.
- Put a CDN in front for serving; use lifecycle tiers to control cost; process uploads asynchronously via events.
