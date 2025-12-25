# MCQs: NoSQL

## Level 1 — Basic
1) CAP theorem states you can at most have (under partition):
	A. Consistency, Availability, Partition tolerance (choose two)  B. Consistency only  C. Availability only  D. Durability only
	Answer: A
	Explanation: In the presence of a partition, a distributed system must trade between C and A.

2) BASE expands to:
	A. Basically Available, Soft state, Eventual consistency  B. Binary Atomic Storage Engine  C. Backup and Snapshot Engine  D. Basic Array Storage Engine
	Answer: A
	Explanation: BASE captures AP-oriented systems’ philosophy.

3) Document stores primarily store:
	A. Rows  B. Key-value bytes  C. JSON-like documents  D. Adjacency lists only
	Answer: C
	Explanation: MongoDB stores BSON documents with flexible schema.

4) Column-family stores are best for:
	A. Deep graph traversals  B. Wide-row time-series  C. Ad-hoc joins  D. Strict transactions
	Answer: B
	Explanation: Cassandra excels at time-ordered data by partition keys and clustering columns.

5) Graph DBs excel when:
	A. Data is tabular only  B. Traversals are deep and frequent  C. Only aggregates are used  D. All data is denormalized flat
	Answer: B
	Explanation: Native relationship handling favors multi-hop queries.

6) Redis is typically used for:
	A. Data warehousing  B. OLTP heavy writes  C. Caching and sessions  D. Graph analytics
	Answer: C
	Explanation: In-memory KV supports low-latency cache/session storage.

7) MongoDB replication uses:
	A. Two-phase commit  B. Replica sets  C. Log shipping only  D. Shared-disk cluster
	Answer: B
	Explanation: Replica sets provide HA with a primary and secondaries.

8) Cassandra consistency can be tuned via:
	A. Isolation levels  B. Read/write consistency levels  C. Page size  D. Vacuum settings
	Answer: B
	Explanation: CL ONE/QUORUM/ALL control latency-consistency trade-offs.

9) Cypher is the query language for:
	A. Cassandra  B. MongoDB  C. Neo4j  D. RedisGraph only
	Answer: C
	Explanation: Neo4j’s declarative graph query language.

10) “Schema-less” in NoSQL means:
	A. No schema ever  B. Schema is enforced in app/collection level  C. Binary layouts only  D. You can’t validate data
	Answer: B
	Explanation: Validation often moves to application or collection validators.

## Level 2 — Intermediate
11) Embedding is preferred over referencing when:
	A. Subdocument reused across many parents  B. One-to-few, read together  C. Many-to-many  D. Very large subdocuments
	Answer: B
	Explanation: Embedding improves locality for one-to-few tightly coupled data.

12) In Cassandra, a hot partition occurs when:
	A. Partition key has uniform distribution  B. Many writes hit the same key  C. TTL used  D. Secondary indexes exist
	Answer: B
	Explanation: Choose partition keys to spread load across nodes.

13) For time-series in Cassandra, a good primary key is:
	A. (ts)  B. (device_id, ts)  C. (ts, device_id)  D. (value, ts)
	Answer: B
	Explanation: Partition by device, cluster by ts for range scans.

14) In MongoDB, an array index on `tags` supports:
	A. Exact match only  B. Matching any tag in the array  C. Only prefix tags  D. Aggregations only
	Answer: B
	Explanation: Multikey indexes index each array element.

15) For a social feed, denormalization helps by:
	A. Removing all references  B. Precomputing fan-out/fan-in timelines  C. Using joins at read time  D. Avoiding indexes
	Answer: B
	Explanation: Materialized timelines reduce read-time aggregation cost.

16) Eventual consistency means:
	A. Reads always see latest  B. Updates never conflict  C. Replicas converge if no further updates  D. No replication
	Answer: C
	Explanation: AP systems converge over time without new writes.

17) MongoDB aggregation pipeline stage to group:
	A. $match  B. $project  C. $group  D. $lookup
	Answer: C
	Explanation: `$group` performs grouping and aggregations.

18) Cassandra LWT is based on:
	A. Paxos  B. Raft  C. 2PC  D. Gossip only
	Answer: A
	Explanation: Lightweight transactions (IF conditions) use Paxos.

19) Redis persistence options include:
	A. Append-only file (AOF) and RDB snapshots  B. WAL only  C. No persistence  D. Mirror only
	Answer: A
	Explanation: AOF logs operations; RDB creates point-in-time snapshots.

20) Neo4j relationship traversal complexity depends mainly on:
	A. Node labels only  B. Out-degree and depth  C. Index fill factor  D. Page size only
	Answer: B
	Explanation: The branching factor and path length dominate traversal cost.

## Level 3 — Advanced
21) For product-catalog (doc store), choose embedding for variants when:
	A. Variants shared across products  B. Variant list small and always read with product  C. Variants massive and independent  D. Variants updated separately at high rate
	Answer: B
	Explanation: Embedding boosts locality when reads need both parent and children.

