# Chapter 15: NoSQL Databases

## 1. Chapter Objective
Understand NoSQL data models (key-value, document, column-family, graph), CAP/BASE trade-offs, modeling strategies, and when to prefer NoSQL vs relational systems.

## 2. Syllabus Coverage
- Types: KV (Redis), Document (MongoDB), Column-family (Cassandra), Graph (Neo4j)
- CAP theorem and BASE; consistency models
- Data modeling patterns: denormalization, embedding vs referencing, partition keys
- Query capabilities, indexing, aggregation; sharding and replication

## 3. Conceptual Introduction
NoSQL systems optimize for scale, availability, and flexible schemas. They relax some relational guarantees to handle massive, evolving datasets and access patterns.

## 4. Core Theory Explanation

### A. CAP Theorem
- Under network Partition, a system must choose Consistency or Availability
- CP: prefer consistency (e.g., HBase); AP: prefer availability (e.g., Cassandra)

### B. BASE
- Basically Available, Soft state, Eventual consistency
- Contrast with ACID: NoSQL often targets availability and partition tolerance

### C. Key-Value Stores (Redis, Dynamo-style)
- Access by key; values opaque to store
- Great for caching, sessions, leaderboards
```bash
SET user:1001 '{"name":"Alice","g":9.1}'
GET user:1001
```

### D. Document Stores (MongoDB)
- JSON-like documents; schema-on-write is flexible
- Embedding for locality; referencing for sharing/large subdocs
```javascript
db.students.insertOne({
	_id: 1001,
	name: "Alice",
	dept: "CS",
	enrollments: [ {course:"DBMS", sem:"2025S", grade:"A"} ]
})
```

### E. Column-Family Stores (Cassandra)
- Wide rows; partition key decides data placement
- Tunable consistency (QUORUM/ONE/ALL)
```sql
CREATE TABLE enrollment (
	student_id int,
	course text,
	sem text,
	grade text,
	PRIMARY KEY ((student_id), sem, course)
);
```

### F. Graph Databases (Neo4j)
- Nodes, relationships, properties; Cypher query language
```cypher
MATCH (s:Student {id:1001})-[:ENROLLED_IN]->(c:Course)
RETURN c.title
```

### G. Modeling Trade-offs
- Embedding vs referencing (document):
	- Embed for one-to-few, local reads; reference for one-to-many, shared subdocs
- Partition keys (column-family):
	- Choose keys matching query access; avoid hotspots; ensure bounded partitions
- Graph:
	- Model traversals naturally; avoid forced joins

## 5. Definitions & Key Terminology
- Sharding: Horizontal partitioning across nodes
- Replica set (MongoDB): Primary/secondary replication group
- Tunable consistency (Cassandra): Read/write CLs controlling consistency/latency
- Cypher: Declarative graph query language for Neo4j

## 6. Visual Learning
```
Relational (Tables)  |  Document (JSON)  |  Column (CF)  |  Graph (Nodes/Edges)
```

## 7. Worked Examples

### 7.1 E-commerce Catalog (Document)
- Product with variants, prices, tags; embed variants, reference reviews
```javascript
{
	_id: "SKU-123",
	title: "Running Shoe X",
	variants: [ {size:8, price:4999}, {size:9, price:4999} ],
	tags: ["shoe","running"],
	brand: { id: "BR-9", name:"FastFeet" },
	review_ids: ["R-100","R-101"]
}
```

### 7.2 Time-series (Column-family)
- Partition by device_id; cluster by timestamp for range scans
```sql
CREATE TABLE sensor_reading (
	device_id text,
	ts timestamp,
	value double,
	PRIMARY KEY ((device_id), ts)
) WITH CLUSTERING ORDER BY (ts DESC);
```

### 7.3 Social Graph (Neo4j)
```cypher
MATCH (a:User {id:1})-[:FOLLOWS*1..3]->(b)
RETURN DISTINCT b LIMIT 50;
```

## 8. Practice Questions
- Pick embed vs reference for: orders with line items; users with addresses
- Choose partition keys for: chat messages, IoT telemetry, clickstream
- Design a graph for “recommendation by friends-of-friends”

## 9. Common Misconceptions
- “NoSQL means no schema” → Schemas live in application/validation layers; design still matters
- “Eventual consistency is always acceptable” → Some flows need transactions; use multi-document TX when available
- “NoSQL is faster by default” → Depends on workload; poor modeling can be worse

## 10. Quick Revision
- NoSQL types: KV, document, column-family, graph
- CAP/BASE trade-offs; pick per workload
- Modeling patterns: embedding, partitioning, traversals

## 11. Resources
- Designing Data-Intensive Applications (Kleppmann)
- MongoDB, Cassandra, Redis, Neo4j official docs
