# Glossary

Every term introduced in a lesson. One-line definition + link to the source topic.
Kept in alphabetical order.

| Term | Definition | Topic |
|------|-----------|-------|
| Availability | The percentage of time a system is operational and accessible | [001](Topics/001_Introduction_To_System_Design.md) |
| Fault Tolerance | A system's ability to continue operating despite component failures | [001](Topics/001_Introduction_To_System_Design.md) |
| Functional Requirement (FR) | WHAT the system does — a feature or behavior | [001](Topics/001_Introduction_To_System_Design.md) |
| High-Level Design (HLD) | Bird's-eye architecture: components, connections, data flow | [001](Topics/001_Introduction_To_System_Design.md) |
| Horizontal Scaling | Adding more servers to handle increased load | [001](Topics/001_Introduction_To_System_Design.md) |
| Low-Level Design (LLD) | Code-level design: classes, patterns, interfaces | [001](Topics/001_Introduction_To_System_Design.md) |
| Non-Functional Requirement (NFR) | HOW WELL the system performs — quality constraints like latency, availability, scalability | [001](Topics/001_Introduction_To_System_Design.md) |
| Observability | The ability to understand system internals via Metrics, Logs, and Traces | [001](Topics/001_Introduction_To_System_Design.md) |
| Reliability | A system's ability to perform its function correctly and consistently | [001](Topics/001_Introduction_To_System_Design.md) |
| Scalability | A system's ability to handle growing load without degrading performance | [001](Topics/001_Introduction_To_System_Design.md) |
| Tradeoff | A design decision where gaining one benefit requires accepting a cost elsewhere | [001](Topics/001_Introduction_To_System_Design.md) |
| Vertical Scaling | Increasing the resources (CPU/RAM) of a single server | [001](Topics/001_Introduction_To_System_Design.md) |
| Back-of-the-Envelope Estimation | A rough order-of-magnitude calculation used to size a system before designing it | [003](Topics/003_Back_of_the_Envelope_Estimation.md) |
| Bandwidth | The volume of data transferred per second across a network; estimated as peak QPS × payload size | [003](Topics/003_Back_of_the_Envelope_Estimation.md) |
| DAU (Daily Active Users) | The number of unique users who interact with a system in a 24-hour period; the base unit for estimation | [003](Topics/003_Back_of_the_Envelope_Estimation.md) |
| Peak QPS | The highest requests-per-second a system must handle; typically 2–10× average QPS | [003](Topics/003_Back_of_the_Envelope_Estimation.md) |
| QPS (Queries Per Second) | The number of requests a system receives per second; the primary throughput metric | [003](Topics/003_Back_of_the_Envelope_Estimation.md) |
| Read:Write Ratio | The ratio of read operations to write operations; drives whether caching or write-scaling is the primary concern | [003](Topics/003_Back_of_the_Envelope_Estimation.md) |
| Replication Factor | The number of copies of each data item stored; multiplies raw storage requirements | [003](Topics/003_Back_of_the_Envelope_Estimation.md) |
| Error Budget | The allowable downtime/failure within an SLO period; once exhausted, all changes freeze | [004](Topics/004_Non_Functional_Requirements.md) |
| Fault Tolerance | A system's ability to continue operating correctly despite individual component failures | [004](Topics/004_Non_Functional_Requirements.md) |
| Graceful Degradation | Under partial failure, the system does less but doesn't crash — core path stays alive, non-critical features shed | [004](Topics/004_Non_Functional_Requirements.md) |
| Maintainability | A system's ability to be understood, changed, and operated by humans over time (operability + simplicity + evolvability) | [004](Topics/004_Non_Functional_Requirements.md) |
| p99 (99th Percentile) | The latency below which 99% of requests are served; the standard percentile for latency NFRs in interviews | [004](Topics/004_Non_Functional_Requirements.md) |
| SLA (Service Level Agreement) | A contractual commitment with external parties about availability/performance, with penalties for breach | [004](Topics/004_Non_Functional_Requirements.md) |
| SLI (Service Level Indicator) | The actual measured metric (e.g., request success rate, p99 latency) | [004](Topics/004_Non_Functional_Requirements.md) |
| SLO (Service Level Objective) | The internal target for an SLI (e.g., "99.9% of requests succeed") | [004](Topics/004_Non_Functional_Requirements.md) |
| Denormalization | Deliberately duplicating data (e.g., embedding related fields) to avoid expensive cross-shard joins | [005](Topics/005_How_to_Reason_About_Tradeoffs.md) |
| Leaderless Replication | A write model (used by Cassandra/DynamoDB) where any node can accept a write, avoiding a single-primary write bottleneck | [005](Topics/005_How_to_Reason_About_Tradeoffs.md) |
| Sharding | Splitting a dataset across multiple machines; the real cause of expensive joins (not raw data volume) | [005](Topics/005_How_to_Reason_About_Tradeoffs.md) |
| Write-Back Cache | A cache that acknowledges writes before flushing to the durable database; fast but risks data loss on crash | [005](Topics/005_How_to_Reason_About_Tradeoffs.md) |
| Write-Through Cache | A cache that writes to both cache and database synchronously; safe but doesn't reduce database write load | [005](Topics/005_How_to_Reason_About_Tradeoffs.md) |
| Client | Anything that initiates a request to consume a resource/service | [006](Topics/006_The_Client_Server_Model.md) |
| Server | Anything that provides a resource/service and listens for requests | [006](Topics/006_The_Client_Server_Model.md) |
| Peer-to-Peer (P2P) | An architecture where nodes communicate directly without a central server; no single bottleneck but harder to secure/coordinate | [006](Topics/006_The_Client_Server_Model.md) |
| IP Address | Identifies WHICH MACHINE on a network | [007](Topics/007_IP_Ports_Sockets.md) |
| Port | Identifies WHICH PROCESS/SERVICE on a machine; lets one IP run many services | [007](Topics/007_IP_Ports_Sockets.md) |
| Socket | An open network connection uniquely identified by the 5-tuple: source IP, source port, dest IP, dest port, protocol | [007](Topics/007_IP_Ports_Sockets.md) |
| Ephemeral Port | A temporary port automatically assigned by the OS to a client's outgoing connection | [007](Topics/007_IP_Ports_Sockets.md) |
| TCP (Transmission Control Protocol) | Connection-oriented transport protocol with guaranteed, ordered delivery via handshake, ACKs, and retransmission | [008](Topics/008_TCP_vs_UDP.md) |
| UDP (User Datagram Protocol) | Connectionless transport protocol with no delivery/ordering guarantees; faster, no handshake | [008](Topics/008_TCP_vs_UDP.md) |
| 3-Way Handshake | TCP's connection setup sequence (SYN, SYN-ACK, ACK) before any real data flows; costs one round trip | [008](Topics/008_TCP_vs_UDP.md) |
| QUIC | A UDP-based transport protocol (used in HTTP/3) that adds its own reliability layer, skipping TCP's handshake cost while keeping delivery guarantees | [008](Topics/008_TCP_vs_UDP.md) |
| DNS (Domain Name System) | Translates human-readable domain names into IP addresses via a hierarchical resolver chain | [009](Topics/009_DNS.md) |
| TTL (Time To Live) | How long a DNS resolver may cache a record before re-checking the authoritative source | [009](Topics/009_DNS.md) |
| A Record | A DNS record mapping a domain to an IPv4 address | [009](Topics/009_DNS.md) |
| CNAME Record | A DNS record mapping a domain to another domain name (an alias) | [009](Topics/009_DNS.md) |
| GeoDNS | DNS that returns different IPs for the same domain based on the requester's location — a simple form of geo-routing | [009](Topics/009_DNS.md) |
| Head-of-Line Blocking | When one blocked/lost item delays all items behind it in a queue; occurs at the application layer (HTTP/1.1's connection cap) and transport layer (HTTP/2 on TCP's shared ordering) | [010](Topics/010_HTTP_1_1_HTTP_2_HTTP_3.md) |
| Multiplexing | Sending multiple independent request/response streams over a single connection simultaneously, interleaved as frames | [010](Topics/010_HTTP_1_1_HTTP_2_HTTP_3.md) |
| HPACK | HTTP/2's header compression scheme; avoids resending full headers on every request over the same connection | [010](Topics/010_HTTP_1_1_HTTP_2_HTTP_3.md) |
| 0-RTT | A connection resumption mode (used by QUIC/HTTP/3) that sends encrypted data in the very first packet, skipping a full handshake round trip | [010](Topics/010_HTTP_1_1_HTTP_2_HTTP_3.md) |

