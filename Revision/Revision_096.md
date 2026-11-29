# Revision — Topic 096: Object / Blob Storage

**Format:** Active recall — answer before reading the answer.
**Completed:** 2026-11-29

---

## Q1. Why not store tweet photos in the SQL DB or on app-server disks? Where do they go, and what does the DB keep?

<details>
<summary>Answer</summary>

SQL: bloats the DB, slows backups, heavy replication overhead, wastes expensive DB I/O on dumb bytes. App-server disks: makes servers stateful (a request must reach the server holding the file), disks fill, replicating files wastes resources. Photos go in object storage; the DB keeps metadata and the object key (pointer).

</details>

---

## Q2. Walk through the pre-signed URL upload. What does it save, and why is it safe?

<details>
<summary>Answer</summary>

Client asks the API; API checks authn/authz and returns a short-lived signed URL for one key; client PUTs bytes directly to storage; storage emits an upload-complete event; the DB/processing updates. It saves bandwidth, CPU and connections because servers never carry the bytes. Safe because auth is checked first and the URL is cryptographically signed for one key, operation and expiry, with no credentials given to the client.

</details>

---

## Q3. A 2 GB upload over a flaky connection: what goes wrong, and how does multipart help?

<details>
<summary>Answer</summary>

A single request failing restarts from zero. Multipart splits the file into parts uploaded in parallel (faster), retries only failed parts (resumable), then "complete" assembles them.

</details>

---

## Q4. Durability vs availability? How is high durability achieved?

<details>
<summary>Answer</summary>

Durability: data survives (isn't lost). Availability: it can be read right now. Durability comes from storing each object redundantly across many devices and availability zones, via replication or erasure coding (fragments + parity, any enough rebuild the object).

</details>

---

## Q5. 50M uploads/day at 2 MB each: storage per day and per year? What does it mean?

<details>
<summary>Answer</summary>

50×10^6 × 2×10^6 B = 10^14 B = 100 TB/day (10^12 B = 1 TB); × 365 ≈ 36.5 PB/year. Far beyond a database: object storage, with lifecycle tiering to move old data to cheaper classes.

</details>

---

## Q6. Why content-hashed or versioned object keys with a CDN?

<details>
<summary>Answer</summary>

Objects are immutable under a given key, so the CDN can cache them for a very long time with no invalidation; a new version gets a new key.

</details>

---

## 30-Second Elevator Pitch

> Files go in object storage like S3: a flat key → blob store over HTTP, extremely durable (replication or erasure coding across devices and AZs) and cheap at scale. The database stores only the key and metadata. Clients upload directly with short-lived pre-signed URLs, scoped to one key and operation, so servers never carry bytes; big files use multipart upload for parallel, resumable transfer. Put a CDN in front for reads, use content-hashed keys, process uploads asynchronously via events, and tier old data with lifecycle policies.

---

## Weak Areas to Watch

- Unit ladder: KB 10^3, MB 10^6, GB 10^9, TB 10^12, PB 10^15 (fourth arithmetic slip; 10^14 B = 100 TB).
- Finish the "what does it mean" half: lifecycle tiering for old data.
- Pre-signed URL safety = auth check + signature scoped to key, operation and expiry.