22) Cassandra data model to support “all messages for a chat room by time”:
	A. messages(room_id, ts, sender, body) PRIMARY KEY((room_id), ts)  B. PRIMARY KEY((ts), room_id)  C. PRIMARY KEY(room_id)  D. PRIMARY KEY((sender), ts)
	Answer: A
	Explanation: Partition by room; cluster by ts for range queries.

23) To avoid wide partitions in Cassandra for hot users, you can:
	A. Ignore it  B. Add a bucketing suffix to partition key (e.g., day)  C. Use 2PC  D. Use joins
	Answer: B
	Explanation: Bucketing spreads load while preserving queryability.

24) MongoDB $lookup is used for:
	A. Window functions  B. Join-like reference resolution  C. Sorting  D. Sharding
	Answer: B
	Explanation: `$lookup` performs left-outer join semantics across collections.

25) Graph “friends-of-friends who like X” is efficient in Neo4j because:
	A. Denormalization only  B. Relationship indexes  C. Native adjacency and pointer chasing  D. SQL indexes
	Answer: C
	Explanation: Graph engines traverse edges directly.

26) Event sourcing pairs well with NoSQL because:
	A. NoSQL ignores ordering  B. Append-only logs map to KV/doc/column models  C. No queries needed  D. Graph only
	Answer: B
	Explanation: Append-only streams fit scalable storage and can be projected.

27) In MongoDB sharding, a bad shard key is one that:
	A. Is high-cardinality and evenly distributed  B. Causes monotonically increasing inserts on one shard  C. Is compound  D. Uses hashed value for even spread
	Answer: B
	Explanation: Monotonic keys (e.g., timestamps) overload a single shard.

28) Cassandra consistency for global counter reads with moderate correctness:
	A. ONE  B. QUORUM  C. ALL  D. ANY
	Answer: B
	Explanation: QUORUM balances correctness and latency.

29) For heavy analytical aggregations in NoSQL, prefer:
	A. KV store  B. Column-family with Spark/Presto  C. Graph traversal  D. OLTP RDBMS only
	Answer: B
	Explanation: Columnar layouts integrate with analytics engines effectively.

30) Choosing NoSQL over RDBMS is most justified when:
	A. Strict transactions across many entities  B. Complex joins central  C. Massive scale with simple access patterns and evolving schema  D. Need ACID everywhere
	Answer: C
	Explanation: NoSQL shines for scale, availability, and flexible schemas with predictable access.

31) For search with relevance ranking, a better fit often is:
	A. MongoDB only  B. Redis only  C. Elasticsearch/OpenSearch  D. Neo4j only
	Answer: C
	Explanation: Specialized inverted indexes and scoring models.

32) MongoDB write concern `w: majority` ensures:
	A. Durability on all nodes  B. Acknowledgment by majority of replica set  C. Linearizability always  D. No replication lag
	Answer: B
	Explanation: Majority ack improves durability/availability trade-offs.

33) Cassandra tombstones are created by:
	A. UPDATE  B. DELETE/TTL expiry  C. SELECT  D. ALTER
	Answer: B
	Explanation: Tombstones mark deleted or expired data for compaction.

34) Graph shortest path is faster in Neo4j than SQL joins because:
	A. It uses recursion only  B. It scans every node  C. Pointer-based traversals avoid repeated join planning  D. Materialized views only
	Answer: C
	Explanation: Traversal is computationally local vs global join planning.

35) Redis sorted sets support:
	A. Key ordering only  B. Member with score and range queries  C. Joins  D. Graph traversals
	Answer: B
	Explanation: ZSETs are ideal for leaderboards and time windows.

36) MongoDB unique index on nested field ensures:
	A. Duplicates allowed  B. Unique across documents for that field  C. Only per-shard uniqueness  D. No effect
	Answer: B
	Explanation: Unique constraints can target nested paths when indexed.

37) Cassandra secondary indexes are:
	A. Always recommended  B. Limited and workload-dependent  C. Replacements for primary keys  D. Graph optimized
	Answer: B
	Explanation: Use carefully; model primary access via partition keys.

38) Data locality in Cassandra depends primarily on:
	A. Clustering columns  B. Partition key  C. Secondary indexes  D. Bloom filters
	Answer: B
	Explanation: Partition key determines node placement and locality.

39) For fraud graph analytics, pick:
	A. Neo4j  B. Cassandra only  C. Redis only  D. MySQL only
	Answer: A
	Explanation: Graph queries expose connected components and patterns.

40) To minimize hot keys in Redis for counters:
	A. Use one global key  B. Shard counters by hash prefix  C. Use transactions only  D. Use graph
	Answer: B
	Explanation: Sharding spreads load and reduces contention.