| TLS (Transport Layer Security) | The cryptographic protocol that wraps HTTP to create HTTPS; provides encryption, integrity, and server authentication | [011](Topics/011_HTTPS_TLS.md) |
| Certificate Authority (CA) | A trusted third party (e.g., DigiCert, Let's Encrypt) that signs server certificates, enabling browsers to verify server identity | [011](Topics/011_HTTPS_TLS.md) |
| Asymmetric Encryption | Encryption using a public/private key pair; public key encrypts, only private key decrypts — used in TLS handshake to safely exchange a session key | [011](Topics/011_HTTPS_TLS.md) |
| Symmetric Encryption | Encryption using a single shared key; ~1000× faster than asymmetric — used for all data after TLS handshake completes | [011](Topics/011_HTTPS_TLS.md) |
| TLS Termination | The point where HTTPS is decrypted; at the load balancer (standard) or end-to-end (required for PCI-DSS/HIPAA) | [011](Topics/011_HTTPS_TLS.md) |
| mTLS (Mutual TLS) | A TLS mode where both client and server present certificates, providing mutual authentication — standard for service-to-service calls in microservices | [011](Topics/011_HTTPS_TLS.md) |
| PCI-DSS | Payment Card Industry Data Security Standard; mandates end-to-end encryption for card data in transit, including inside internal networks | [011](Topics/011_HTTPS_TLS.md) |

| REST (Representational State Transfer) | An API convention where URLs name resources (nouns) and HTTP methods convey actions; stateless by design | [012](Topics/012_REST_API_Design.md) |
| Idempotent | A property where calling an operation N times produces the same final state as calling it once — a state guarantee, not a response guarantee | [012](Topics/012_REST_API_Design.md) |
| Statelessness | The server holds no memory between requests; each request carries everything needed to process it, enabling any instance to serve any request | [012](Topics/012_REST_API_Design.md) |
| Cursor-Based Pagination | Pagination anchored to a fixed, unique, sortable ID rather than a row count; immune to duplicate/skipped results caused by concurrent inserts/deletes | [012](Topics/012_REST_API_Design.md) |
| Offset-Based Pagination | Pagination anchored to a row count ("skip N, take M"); breaks under concurrent writes on live feeds | [012](Topics/012_REST_API_Design.md) |

| RPC (Remote Procedure Call) | A model where a network call is treated as calling a function on a remote machine, rather than acting on a resource (REST's model) | [013](Topics/013_RPC_gRPC.md) |
| gRPC | Google's RPC framework; combines HTTP/2 transport with Protocol Buffers for fast, strictly-typed service-to-service calls | [013](Topics/013_RPC_gRPC.md) |
| Protocol Buffers (protobuf) | A compact binary serialization format defined by a schema (`.proto` file); contracts are enforced at compile time, unlike JSON | [013](Topics/013_RPC_gRPC.md) |
| grpc-web | A proxy layer that translates between browser-compatible requests and native gRPC, needed because browsers can't control HTTP/2 trailers directly | [013](Topics/013_RPC_gRPC.md) |

| GraphQL | A query language for APIs where the client specifies exact fields/nesting in one request to a single endpoint, fixing REST's over-/under-fetching | [014](Topics/014_GraphQL.md) |
| Over-fetching | A REST response containing more fields than the client needs, wasting bandwidth | [014](Topics/014_GraphQL.md) |
| Under-fetching | Needing multiple sequential REST round trips to assemble related/nested data | [014](Topics/014_GraphQL.md) |
| Resolver | A function behind a GraphQL schema field that knows how to fetch that specific piece of data | [014](Topics/014_GraphQL.md) |
| DataLoader (Batching) | A pattern that queues individual per-item data requests within a request tick and combines them into one bulk query, fixing GraphQL's server-side N+1 problem | [014](Topics/014_GraphQL.md) |
| Short Polling | Client repeatedly requests data on a fixed timer; simple but wastes requests and bounds latency to the poll interval | [015](Topics/015_WebSockets_SSE_Polling_Long_Polling.md) |
| Long Polling | Server holds a request open until data is available or a timeout hits, then the client immediately re-requests | [015](Topics/015_WebSockets_SSE_Polling_Long_Polling.md) |
| SSE (Server-Sent Events) | A one-directional (server→client), persistent HTTP-based connection for continuous server push, with built-in auto-reconnect | [015](Topics/015_WebSockets_SSE_Polling_Long_Polling.md) |
| WebSocket | A protocol that upgrades an HTTP connection (via 101 Switching Protocols) into a persistent, full-duplex, bidirectional connection | [015](Topics/015_WebSockets_SSE_Polling_Long_Polling.md) |
| 101 Switching Protocols | The HTTP status code confirming a connection has upgraded from HTTP to WebSocket | [015](Topics/015_WebSockets_SSE_Polling_Long_Polling.md) |
| Forward Proxy | Sits in front of the client, making requests on its behalf; hides the client's identity from the server | [016](Topics/016_Forward_Proxy_Reverse_Proxy_API_Gateway.md) |
| Reverse Proxy | Sits in front of one or more servers; hides the server's identity/topology from the client | [016](Topics/016_Forward_Proxy_Reverse_Proxy_API_Gateway.md) |
| API Gateway | A reverse proxy specialized for microservices APIs, adding centralized auth, rate limiting, routing, and transformation | [016](Topics/016_Forward_Proxy_Reverse_Proxy_API_Gateway.md) |

| Load Balancer | A specialized reverse proxy that distributes traffic across a pool of backend servers for scaling and redundancy | [017](Topics/017_Load_Balancers.md) |
| L4 Load Balancing | Routing based on IP + port only (transport layer); fast, protocol-agnostic, no content awareness | [017](Topics/017_Load_Balancers.md) |
| L7 Load Balancing | Routing based on HTTP content (path/headers/cookies); enables TLS termination, more processing overhead | [017](Topics/017_Load_Balancers.md) |
| Sticky Sessions (Session Affinity) | Routing the same client to the same backend server, usually because that server holds session state in memory | [017](Topics/017_Load_Balancers.md) |
| Active Health Check | The load balancer proactively pings a health endpoint to detect dead backends | [017](Topics/017_Load_Balancers.md) |
| Passive Health Check | The load balancer infers backend health by observing real traffic outcomes (errors/timeouts), catching failures active pings miss | [017](Topics/017_Load_Balancers.md) |
| CDN (Content Delivery Network) | A geographically distributed network of edge servers (reverse proxies) that cache content close to users to reduce latency | [018](Topics/018_CDN.md) |
| Edge Server | A CDN node physically close to end users; architecturally a reverse proxy in front of the origin | [018](Topics/018_CDN.md) |
| Pull CDN | A CDN model where edge servers fetch and cache content from origin on first request (cache miss), then serve subsequent requests from cache | [018](Topics/018_CDN.md) |
| Push CDN | A CDN model where the origin proactively uploads content to all edge servers ahead of time, guaranteeing zero cold-cache misses | [018](Topics/018_CDN.md) |
| Cache Invalidation (CDN) | Removing stale cached content via TTL expiry or an explicit purge API call, mirroring DNS TTL tradeoffs | [018](Topics/018_CDN.md) |
| Accept-Encoding | An HTTP request header where the client advertises which compression formats it supports | [019](Topics/019_Content_Compression_and_Encoding.md) |
| Content-Encoding | An HTTP response header indicating which compression format the server actually used | [019](Topics/019_Content_Compression_and_Encoding.md) |
| Lossy Compression | Compression that permanently discards some data to achieve smaller size (e.g., JPEG) — acceptable when the loss is imperceptible | [019](Topics/019_Content_Compression_and_Encoding.md) |
| Lossless Compression | Compression that preserves all original data exactly (e.g., PNG) — required when every detail matters | [019](Topics/019_Content_Compression_and_Encoding.md) |
| Codec | An algorithm for encoding/decoding video (or audio); newer codecs trade better compression for higher encode/decode compute cost | [019](Topics/019_Content_Compression_and_Encoding.md) |

| Page | The fixed-size unit of disk I/O (e.g., 4KB/8KB/16KB); even a tiny query reads/writes a full page | [020](Topics/020_Storage_Engine_Fundamentals.md) |
| Buffer Pool | A DB's in-memory cache of recently-used pages, serving reads and holding dirty writes before they're flushed to disk | [020](Topics/020_Storage_Engine_Fundamentals.md) |
| WAL (Write-Ahead Log) | An append-only log that records changes before they're applied to data pages, giving durability via fast sequential writes | [020](Topics/020_Storage_Engine_Fundamentals.md) |
| Checkpointing | Periodically flushing dirty pages to disk, bounding how much WAL history must be replayed on crash recovery | [020](Topics/020_Storage_Engine_Fundamentals.md) |
| Primary Key | A column (or set of columns) that uniquely identifies a row within its own table | [021](Topics/021_Relational_Databases_and_SQL.md) |
| Foreign Key | A column referencing a primary key in another table, forming a relationship between the two | [021](Topics/021_Relational_Databases_and_SQL.md) |
| Normalization | Structuring a schema so each fact is stored exactly once, eliminating update anomalies from duplicated data | [021](Topics/021_Relational_Databases_and_SQL.md) |
| 1NF (First Normal Form) | Requires every column to hold a single, atomic value — no repeating groups/lists in one field | [021](Topics/021_Relational_Databases_and_SQL.md) |
| 2NF (Second Normal Form) | Requires every non-key column to depend on the WHOLE composite primary key, not just part of it | [021](Topics/021_Relational_Databases_and_SQL.md) |
| 3NF (Third Normal Form) | Requires no non-key column to depend on another non-key column (no transitive dependency) | [021](Topics/021_Relational_Databases_and_SQL.md) |
| Query Planner | The database component that decides how to actually execute a declarative SQL query (index choice, join order, etc.) | [021](Topics/021_Relational_Databases_and_SQL.md) |
| Index | A separate, sorted data structure mapping column values to row locations, enabling O(log n) lookups instead of O(n) full table scans | [022](Topics/022_Indexing_Deep_Dive.md) |
| B-Tree | A sorted, balanced tree structure supporting both exact-match and range queries; the default index structure in relational databases | [022](Topics/022_Indexing_Deep_Dive.md) |
| Clustered Index | An index where the table's actual row data is physically stored in index order; only one per table; a lookup costs a single hop | [022](Topics/022_Indexing_Deep_Dive.md) |
| Secondary (Non-Clustered) Index | A separate structure pointing to a row's location elsewhere; many per table; a lookup costs two hops (the "bookmark lookup") | [022](Topics/022_Indexing_Deep_Dive.md) |
| Bookmark Lookup | The extra hop a secondary-index query pays to fetch the actual row after finding its location in the index | [022](Topics/022_Indexing_Deep_Dive.md) |
| Leftmost-Prefix Rule | A composite index on (A, B) only helps queries filtering on a prefix of its columns in order (A, or A+B) — not B alone | [022](Topics/022_Indexing_Deep_Dive.md) |
| Covering Index | An index containing every column a query needs, allowing an index-only scan that skips the bookmark lookup entirely | [022](Topics/022_Indexing_Deep_Dive.md) |
| Cardinality | The number of distinct values in a column; high-cardinality columns (email, user_id) benefit from indexing far more than low-cardinality ones (booleans) | [022](Topics/022_Indexing_Deep_Dive.md) |
| LSM-Tree (Log-Structured Merge-Tree) | A write-optimized storage structure that converts all writes to sequential appends via a memtable and immutable SSTables, trading read simplicity for write throughput | [023](Topics/023_B_Trees_vs_LSM_Trees.md) |
| Memtable | An in-memory sorted buffer that holds recent writes before they're flushed to disk as an SSTable | [023](Topics/023_B_Trees_vs_LSM_Trees.md) |
| SSTable (Sorted String Table) | An immutable, sorted file on disk produced by flushing a memtable; binary search works within it, but a read may need to check several | [023](Topics/023_B_Trees_vs_LSM_Trees.md) |
| Compaction | The background process that merges multiple SSTables into fewer, larger ones, removing stale/duplicate/deleted entries and bounding read-side cost | [023](Topics/023_B_Trees_vs_LSM_Trees.md) |
| ACID | Atomicity, Consistency, Isolation, Durability — the four guarantees a database transaction provides against partial-failure bugs | [024](Topics/024_Transactions_and_ACID.md) |
| Atomicity | A transaction either fully completes or fully rolls back — no partial state is ever visible | [024](Topics/024_Transactions_and_ACID.md) |
| Consistency (ACID) | A transaction moves the database from one valid state to another, respecting all schema constraints — NOT the same concept as CAP's Consistency | [024](Topics/024_Transactions_and_ACID.md) |
| Isolation | Concurrent transactions behave as if each were the only one running; exact rules covered in Topic 025 | [024](Topics/024_Transactions_and_ACID.md) |
| Durability | Once a transaction commits, its changes survive a crash — implemented via the WAL fsync-before-acknowledge mechanism (Topic 020) | [024](Topics/024_Transactions_and_ACID.md) |

| Dirty Read | Reading data another transaction wrote but hasn't committed yet; if it rolls back, you acted on data that never existed | [025](Topics/025_Isolation_Levels_and_Anomalies.md) |
| Non-Repeatable Read | Re-reading the same row within a transaction and getting a different value because another transaction committed a change in between | [025](Topics/025_Isolation_Levels_and_Anomalies.md) |
| Phantom Read | Re-running the same query and getting a different SET of matching rows because another transaction inserted/deleted qualifying rows in between | [025](Topics/025_Isolation_Levels_and_Anomalies.md) |
| Lost Update | Two transactions read the same value before either commits, both write based on that stale read, and one update silently overwrites the other | [025](Topics/025_Isolation_Levels_and_Anomalies.md) |
| Read Committed | Isolation level preventing dirty reads only; Postgres's default | [025](Topics/025_Isolation_Levels_and_Anomalies.md) |
| Repeatable Read | Isolation level preventing dirty reads + non-repeatable reads via a consistent snapshot; MySQL/InnoDB's default | [025](Topics/025_Isolation_Levels_and_Anomalies.md) |
| Serializable | The strictest isolation level; transactions behave as if run one after another sequentially, preventing all anomalies at the highest performance cost | [025](Topics/025_Isolation_Levels_and_Anomalies.md) |

| Shared Lock (S-lock) | A read lock compatible with other shared locks — multiple transactions can hold it on the same row simultaneously | [026](Topics/026_Concurrency_Control_Locks_2PL_Deadlocks.md) |
| Exclusive Lock (X-lock) | A write lock incompatible with any other lock (shared or exclusive) on the same row | [026](Topics/026_Concurrency_Control_Locks_2PL_Deadlocks.md) |
| Two-Phase Locking (2PL) | A protocol with a growing phase (acquire-only) followed by a shrinking phase (release-only), guaranteeing serializability | [026](Topics/026_Concurrency_Control_Locks_2PL_Deadlocks.md) |
| Strict 2PL | 2PL variant holding all exclusive locks until commit/abort, preventing cascading rollback | [026](Topics/026_Concurrency_Control_Locks_2PL_Deadlocks.md) |
| Cascading Rollback | A chain reaction where rolling back one transaction forces every transaction that read its uncommitted data to also roll back | [026](Topics/026_Concurrency_Control_Locks_2PL_Deadlocks.md) |
| Deadlock | Two or more transactions each hold a lock the other needs, so neither can proceed | [026](Topics/026_Concurrency_Control_Locks_2PL_Deadlocks.md) |
| Wait-For Graph | A graph of which transaction is waiting on which; a cycle indicates a deadlock | [026](Topics/026_Concurrency_Control_Locks_2PL_Deadlocks.md) |
| Deadlock Prevention (Lock Ordering) | Requiring all transactions to acquire locks in a fixed global order, making deadlocks structurally impossible | [026](Topics/026_Concurrency_Control_Locks_2PL_Deadlocks.md) |

| MVCC (Multi-Version Concurrency Control) | Keeping multiple versions of each row so readers and writers act on different versions and never block each other | [027](Topics/027_MVCC.md) |
| Snapshot | A record of which transactions had already committed at a given moment, used to decide which row versions a transaction can see | [027](Topics/027_MVCC.md) |
| xmin / xmax | Hidden row metadata: the transaction that created a row version (xmin) and the one that superseded it (xmax) | [027](Topics/027_MVCC.md) |
| EvalPlanQual | Postgres's Read Committed mechanism that re-applies an UPDATE's WHERE clause against a newly-committed row version instead of erroring | [027](Topics/027_MVCC.md) |
| VACUUM | Postgres's background process that reclaims old row versions no longer visible to any active transaction | [027](Topics/027_MVCC.md) |
| Table Bloat | Storage buildup from old row versions accumulating faster than VACUUM can reclaim them | [027](Topics/027_MVCC.md) |

| Key-Value Store | The simplest NoSQL model — get/put by key only, no query language; extremely fast (Redis, DynamoDB KV mode) | [028](Topics/028_NoSQL_Overview.md) |
| Document Store | Stores semi-structured, JSON-like documents with a flexible per-document schema (MongoDB, Couchbase) | [028](Topics/028_NoSQL_Overview.md) |
| Wide-Column / Column-Family Store | Rows can have different columns; optimized for massive write throughput with a known access pattern (Cassandra, HBase, Bigtable) | [028](Topics/028_NoSQL_Overview.md) |
| Graph Database | Stores nodes + edges, optimized for traversing relationships (Neo4j) | [028](Topics/028_NoSQL_Overview.md) |
| Schema-on-Write | Structure is enforced at the moment data is written (relational default) | [028](Topics/028_NoSQL_Overview.md) |
| Schema-on-Read | No enforced structure at write time — structure is interpreted by the application when reading; records in the same collection can differ | [028](Topics/028_NoSQL_Overview.md) |

| Partition Key | The field determining which node(s)/replica set physically hold a Wide-Column row's data | [029](Topics/029_Wide_Column_Stores.md) |
| Clustering Key (Sort Key) | The field determining the order of rows within a partition | [029](Topics/029_Wide_Column_Stores.md) |
| Tunable Consistency | Choosing per-query how many replicas must acknowledge a read/write (ONE/QUORUM/ALL in Cassandra) | [029](Topics/029_Wide_Column_Stores.md) |
| Query-Driven Data Modeling | Designing one denormalized table per access pattern instead of normalizing and relying on joins | [029](Topics/029_Wide_Column_Stores.md) |
| Hot Partition | A partition receiving disproportionate traffic due to a low-cardinality or skewed partition key, overwhelming its replica set | [029](Topics/029_Wide_Column_Stores.md) |

| BSON | Binary JSON — MongoDB's on-disk document format | [030](Topics/030_Document_Stores.md) |
| Embedding | Storing related child data directly inside the parent document — best for bounded, always-read-together data | [030](Topics/030_Document_Stores.md) |
| Referencing | Storing related data in a separate document, linked by ID — best for large/unbounded/independently-queried data | [030](Topics/030_Document_Stores.md) |
| Replica Set (MongoDB) | A leader-follower group (one primary, several secondaries) — NOT leaderless, unlike Cassandra | [030](Topics/030_Document_Stores.md) |
| Shard Key (MongoDB) | The field determining which shard holds a document; conceptually equivalent to a Wide-Column partition key | [030](Topics/030_Document_Stores.md) |

| Polyglot Persistence | Using multiple databases in one system, each solving a different sub-problem, instead of one database for everything | [031](Topics/031_Choosing_a_Database.md) |

| Cache | A smaller, faster storage layer in front of a slower source of truth, holding hot data for quick reads | [032](Topics/032_Caching_Fundamentals.md) |
| Cache Hit / Miss | Hit: data found in cache (fast path). Miss: data not found (must query the slower source, then usually populate the cache) | [032](Topics/032_Caching_Fundamentals.md) |
| Hit Ratio | hits / (hits + misses); the primary measure of how much read load a cache is absorbing | [032](Topics/032_Caching_Fundamentals.md) |
| Cache Stampede | Many concurrent requests miss simultaneously when a hot key expires, all hammering the DB at once | [032](Topics/032_Caching_Fundamentals.md) |
| Read-Your-Own-Write | A consistency requirement where a user must immediately see the effect of their own write — a bad caching candidate signal | [032](Topics/032_Caching_Fundamentals.md) |
| Locality of Reference | Temporal (recently-accessed data gets re-accessed soon) + spatial (nearby data gets accessed together) — the mechanism behind the 80/20 rule that makes caching work | [032](Topics/032_Caching_Fundamentals.md) |
| Cache-Aside | App-managed pattern: miss reads DB and populates cache; write goes to DB and deletes (invalidates) the cache entry | [033](Topics/033_Caching_Patterns.md) |
| Write-Through | Writes go to cache and DB synchronously, acknowledged only after both succeed — always fresh, costs double write latency | [033](Topics/033_Caching_Patterns.md) |
| Write-Behind (Write-Back) | Writes go to cache only, acknowledged immediately, DB updated asynchronously/batched later — fastest writes, but unflushed writes are lost on a cache crash | [033](Topics/033_Caching_Patterns.md) |
| LRU (Least Recently Used) | Eviction policy that removes the item untouched for the longest time; O(1) via hashmap + doubly-linked list | [034](Topics/034_Eviction_Policies.md) |
| LFU (Least Frequently Used) | Eviction policy that removes the item with the lowest access count; vulnerable to stale-popularity blind spots | [034](Topics/034_Eviction_Policies.md) |
| FIFO (First In, First Out) | Eviction policy that removes the oldest-inserted item regardless of access pattern | [034](Topics/034_Eviction_Policies.md) |
| Sliding TTL | A TTL variant that refreshes/extends on every access, unlike the standard fixed-clock-from-insertion default | [034](Topics/034_Eviction_Policies.md) |
| Cache Penetration | Repeated queries for a key that exists in neither cache nor DB — never has anything to cache, every request pays the full DB round-trip | [035](Topics/035_Cache_Problems.md) |
| Cache Breakdown | Alternate name for cache stampede — one very hot key expiring under concurrent load | [035](Topics/035_Cache_Problems.md) |
| Cache Avalanche | Many keys expiring simultaneously, or the entire cache cluster going down — either way, a large fraction of traffic suddenly bypasses the cache at once | [035](Topics/035_Cache_Problems.md) |
| Bloom Filter | A probabilistic structure with a one-sided error (false positives possible, never false negatives) — used to gate obviously-nonexistent keys before they reach the DB | [035](Topics/035_Cache_Problems.md) |
| Logical (Soft) Expiration | Serving a stale cached value immediately while refreshing it in the background, instead of blocking requests on a synchronous regeneration | [035](Topics/035_Cache_Problems.md) |
| Sorted Set (ZSET) | Redis data structure: members ranked by a score, O(log n) insert/range/rank — leaderboards, rate limiters, anything ordered by a numeric value | [036](Topics/036_Distributed_Caching_Redis_Memcached.md) |
| RDB (Redis) | Periodic point-in-time snapshot of the dataset to disk — fast restart, loses writes since the last snapshot | [036](Topics/036_Distributed_Caching_Redis_Memcached.md) |
| AOF (Append-Only File) | Redis persistence mode logging every write command as it happens — durable, slower restart (log replay) | [036](Topics/036_Distributed_Caching_Redis_Memcached.md) |
| Redis Cluster / Hash Slots | Redis's sharding scheme: 16,384 fixed hash slots (CRC16(key) % 16384), each owned by one shard (primary + replicas) | [036](Topics/036_Distributed_Caching_Redis_Memcached.md) |
| Hash Tags (Redis) | `{key}` syntax forcing related keys onto the same cluster slot, required for multi-key atomicity under Redis Cluster | [036](Topics/036_Distributed_Caching_Redis_Memcached.md) |
| Delayed Double-Delete | Deleting a cache key again a short delay after the first delete, to catch a straggling read that repopulated it with stale data in the interim | [037](Topics/037_Cache_Consistency_Invalidation.md) |
| Versioned / CAS Write (Cache) | Only overwriting a cached value if the incoming write's version/timestamp is newer than what's already cached — the most robust fix to the write-vs-reader invalidation race | [037](Topics/037_Cache_Consistency_Invalidation.md) |
| Write-Around | Writing directly to the DB without touching the cache at all, letting the next read repopulate it via the normal cache-aside miss path | [037](Topics/037_Cache_Consistency_Invalidation.md) |
| Invalidation Broadcast | Publishing an "invalidate key X" event (pub/sub, CDN purge API) so every independent cache layer/node evicts the key, since a single delete only clears one cache copy | [037](Topics/037_Cache_Consistency_Invalidation.md) |
| Encapsulation | Hiding a class's state and enforcing invariants through controlled methods — "who can touch my data" | [L001](LLD/L001_OOP_Fundamentals.md) |
| Abstraction | Exposing what an object does while hiding how it does it — "what do you need to know to use me" | [L001](LLD/L001_OOP_Fundamentals.md) |
| Inheritance | A subclass acquiring a parent class's fields/methods, modeling an is-a relationship; often overused where composition (has-a) fits better | [L001](LLD/L001_OOP_Fundamentals.md) |
| Polymorphism | The same interface producing different behavior depending on runtime type (overriding) or argument types (overloading) | [L001](LLD/L001_OOP_Fundamentals.md) |
| SOLID | Five class-design principles (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion) that keep a design flexible as requirements change | [L002](LLD/L002_SOLID_Principles.md) |
| Single Responsibility Principle | A class should have exactly one reason to change | [L002](LLD/L002_SOLID_Principles.md) |
| Open/Closed Principle | A class should be open for extension but closed for modification — achieved via polymorphism | [L002](LLD/L002_SOLID_Principles.md) |
| Liskov Substitution Principle | A subclass must be usable anywhere its parent is expected without breaking behavior — the formal test for whether an inheritance choice is sound | [L002](LLD/L002_SOLID_Principles.md) |
| Interface Segregation Principle | Prefer several small, focused interfaces over one large interface that forces unused methods on implementers | [L002](LLD/L002_SOLID_Principles.md) |
| Dependency Inversion Principle | High-level modules should depend on abstractions, not concrete implementations; Dependency Injection (L014) is the technique that implements this | [L002](LLD/L002_SOLID_Principles.md) |
| Vertical Scaling (scale up) | Adding more CPU/RAM/disk to one machine — simple, no cross-node consistency issue, but hits a hard ceiling and is a single point of failure | [038](Topics/038_Vertical_vs_Horizontal_Scaling.md) |
| Horizontal Scaling (scale out) | Adding more machines and spreading load across them — near-unlimited ceiling and redundancy, but introduces network calls, partial failure, and consistency between nodes | [038](Topics/038_Vertical_vs_Horizontal_Scaling.md) |
| Leader-Follower Replication | One node (leader) accepts all writes and propagates to followers, which serve reads and can be promoted on leader failure — the default replication topology for relational DBs | [039](Topics/039_Replication.md) |
| Multi-Leader Replication | More than one node accepts writes, each propagating to the others — used across regions for low-latency local writes, at the cost of resolving write conflicts | [039](Topics/039_Replication.md) |
| Synchronous / Asynchronous Replication | Sync: leader waits for follower ack before acking the client (no data loss, added latency). Async: leader acks immediately (fast, but an acknowledged write is lost if the leader dies before replicating it) | [039](Topics/039_Replication.md) |
| Semi-Synchronous Replication | Leader waits for confirmation from at least one follower, then replicates to the rest asynchronously — bounds data loss while keeping latency to one round-trip | [039](Topics/039_Replication.md) |
| Replication Lag | The variable delay between a write landing on the leader and becoming visible on a follower — never fixed, changes with load/network/transaction size | [040](Topics/040_Replication_Lag_Read_Your_Writes.md) |
| Read-Your-Writes (RYW) Consistency | Guarantee that a user always sees their own writes immediately, even if reads generally go to a lagging replica | [040](Topics/040_Replication_Lag_Read_Your_Writes.md) |
| Monotonic Reads | Guarantee that once a user has seen a value, they never see an older value later — prevents data appearing to "go backwards" across differently-lagged replicas | [040](Topics/040_Replication_Lag_Read_Your_Writes.md) |
| Consistent Prefix Reads | Guarantee that causally-ordered writes are seen by readers in that same order, relevant across shards/multi-leader setups | [040](Topics/040_Replication_Lag_Read_Your_Writes.md) |
| Cosmetic vs Correctness Staleness | A stale read merely displayed (self-resolving, harmless) vs a stale read acted upon with a consequence that outlives the lag (duplicate charge, oversold item, message delivered to a blocker) | [040](Topics/040_Replication_Lag_Read_Your_Writes.md) |
| Partitioning / Sharding | Splitting a dataset itself across multiple machines so each holds/writes only a fraction — solves storage-capacity and write-throughput limits that replication alone cannot | [041](Topics/041_Partitioning_and_Sharding.md) |
| Range-Based Partitioning | Splitting data by ranges of the partition key; efficient range queries but risks hot-spotting on skewed ranges (e.g., timestamp) | [041](Topics/041_Partitioning_and_Sharding.md) |
| Hash-Based Partitioning | `shard = hash(key) % N`; even distribution, but sacrifices cheap range queries and makes naive rebalancing disruptive | [041](Topics/041_Partitioning_and_Sharding.md) |
| Directory-Based Partitioning | A lookup service maps key → shard explicitly; flexible rebalancing, but the lookup service itself becomes a new critical dependency | [041](Topics/041_Partitioning_and_Sharding.md) |
| Data-Structure Server | What Redis actually is — typed values (String/Hash/List/Set/ZSET/Stream/Bitmap/HLL/Geo) with atomic server-side operations, not a plain get/put cache | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| `maxmemory-policy` | Redis's eviction setting. **Default `noeviction` rejects writes with an error when full**; `allkeys-lru` is the usual pure-cache choice; `volatile-*` variants evict only keys that have a TTL | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Lazy vs Active Expiry | Redis removes expired keys both on access (lazy) and via a background job sampling random TTL'd keys (active) — so an expired key can still occupy memory until sampled | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| `UNLINK` vs `DEL` | `DEL` frees a collection synchronously (O(n), blocks the single command thread); `UNLINK` frees it in a background thread — the safe choice for big keys | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Hot Key | A single key taking disproportionate traffic. Sharding cannot fix it (one key = one slot = one shard = one thread) — fixes are an in-process L1 cache, key splitting, read replicas, or the CDN | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Big Key | A single very large collection whose O(n) access or deletion blocks every client on the instance and skews memory across shards | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Redis Sentinel | A quorum of monitor processes that detects a dead Redis primary, promotes a replica, and tells clients — **HA without sharding**; an alternative to Cluster, never layered with it | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| `WAIT` (Redis) | Command asking for N replica acknowledgements before returning; reduces the window for losing an acknowledged write on failover but does **not** make Redis a CP system | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| `min-replicas-to-write` | Redis setting making the primary refuse writes unless N replicas are within M seconds of lag — bounds data loss by trading availability for safety | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| `appendfsync` | The AOF durability dial: `always` (safest/slowest) · `everysec` (default, lose ≤ ~1 s) · `no` (OS flushes) | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| `MULTI` / `EXEC` | Redis's transaction: the queued batch executes with no interleaving, but there is **no rollback** on runtime errors and no read-then-branch inside it | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| `WATCH` (Redis) | Optimistic concurrency control / compare-and-swap: `EXEC` returns nil if the watched key changed, and the **caller** must implement the retry loop | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Lua Script (`EVAL`) | Server-side script executing atomically — the practical way to do read-branch-write in Redis, which `MULTI/EXEC` cannot express. Must be short and (in Cluster) same-slot | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Pipelining | Batching many Redis commands into one network round trip for throughput. Provides **no** atomicity or isolation — it is not a transaction | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| `SET NX PX` | The one primitive behind three patterns: distributed lock, idempotency key, and cache-stampede mutex — atomic set-if-absent with an expiry | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Redlock | Antirez's multi-primary Redis locking algorithm (acquire on a majority of N independent instances). Contested by Kleppmann for relying on timing assumptions and lacking fencing tokens | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Fencing Token | A monotonically increasing number issued with a lock; the protected resource rejects lower tokens, so a stale lock holder cannot corrupt state — the real fix for correctness locks | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Efficiency Lock vs Correctness Lock | Efficiency: double execution is merely wasteful (a Redis lock suffices). Correctness: two holders corrupt data (needs fencing tokens, etcd/ZooKeeper, or idempotency) | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Redis Streams | Append-only in-memory log with consumer groups, `XACK`, a pending-entries list and `XCLAIM` redelivery — a queue with acknowledgement, bounded by RAM ("Kafka-lite") | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Redis Pub/Sub | Fire-and-forget, at-most-once fan-out with no persistence, no ack and no replay — an offline subscriber loses the message permanently | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| HyperLogLog | Probabilistic cardinality sketch: ≤ 12 KB per key at 0.81% standard error, counting up to 2^64 distinct items — unique-visitor counts without storing the members | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Fail Open vs Fail Closed | The decision every Redis-dependent component needs when Redis is unreachable: allow traffic through (rate limiter, cache) or reject it (billing quota, fraud gate) | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Valkey | BSD-licensed, Linux-Foundation-governed fork of Redis created in March 2024 after the SSPL relicense; API-compatible drop-in, increasingly the managed-cloud default | [R01](Topics/R01_Redis_Consolidated_Module.md) |
| Consistent Hashing | Places both keys and nodes on a hash ring; a key belongs to the first node clockwise from its position — adding/removing a node only moves ~1/N of keys instead of nearly all of them | [042](Topics/042_Consistent_Hashing.md) |
| Virtual Nodes | Placing each physical node at many independently-hashed, effectively random points on a consistent-hashing ring so load balances via the law of large numbers, rather than one point per node (which is uneven) | [042](Topics/042_Consistent_Hashing.md) |
| Shard Key | The field(s) fed into a partitioning strategy to decide which shard a record lives on; choosing it well (cardinality, distribution, query alignment) is independent of the hashing mechanics used | [043](Topics/043_Choosing_a_Shard_Key.md) |
| Rebalancing / Resharding | The operational mechanics of actually moving data between nodes once ownership changes (e.g., from consistent hashing) — copy, catch-up, atomic cutover, cleanup | [044](Topics/044_Rebalancing_and_Resharding.md) |
| Snowflake ID | A 64-bit decentralized ID: [41-bit timestamp][10-bit machine ID][12-bit sequence] — timestamp-first layout gives global (not just per-machine) time-sortability with no per-ID coordination | [098](Topics/098_Unique_ID_Generation.md) |
| ULID | A 128-bit UUID-compatible, timestamp-first sortable ID (48-bit timestamp + 80-bit randomness) needing zero coordination of any kind, unlike Snowflake's one-time worker-ID assignment | [098](Topics/098_Unique_ID_Generation.md) |
| UUID (v4) | A 128-bit ID with 122 bits of true randomness; collision probability is negligible (birthday-paradox math over 2^122) but the ID is neither sortable nor compact | [098](Topics/098_Unique_ID_Generation.md) |
| Range/Block ID Allocation | A central service hands out entire ID ranges (not single IDs) to each machine, reducing coordination frequency by orders of magnitude while keeping strict global ordering | [098](Topics/098_Unique_ID_Generation.md) |
| Fixed Window Counter | Rate-limiting algorithm that counts requests per fixed time window; simple, but allows ~2x the limit through in a burst straddling the window boundary | [071](Topics/071_Rate_Limiting_and_Throttling.md) |
| Sliding Window Log | Rate-limiting algorithm that logs every request's timestamp in the trailing window; perfectly accurate, but memory-expensive at scale | [071](Topics/071_Rate_Limiting_and_Throttling.md) |
| Sliding Window Counter | Rate-limiting algorithm that weights the previous window's count by its overlap with the current sliding window; good accuracy, low memory — the common practical choice | [071](Topics/071_Rate_Limiting_and_Throttling.md) |
| Token Bucket | Rate-limiting algorithm: a bucket refills tokens at a fixed rate; each request spends one — allows bursts up to bucket capacity while enforcing a steady-state average rate | [071](Topics/071_Rate_Limiting_and_Throttling.md) |
| Leaky Bucket | Rate-limiting algorithm: requests queue and are processed at a fixed constant rate; smooths all traffic to that rate, allowing no bursts through | [071](Topics/071_Rate_Limiting_and_Throttling.md) |

| Local Token Leasing | Each gateway takes a block of tokens from Redis for a hot key and spends them locally, cutting Redis calls ~100x at the cost of slightly looser enforcement | [CS003](CaseStudies/CS003_Rate_Limiter.md) |
| Blocked-Until Cache | A gateway-local record that a client is blocked until time T, so repeat requests from an abusive client are rejected without touching Redis | [CS003](CaseStudies/CS003_Rate_Limiter.md) |

| Asynchronous Processing | Handing work off and responding immediately (often 202 Accepted) so a worker finishes it later, instead of making the caller wait | [058](Topics/058_Why_Asynchronous_Processing.md) |
| Load Leveling | Using a queue to absorb a burst of work so it is processed at the workers' steady pace | [058](Topics/058_Why_Asynchronous_Processing.md) |
| Consumer Lag / Backlog | Work waiting in a queue because producers outpace consumers; delay is roughly backlog divided by processing rate | [058](Topics/058_Why_Asynchronous_Processing.md) |

| Idempotent Operation | An operation whose N-fold execution leaves the same final state as one execution (state, not the response body); GET/PUT/DELETE are, POST is not | [056](Topics/056_Idempotency_and_Exactly_Once_Semantics.md) |
| Idempotency Key | A unique key generated once per client intent and reused on every retry, letting the server claim it atomically, do the work once, and return the stored result on duplicates | [056](Topics/056_Idempotency_and_Exactly_Once_Semantics.md) |
| At-Most-Once / At-Least-Once / Exactly-Once | Delivery outcomes: never retry (may lose), retry until acknowledged (may duplicate), exactly one processing (not achievable over a network; see Effectively-Once) | [056](Topics/056_Idempotency_and_Exactly_Once_Semantics.md) |
| Effectively-Once | At-least-once delivery combined with idempotent processing (deduplication), giving exactly-once *effects* | [056](Topics/056_Idempotency_and_Exactly_Once_Semantics.md) |

| Message Queue / Broker | A durable buffer between producers and consumers, run by a broker (RabbitMQ, SQS); holds work until a consumer is ready | [059](Topics/059_Message_Queues.md) |
| Competing Consumers | Many workers reading one queue, each message going to exactly one of them; scales work out | [059](Topics/059_Message_Queues.md) |
| Exchange | RabbitMQ component that routes a published message into one or more queues (enables publish/subscribe) | [059](Topics/059_Message_Queues.md) |
| Acknowledgement (Ack) | A consumer's confirmation that a message was processed; until then the broker keeps it and redelivers on a crash. Ack after processing = at-least-once | [059](Topics/059_Message_Queues.md) |
| Dead-Letter Queue (DLQ) | A queue for messages that fail repeatedly (poison messages), so they stop blocking the main queue | [059](Topics/059_Message_Queues.md) |
| Visibility Timeout | SQS mechanism: a received message is hidden for N seconds and reappears if not deleted, giving redelivery | [059](Topics/059_Message_Queues.md) |
| Publisher Confirm | The broker telling the producer it has stored the message | [059](Topics/059_Message_Queues.md) |

| Kafka Log / Offset | An ordered, append-only, retained log; each message has an offset, reading doesn't delete, and each consumer keeps its own offset (bookmark), enabling replay | [060](Topics/060_Log_Based_Streaming_Kafka.md) |
| Topic / Partition | A topic is a named stream split into partitions; each partition is an ordered log and the unit of scaling and ordering | [060](Topics/060_Log_Based_Streaming_Kafka.md) |
| Partition Key | The key hashed to choose a partition, keeping all events for one key in one partition (ordered); a shard key with hot-key and repartitioning caveats | [060](Topics/060_Log_Based_Streaming_Kafka.md) |
| Consumer Group | Consumers sharing a topic: each partition is read by exactly one consumer in the group; separate groups each receive every message | [060](Topics/060_Log_Based_Streaming_Kafka.md) |
| In-Sync Replica (ISR) / acks | A follower that is caught up with the leader; acks (0/1/all) sets how many copies must exist before the producer is told the write succeeded | [060](Topics/060_Log_Based_Streaming_Kafka.md) |
| Consumer Lag | Latest offset minus the consumer's committed offset; the Kafka equivalent of queue depth | [060](Topics/060_Log_Based_Streaming_Kafka.md) |
| Log Compaction | Retention mode that keeps only the latest value per key | [060](Topics/060_Log_Based_Streaming_Kafka.md) |

| Idempotent Producer | A producer that reuses a stable ID/sequence on retries while the broker deduplicates on it, removing duplicates caused by lost producer acks (Kafka: producer ID + sequence) | [061](Topics/061_Delivery_Guarantees.md) |
| Kafka Transactions | Atomic consume-process-produce inside Kafka: output messages and the consumer offset commit succeed or fail together; read_committed consumers see only committed output. Exactly-once only inside Kafka | [061](Topics/061_Delivery_Guarantees.md) |
| Dual-Write Problem | Updating a database and publishing an event are two systems with no atomic way to do both; a crash between them diverges (fixed by the outbox pattern, Topic 066) | [061](Topics/061_Delivery_Guarantees.md) |
| Dedup Key / Message ID | A producer-assigned identifier, identical on every redelivery, used by consumers (and idempotent brokers) to recognise duplicates; a broker delivery tag cannot serve because it changes | [061](Topics/061_Delivery_Guarantees.md) |

| Stream Processing | Computing continuously over events as they arrive (seconds), versus batch which processes collected data later | [062](Topics/062_Stream_Processing.md) |
| Window (Tumbling/Sliding/Session) | Bounded slice of an endless stream to aggregate over: tumbling = fixed, no overlap; sliding = fixed, overlapping; session = grouped by inactivity gaps | [062](Topics/062_Stream_Processing.md) |
| Event Time vs Processing Time | When an event actually happened vs when the system saw it; group by event time for correctness, which means handling late/out-of-order events | [062](Topics/062_Stream_Processing.md) |
| Watermark | The stream processor's estimate that all events up to time T have arrived; passing a window's end closes it. Longer lateness allowance = more complete but later | [062](Topics/062_Stream_Processing.md) |
| Checkpointing | Saving a stream job's state together with input offsets so it can restart and replay after a crash | [062](Topics/062_Stream_Processing.md) |
| Lambda vs Kappa | Lambda = batch layer plus stream layer; Kappa = streaming only, reprocess by replaying the log | [062](Topics/062_Stream_Processing.md) |

| Event vs Command | Event = immutable past-tense fact others may react to; command = imperative request addressed to one service expected to carry it out | [063](Topics/063_Event_Driven_Architecture.md) |
| Event-Carried State Transfer | Events include the data consumers need so they never call back; more decoupling, bigger events, consumers keep copies (vs thin event notification) | [063](Topics/063_Event_Driven_Architecture.md) |
| Choreography vs Orchestration | Choreography: services react to each other's events with no central controller; orchestration: a coordinator directs each step and tracks state | [063](Topics/063_Event_Driven_Architecture.md) |
| Correlation ID | An ID passed through every event/call of one logical request so it can be traced across services (distinct from the dedup ID, which prevents duplicate processing) | [063](Topics/063_Event_Driven_Architecture.md) |

| CQRS | Command Query Responsibility Segregation: separate models for writes (normalized, authoritative) and reads (denormalized, query-shaped), synced by events/CDC | [065](Topics/065_CQRS.md) |
| Read Model / Projection | A copy of data shaped for how it is read (e.g. a Redis timeline, a search index), built from the write side's events; no business rules | [065](Topics/065_CQRS.md) |
| Event Sourcing | Storing the sequence of events as the source of truth instead of overwriting current state; state is rebuilt by replaying the events. Independent of CQRS, often paired | [065](Topics/065_CQRS.md) |

| Outbox Pattern | Write the business row and an event row (outbox table) in one DB transaction; a relay publishes outbox rows to the broker afterwards. Solves the dual-write problem; delivery is at-least-once | [066](Topics/066_CDC_and_Outbox_Pattern.md) |
| Change Data Capture (CDC) | Streaming every insert/update/delete of a database as events by reading its write-ahead log (e.g. Debezium); cheap, commit-ordered, no app changes | [066](Topics/066_CDC_and_Outbox_Pattern.md) |
| Outbox Relay | The process that moves outbox rows to the broker, by polling the table or by CDC reading the log; at-least-once, so consumers dedupe on event ID | [066](Topics/066_CDC_and_Outbox_Pattern.md) |
| Debezium | A common open-source CDC tool that reads database logs (WAL/binlog) and publishes change events to Kafka | [066](Topics/066_CDC_and_Outbox_Pattern.md) |

| Object Storage | Flat store of objects (bytes + metadata) addressed by key inside a bucket, accessed over HTTP APIs (S3, GCS, Azure Blob); no folders, no in-place edits, huge scale and durability | [096](Topics/096_Object_Blob_Storage.md) |
| Pre-signed URL | A short-lived URL cryptographically signed for one object key and operation so a client can upload/download directly to storage without credentials or proxying through servers | [096](Topics/096_Object_Blob_Storage.md) |
| Multipart Upload | Splitting a large file into parts uploaded in parallel and retried individually, then assembled by the store; gives speed and resumability | [096](Topics/096_Object_Blob_Storage.md) |
| Erasure Coding | Splitting data into fragments plus parity pieces so any sufficient subset rebuilds the original; more space-efficient than full copies | [096](Topics/096_Object_Blob_Storage.md) |
| Durability vs Availability | Durability = data survives (not lost); availability = it can be read right now; S3: 11 nines durability, lower availability | [096](Topics/096_Object_Blob_Storage.md) |
| Lifecycle Policy | Rules that automatically move objects to cheaper storage classes or delete them after set ages | [096](Topics/096_Object_Blob_Storage.md) |

<!-- Rows added after each lesson -->

| Fan-out on Read (Pull) | Building a user's timeline when they open the app by fetching, merging and sorting recent items from everyone they follow; cheap to write, expensive to read | [R01b](Topics/R01b_News_Feed_Fan_Out_and_Redis_Timelines.md) |
| Fan-out on Write (Push) | Copying a new item's id into every follower's precomputed timeline at post time so reads are one lookup; one write per follower | [R01b](Topics/R01b_News_Feed_Fan_Out_and_Redis_Timelines.md) |
| Write Amplification | One logical write becoming many physical writes (one tweet = one write per follower); breaks down for accounts with millions of followers | [R01b](Topics/R01b_News_Feed_Fan_Out_and_Redis_Timelines.md) |
| Hybrid Fan-out | Push for normal accounts, no push for celebrities (merged at read time), and skip inactive users | [R01b](Topics/R01b_News_Feed_Fan_Out_and_Redis_Timelines.md) |
| Timeline (Mailbox) | A user's precomputed feed, stored as a Redis sorted set `timeline:{uid}` of tweet ids scored by millisecond timestamp, capped around 800 | [R01b](Topics/R01b_News_Feed_Fan_Out_and_Redis_Timelines.md) |
| Hydration | Fetching the full objects (tweet text, author, counts) for a list of ids read from a timeline, in one batch from the source DB or its cache | [R01b](Topics/R01b_News_Feed_Fan_Out_and_Redis_Timelines.md) |
