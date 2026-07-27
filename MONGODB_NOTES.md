# MongoDB — From Basics to Hyper-Advanced (10x Dev Notes)

> Not "what the command does" but *how it works underneath, what it costs, how it fails, and how you debug it at 3am*. Read top-to-bottom once, then use as reference.
>
> **Markers:** 🎯 high-leverage / interview point · ⚠️ production footgun · 🔴 cost or resource blow-up · 📐 number worth memorizing

## Contents

1. **Foundations & the Document Model** — BSON internals, ObjectId anatomy, CRUD in depth, cursors, the driver connection model, deployment topologies
2. **Schema Design & Data Modelling Patterns** — embed vs reference, every canonical pattern, anti-patterns, schema governance, multi-tenancy
3. **Indexing Internals & Query Optimization** — B+tree mechanics, every index type, the ESR rule, the query planner, `explain()` as a craft
4. **Query Language & the Aggregation Framework** — every operator and stage, the pipeline optimizer, three full worked pipelines
5. **Replication, Transactions & Consistency** — the oplog, elections, write/read concern, causal consistency, transactions, change streams
6. **Sharding & Horizontal Scale** — shard key selection, chunks and the balancer, resharding, capacity planning
7. **Storage Engine, Operations, Security & Production** — WiredTiger internals, performance triage, security, backups, upgrades, the on-call runbook
8. **Appendix** — gap coverage, numbers to memorize, cheat sheets, error taxonomy, decision tables, interview rapid-fire, a 90-day plan

---

## 1. Foundations & the Document Model

### 1.1 What MongoDB actually is

MongoDB is a distributed database whose unit of storage, transfer, indexing and atomicity is a single **BSON document**. Everything else — replication, sharding, the aggregation framework, change streams — is built on top of that one decision. It is not "schemaless"; it is *schema-on-write-by-the-application*. The server enforces exactly three things by default: documents must be valid BSON, they must be under 16 MB, and `_id` must be unique within the collection. Everything else is your problem (or your `$jsonSchema` validator's — see section 2).

Architecturally: a WiredTiger B-tree storage engine (section 7) under a replicated write-ahead log (the oplog, section 5), fronted by a cost-based query planner that races candidate plans (section 3), horizontally partitioned by a range- or hash-partitioned shard key (section 6). Single-node MongoDB is a competent B-tree database with a weird query language; the reason to run it is the operational path from one node to a hundred without rewriting the data access layer.

🎯 The central mechanical fact, from which most modelling advice derives: **a write to a single document is atomic, always, with no transaction needed — including writes that touch nested subdocuments and arrays.** WiredTiger takes a document-level write lock, applies the update, and commits. If your consistency boundary fits in one document, you get ACID for free at full speed. If it doesn't, you need multi-document transactions, which cost you (section 5). Document modelling in MongoDB is largely the art of making the consistency boundary and the read boundary the same thing.

| System | Data model | Query model | Scale-out | Where it beats MongoDB | Where MongoDB beats it |
|---|---|---|---|---|---|
| PostgreSQL (+ JSONB) | Relational rows, JSONB columns | Full SQL, joins, CTEs, window fns | Manual (Citus/partitioning) | Multi-table constraints, ad-hoc joins, BI tooling, cheap single node | Built-in sharding, partial in-place updates of nested fields, elastic ops, polymorphic docs with plain B-tree indexes |
| DynamoDB | Item (400 KB), PK + SK | Key/range lookups only | Automatic, unbounded | Predictable p99 at any scale, zero ops | Ad-hoc queries, secondary indexes on anything, aggregation, no capacity modelling |
| Cassandra / ScyllaDB | Wide-column, partition + clustering key | CQL, no joins, query-per-table | Automatic, masterless | Write throughput at huge scale, multi-DC active/active | Reads by non-key fields, aggregations, updates that aren't blind writes |
| Elasticsearch | Inverted index over JSON | Relevance ranking, analyzers, facets | Automatic | Full-text relevance, analytics on text | Being a system of record: durable, transactional, read-your-own-write |

⚠️ The Postgres JSONB comparison deserves precision because it's the one people get wrong. A `jsonb` value is stored as a single opaque binary blob; updating one key rewrites and re-TOASTs the entire value and produces a whole new row version. MongoDB updates a nested field by applying a WiredTiger *modify* (a byte-range delta) to the record when the change is small, which is why `$inc` on a counter inside a 200 KB document is cheap in MongoDB and expensive in Postgres JSONB. Conversely, Postgres's GIN index on JSONB is one index covering all paths; MongoDB needs one B-tree per path you query (or a wildcard index). Neither is universally better — but "just use JSONB in Postgres" ignores the update-path cost, and "MongoDB is faster" ignores that Postgres will out-join it every single time.

**Choose MongoDB when:** your domain has natural aggregate roots that are read and written whole (an order with its lines, a user with their preferences, a device reading with its tags); your schema genuinely varies per record or evolves weekly; you need secondary indexes *and* horizontal write scaling in the same system; you want change streams as a first-class CDC/event feed; you need geospatial + text + vector + operational data in one engine without three pipelines.

**Do NOT choose MongoDB when:** your model is fundamentally many-to-many and every query is a 4-table join — you will re-implement a join engine in application code and it will be slower and buggier; you need cross-row invariants enforced by the database (foreign keys, `CHECK` across rows, deferrable constraints) — MongoDB has none of these; your workload is analytical scan-and-aggregate over columns (use a columnar store; the aggregation framework is row-oriented and will read whole documents); you need mature SQL BI tooling without a connector layer; or your "documents" are actually unbounded — an array that grows forever hits the 16 MB wall and there is no graceful degradation, only a hard failure at 3am.

### 1.2 BSON: the wire and storage format

BSON is a length-prefixed, ordered, typed serialization: `int32 totalLength | (byte type, cstring name, value)* | 0x00`. Three consequences fall out immediately. It is **ordered** — field order is preserved on disk and on the wire, and it matters for equality comparison of embedded documents. It is **length-prefixed** — skipping a field you don't need is a pointer add, not a parse, which is why projection is cheap and why the driver can walk a document without materializing it. And it is **typed** — unlike JSON there is a real difference between `42` the int32, `42` the int64 and `42.0` the double, and that difference will eventually break a query you wrote.

| Type | BSON id | Notes / exact semantics |
|---|---|---|
| Double | 1 | IEEE-754 binary64. Default for any JS number in mongosh, including integers. |
| String | 2 | UTF-8, length-prefixed, may contain `\0`. |
| Object | 3 | Embedded document. Ordered. |
| Array | 4 | An embedded document with keys `"0"`,`"1"`,… — so arrays cost the key bytes. |
| BinData | 5 | With a subtype byte: `0x00` generic, `0x02` legacy binary (avoid), `0x03` legacy UUID (Java/C#/Python legacy byte order!), `0x04` standard UUID, `0x05` MD5, `0x06` encrypted (CSFLE/Queryable Encryption), `0x07` compressed column (time-series), `0x08` sensitive, `0x80+` user-defined. |
| Undefined | 6 | Deprecated. Never write it. |
| ObjectId | 7 | 12 bytes, see §1.3. |
| Boolean | 8 | |
| Date | 9 | **Signed int64 milliseconds since Unix epoch.** Signed, so pre-1970 dates work. No timezone, no sub-millisecond precision. |
| Null | 10 | Distinct from missing — see below. |
| Regex | 11 | Pattern + flags, stored natively; `$regex` against an indexed field can only use the index for prefix-anchored, case-sensitive patterns. |
| DBPointer / Code / Symbol / CodeWScope | 12,13,14,15 | Deprecated or near-dead. `$where` (Code) is a full JS interpreter per document — 🔴 never in production. |
| Int32 | 16 | |
| Timestamp | 17 | **Internal replication type**: 4-byte seconds + 4-byte ordinal. Not a user date type. Using it as one is a classic beginner error. |
| Int64 | 18 | |
| Decimal128 | 19 | IEEE-754 decimal128: 34 significant decimal digits, exponent range 10^-6143 … 10^6144. Exact decimal arithmetic. |
| MinKey / MaxKey | -1 / 127 | Sort sentinels; used internally by sharding for chunk bounds. |

📐 **Money rule:** never use Double. `0.1 + 0.2 !== 0.3` in binary64, and `$inc` on a balance accumulates error that a nightly reconciliation job will eventually find. Use `Decimal128` for currency amounts you must sum exactly, or `Int64` minor units (cents) if you never divide. Decimal128 arithmetic is software-emulated and roughly an order of magnitude slower than double, and it is 16 bytes vs 8 — for a ledger that is the correct trade; for telemetry it is not.

```javascript
// mongosh — the shell defaults everything numeric to double. Be explicit.
db.ledgerEntries.insertOne({
  accountId: "acct_9f31",
  amountMinor: Long("1999"),                  // int64 cents
  amountDecimal: Decimal128("19.99"),         // exact
  amountNaive: 19.99,                         // double — 19.989999999999998436...
  postedAt: new Date(),                       // BSON Date (int64 ms)
  version: Int32(3)
});
// Aggregation proves it:
db.ledgerEntries.aggregate([{ $project: {
  d: { $add: ["$amountDecimal", Decimal128("0.01")] },  // Decimal128("20.00")
  f: { $add: ["$amountNaive",  0.01] }                  // 20.000000000000004
}}]);
```

⚠️ Mixing numeric types in one field is legal and will hurt you. `{ quantity: 5 }` (double, from a JS client) and `{ quantity: NumberInt(5) }` (int32, from a Java client) both match `{quantity: 5}` because MongoDB compares numbers *numerically across types*, but `$type: "int"` distinguishes them, sorting is fine, and a Decimal128 written into a field the rest of the app reads as double will silently lose precision on the client side. Pin numeric types at the driver layer.

**null vs missing vs undefined.** These are three different states and the query language deliberately blurs two of them. `{ shippedAt: null }` matches documents where `shippedAt` is BSON null *and* documents where the field is absent entirely. `{ shippedAt: { $exists: false } }` matches only the absent ones. `{ shippedAt: { $type: "null" } }` matches only the explicit nulls. 🎯 In sort and index order, a missing field is treated as null — which means a sparse index and a normal index give different result *sets* for a sort, not just different performance. Model deliberately: either always write the field (with null for "known absent") or never write it (absent means unknown), and never mix the two conventions in one collection, because no query can then distinguish "we don't know" from "we know it's nothing".

**BSON comparison order.** When values of different types meet in a comparison, index, or sort, MongoDB uses a fixed canonical type order, lowest to highest:

```
MinKey < Undefined < Null < Numbers (int32/int64/double/decimal, compared numerically)
       < String/Symbol < Object < Array < BinData < ObjectId < Boolean
       < Date < Timestamp < Regex < MaxKey
```

🎯 This bites in three specific places. (1) **Date < Timestamp**, so a collection where some rows got a Timestamp by accident will sort them all after every real Date, forever. (2) A `$gt: 0` range query on a field that is sometimes a string returns no strings — correct, but surprising when your "numeric" field was populated by a CSV import as `"0"`. (3) Sorting an **array-valued field** does not sort by "the array"; ascending sort uses the array's *minimum* element as the sort key and descending uses its *maximum*. So `sort({tags: 1})` on `["zebra","alpha"]` sorts as `"alpha"`, and the same document sorts as `"zebra"` when you flip the direction. Embedded documents compare field-by-field in **stored order**: `{firstName:"Ada", lastName:"Lovelace"}` is not equal to `{lastName:"Lovelace", firstName:"Ada"}` for an exact-match query, and the two hash to different index keys.

📐 **16 MB** (`BSONObjMaxUserSize` = 16,777,216 bytes) is the maximum size of a single document, and also the maximum size of a single command reply batch. It exists to bound per-operation memory on the server and per-message buffers in every driver: the server must be able to materialize a document to update it, and an unbounded document size means unbounded RAM amplification under concurrency. The internal limit is 16 MB + 16 KB, so the server can wrap your document in metadata during replication. 📐 **100** is the maximum nesting depth; exceed it and the write is rejected with `FailedToParse`. Both limits are non-negotiable and non-configurable. Design so that no array in your data model can grow without bound (section 2, the outlier and bucket patterns).

### 1.3 `_id`, ObjectId, and choosing a primary key

Every document has an `_id`. If you don't supply one, the **driver** (not the server) generates an ObjectId before sending the insert, which is why `insertOne` can return the `_id` without a round trip. Every collection has a unique index named `_id_` on it that cannot be dropped and cannot be made non-unique. `_id` is immutable: you cannot `$set` it, and `replaceOne` with a different `_id` fails. `_id` may be any BSON type except an array, and it may be an embedded document (with the field-order caveat above).

**ObjectId is exactly 12 bytes:**

```
| 0 1 2 3 | 4 5 6 7 8         | 9 10 11 |
| ts(BE)  | random per-process| counter |
  4 bytes   5 bytes             3 bytes (BE, random start, wraps at 2^24)
```

The timestamp is **seconds** since the Unix epoch, big-endian, so the hex string representation sorts in the same order as the binary value and roughly in time order. The 5-byte random value is generated once per process (before 3.4 this was 3 bytes of machine hash + 2 bytes of PID, which collided in containers — that's why it changed). The counter starts at a random value and increments per ObjectId within the process.

What that guarantees: uniqueness with overwhelming probability across processes; **coarse** sortability at one-second resolution; and monotonic ordering *within a single process* within a second. What it does **not** guarantee: 📐 there is no ordering between two ObjectIds generated in the same second by different processes, so `sort({_id: 1})` is *not* insertion order in any multi-client system; `_id` order is not commit order (a slow transaction can commit an older `_id` later); and it is not a security token — it leaks creation time and is trivially enumerable within a second. ⚠️ Do not use ObjectId timestamps for billing periods or anything where a one-second bucket matters, and do not expose ObjectIds as unguessable identifiers. The 4-byte timestamp is treated as unsigned by the current spec (good until 2106), but several older driver implementations parsed it signed and will misbehave in 2038.

**Custom `_id`.** Replacing `_id` with your natural key is one of the highest-leverage moves available: it removes the extra unique index you would otherwise need, removes a lookup, and makes upserts idempotent. `_id: "user:8837:session:2026-07-27"` or a composite `_id: { tenantId: "acme", sku: "SKU-4419" }` are both fine. 🎯 The cost: `_id` is the shard key's mandatory companion in a lot of designs, every secondary index entry stores a reference to the record, and on a **clustered collection** (§1.4) every secondary index stores the whole `_id` value — so a 60-byte string `_id` inflates every secondary index by ~48 bytes per entry versus an ObjectId.

| Key choice | Bytes (BSON) | Index locality | Time-sortable | Notes |
|---|---|---|---|---|
| ObjectId | 12 | Excellent (right-side append) | ~1s resolution | Default. Leaks creation time. |
| UUIDv4 as BinData(4) | 16 | 🔴 Terrible — random inserts touch every leaf page | No | Kills WiredTiger's append optimization; cache churn |
| UUIDv4 as **string** | 38 | Terrible | No | 🔴 Never do this: 38 bytes vs 16, and every index entry pays it |
| UUIDv7 / ULID as BinData | 16 | Excellent (48-bit ms prefix) | Yes, ms | The right answer when you need client-generated global IDs |
| Natural composite key | varies | Depends on prefix | Depends | Free uniqueness constraint; watch total size |

🔴 The UUIDv4 cost is concrete, not theoretical. Insert 100M documents with a random 16-byte `_id` into a collection whose index is 3 GB, on a box with a 2 GB WiredTiger cache: every insert dirties a random leaf page, so essentially every insert is a cache miss plus an eventual page write. The same workload with ObjectId or UUIDv7 touches the same handful of right-most pages, which stay resident. I have watched a migration from UUIDv4 strings to UUIDv7 BinData cut an ingest job from 6 hours to 40 minutes and shrink the index from 3.8 GB to 1.6 GB, with no other change.

### 1.4 Databases, collections, namespaces, and the specialized collection types

A **namespace** is `<database>.<collection>`. 📐 Database names are limited to 64 bytes; the full namespace is limited to 255 bytes (4.4+; 120 on ancient MMAPv1). Database names cannot contain `/ \ . " $ *  < > : | ?` or spaces (the Windows-safe set is enforced everywhere in practice) and are compared case-insensitively for creation — you cannot have `Reporting` and `reporting` on the same server. Collection names cannot start with `system.`, cannot contain `$` (with grandfathered exceptions), and cannot be empty. There is no meaningful per-server limit on the number of collections in modern versions, but each collection plus each index is a WiredTiger table with an open file handle and its own cache footprint: 🔴 10,000 collections × 4 indexes = 50,000 files, and startup, `--repair`, and initial sync times scale with that. Multi-tenancy by collection-per-tenant falls over somewhere in the low tens of thousands.

📐 Field names since MongoDB 5.0 *may* start with `$` or contain `.` when stored — but dotted paths in queries then become ambiguous and you need `$getField` / `$setField` to reach them. ⚠️ Treat this as a compatibility escape hatch for ingesting foreign data, never as a design choice.

**Capped collections.** A fixed-size, insertion-ordered ring buffer. Created with an explicit byte size (rounded up to a multiple of 256) and optionally a max document count. Reads in `$natural` order come back in insertion order without a sort. When full, the oldest documents are overwritten. ⚠️ Since 4.2 an update that *grows* a document in a capped collection is a hard error, because there is nowhere to put the extra bytes. Capped collections cannot be sharded and do not support TTL indexes. The oplog is a capped collection (a special one — it can be resized online with `replSetResizeOplog`). For application use they are almost always the wrong answer today: use a TTL index for expiry, change streams instead of tailable cursors, and a time-series collection for metrics.

```javascript
db.createCollection("auditRing", { capped: true, size: 268435456, max: 1000000 });
db.auditRing.find().sort({ $natural: -1 }).limit(20);   // newest 20, no index needed
```

**Clustered collections (5.3+).** Normally a collection is a WiredTiger table keyed by an internal 64-bit RecordId, plus a separate `_id_` B-tree mapping `_id → RecordId`; an `_id` lookup is therefore two B-tree traversals. A clustered collection stores the documents *in the `_id` index itself*, ordered by `_id`.

```javascript
db.createCollection("deviceEvents", {
  clusteredIndex: { key: { _id: 1 }, unique: true, name: "eventsClustered" },
  expireAfterSeconds: 7776000                 // 90d TTL driven by the clustered key
});
```

The key **must** be `{_id: 1}` and `unique` **must** be true — there are no other clustered key shapes. You cannot convert an existing collection in place (you must create-and-copy), you cannot drop the clustered index, and the collection cannot be capped. The wins: one fewer index to store and maintain, single-traversal `_id` lookups, and range scans on `_id` that read sequentially — excellent when `_id` is an ObjectId/ULID and you query by time range. 🎯 The catch: **secondary indexes now store the full `_id` value as the record pointer**, so with a large custom `_id` every secondary index gets fatter and every secondary-index lookup pays a comparison-heavy clustered-tree descent instead of a cheap RecordId fetch. Clustered collections are a clear win for `_id`-range-scan workloads (event logs, TTL queues) and a clear loss for collections with many secondary indexes and a fat `_id`.

**Views.** A view is a stored name plus an aggregation pipeline against a source collection, materialized nowhere and recomputed on every query. It lives in `system.views`. Queries against it are inlined into the pipeline, so the underlying collection's indexes are used normally — but a `$group` or `$unwind` in the view definition destroys index usage for everything downstream. Views are read-only. 📐 Views may be nested up to 20 levels. ⚠️ Restrictions that surprise people: `find()` on a view cannot use the `$`, `$elemMatch`, `$slice`, or `$meta` projection operators; `$text` is not allowed; `$natural` sort is not allowed; and the view's collation is fixed at creation time and every query must match it.

```javascript
db.createView("activeEnterpriseAccounts", "accounts",
  [{ $match: { status: "active", plan: "enterprise" } },
   { $project: { billingContact: 0 } }]);
```

**On-demand materialized views** are the opposite trade: run the pipeline on a schedule and write results into a real collection with `$merge` (4.2+), which can insert/update/replace/fail per matching `_id` and therefore supports *incremental* refresh. `$out` (older) replaces the entire target collection atomically at the end and can write to another database since 4.4. Use `$merge` for rollups you refresh every N minutes; use `$out` for full rebuilds.

**Time-series collections (5.0+).** These look like a normal collection but are a view over a hidden bucketed collection, `system.buckets.<name>`. You declare a `timeField`, an optional `metaField` (the immutable identity of the series — device id, tenant, symbol), and either a `granularity` or explicit bucket bounds.

```javascript
db.createCollection("sensorReadings", {
  timeseries: { timeField: "ts", metaField: "sensor", granularity: "seconds" },
  expireAfterSeconds: 2592000
});
db.sensorReadings.insertOne({
  ts: new Date(), sensor: { deviceId: "hvac-114", site: "ams1" },
  tempC: 21.4, humidity: 41.2, rpm: 1180
});
```

Internally, inserts with the same `metaField` and nearby `timeField` are *coalesced into one bucket document* that looks roughly like:

```javascript
{ _id: ObjectId("..."),                            // encodes bucket min time
  control: { version: 2, min: { ts: ISODate("...") , tempC: 20.9 },
                         max: { ts: ISODate("...") , tempC: 22.1 }, count: 943 },
  meta:    { deviceId: "hvac-114", site: "ams1" }, // stored ONCE for 943 measurements
  data:    { ts: <compressed column>, tempC: <compressed column>, ... } }
```

📐 A bucket closes at **1000 measurements**, at ~**125 KB** (`timeseriesBucketMaxSize` = 128,000 bytes) of uncompressed data, or when the time span exceeds the granularity bound: `seconds` → 1 hour, `minutes` → 24 hours, `hours` → 30 days (6.3+ lets you set `bucketMaxSpanSeconds`/`bucketRoundingSeconds` directly). Since 5.2 the default bucket format (`control.version: 2`) stores each field as a compressed column with delta/delta-of-delta encoding, which is where the storage win comes from: 🎯 **the `metaField` is stored once per bucket instead of once per measurement, and per-field columnar compression typically yields 3–10× smaller on-disk size than the equivalent normal collection**, plus far fewer index entries (one per bucket, not one per measurement). MongoDB 8.0 added block-based (columnar) processing of these buckets in the query engine, which is a large additional speedup on scan-heavy aggregations.

⚠️ Time-series footguns, in the order they will hit you. (1) **Cardinality of `metaField` drives memory**: the server keeps one open bucket per active series in RAM; a million distinct meta values means a million open buckets and eviction thrash. Put the *series identity* in meta and nothing else — never a request id, never a timestamp. (2) **TTL is bucket-granular**: `expireAfterSeconds` deletes whole buckets once the bucket's maximum time is past the threshold, so data lives measurably longer than you asked. (3) Updates and deletes were impossible in 5.0; 6.0 added deletes and `metaField`-only updates; later 7.x/8.x relaxed this further — check your exact release notes before designing around mutation, and assume time-series is append-only. (4) No unique indexes on measurement fields. (5) Sharding a time-series collection requires a shard key built from `metaField` and/or `timeField`.

Use a time-series collection when data is append-mostly, timestamped, and grouped into series, and you query it by series + time range. Use a normal collection when you need mutation, unique constraints, arbitrary secondary index shapes, or when a "reading" is really an entity with its own lifecycle.

### 1.5 CRUD in real depth

**Inserts.** `insertMany` takes `ordered: true` by default: the server applies documents sequentially and *stops at the first error*, leaving prior documents inserted. With `ordered: false` it applies all of them, collects every failure into a single `BulkWriteError`, and is free to apply them concurrently — for bulk loads this is typically 2–5× faster and is what you want, provided your application can tolerate partial success. 📐 Drivers split large batches at **100,000 operations** (`maxWriteBatchSize`) and at **48 MB** of message payload (`maxMessageSizeBytes` = 48,000,000), so a single `insertMany` of a million documents becomes at least ten round trips whether you asked for that or not.

**Projection.** Inclusion and exclusion cannot be mixed in one projection, except that `_id` may always be excluded. Four special operators exist and each has a sharp edge:

```javascript
// $slice: last 3 comments, no matter how many there are
db.articles.findOne({ _id: articleId }, { comments: { $slice: -3 } });

// $elemMatch (projection): return ONLY the first array element matching the criteria
db.orders.find({ "lineItems.status": "backordered" },
               { lineItems: { $elemMatch: { status: "backordered" } }, orderNumber: 1 });

// positional $: same idea, but the criteria come from the QUERY, and it must
// reference the array field or the server errors.
db.orders.find({ "lineItems.sku": "SKU-4419" }, { "lineItems.$": 1 });
```

⚠️ Both `$elemMatch` projection and positional `$` return **at most one** element. If three line items are backordered you get one, silently. Use an aggregation `$filter` when you need all matches. Since 4.4, `find` projections also accept full aggregation expressions (`{ total: { $sum: "$lineItems.amount" } }`), which quietly removed most reasons to reach for a pipeline on simple reads.

**Dot notation and arrays** is the foundational gotcha of the whole query language. `{ "lineItems.qty": { $gt: 5 }, "lineItems.sku": "SKU-4419" }` does **not** mean "a line item with that SKU and qty > 5" — it means "some element has qty > 5" AND "some (possibly different) element has that SKU". 🎯 `$elemMatch` is the only way to bind both conditions to the same array element. `"lineItems.0.sku"` addresses positionally, and is ambiguous if an element is itself a document with a field literally named `"0"`.

**Field update operators.** `$set`, `$unset`, `$inc`, `$mul`, `$min`, `$max`, `$rename`, `$currentDate`, `$setOnInsert`. Details that matter: `$inc` creates the field if missing (starting from the delta) and errors on a non-numeric existing value; `$mul` on a missing field sets it to **zero** of the operand's type, not to the operand; 🎯 `$min`/`$max` compare using the **BSON type order from §1.2**, so `$max` against a string will happily replace a number with the string because String > Number; `$rename` is a no-op when the source is absent, and cannot move a field into or out of an array; `$currentDate: { updatedAt: true }` writes a Date while `{ lastOpTime: { $type: "timestamp" } }` writes the replication Timestamp type.

**Array update operators.**

```javascript
// Bounded "recent activity" list: push, sort by time desc, keep newest 20 — atomically.
db.userProfiles.updateOne(
  { _id: "user_8837" },
  { $push: { recentOrders: {
      $each: [{ orderId: "ord_71", placedAt: new Date(), total: Decimal128("84.00") }],
      $sort:  { placedAt: -1 },
      $slice: 20 } } });
```

`$slice` inside `$push` requires `$each` (even for a single element), positive keeps the first N, negative keeps the last N, and `$sort` is applied before `$slice`. 🎯 This one operator is the canonical way to keep an embedded array bounded, and it is the difference between a document model that survives and one that hits 16 MB. `$addToSet` is set-union with full BSON equality (so `{a:1,b:2}` and `{b:2,a:1}` are *different* members — field order again). `$pull` removes by query, `$pullAll` by exact value list, `$pop: 1`/`-1` removes last/first.

Targeting a specific element has three mechanisms, and picking the wrong one is a common production bug:

```javascript
// 1) positional $ — first element matched BY THE QUERY. Query must include the array.
db.orders.updateOne({ _id: id, "lineItems.sku": "SKU-4419" },
                    { $set: { "lineItems.$.status": "shipped" } });

// 2) all-positional $[] (3.6+) — every element
db.orders.updateOne({ _id: id }, { $mul: { "lineItems.$[].unitPrice": 1.08 } });

// 3) filtered positional $[<id>] + arrayFilters (3.6+) — every element matching a predicate,
//    and the ONLY way to reach into nested arrays
db.orders.updateOne(
  { _id: id },
  { $set: { "lineItems.$[item].fulfillments.$[f].status": "delivered" } },
  { arrayFilters: [ { "item.sku": "SKU-4419" }, { "f.carrier": "dhl", "f.status": "in_transit" } ] });
```

⚠️ `$` updates exactly one element even if ten match — use `$[<id>]` with `arrayFilters` when you mean "all matching". Every identifier declared in `arrayFilters` must be used in the update document and vice versa, or the server rejects the command.

**`updateOne` vs `replaceOne`.** `replaceOne` swaps the entire document (preserving `_id`); any field the caller didn't know about — a `schemaVersion`, an `updatedAt` set by another service, a lock token — is deleted. 🔴 The single most common data-loss bug in MongoDB applications is an ORM that reads a document, mutates it in memory, and writes it back with `replaceOne`, silently reverting every concurrent change in between. Use targeted `$set`.

**Upserts and their race.** `updateOne(filter, update, {upsert: true})` inserts when nothing matched, deriving the new document from the *equality* clauses of the filter plus the update's `$set`/`$setOnInsert`. Two concurrent upserts can both fail to match and both attempt an insert. 🎯 **Without a unique index on the filter fields you get two documents; with one you get a duplicate-key error that the server retries once internally, converging to a single document.** So: an upsert without a unique index covering its filter is a correctness bug, not a performance one. `$setOnInsert` applies only on the insert path — use it for `createdAt`.

```javascript
db.dailyRollups.createIndex({ tenantId: 1, day: 1 }, { unique: true });
db.dailyRollups.updateOne(
  { tenantId: "acme", day: "2026-07-27" },
  { $inc: { pageViews: 1 }, $setOnInsert: { createdAt: new Date() } },
  { upsert: true });
```

**`findOneAndUpdate`** is the atomic read-modify-write primitive: it matches, applies, and returns the document either before or after the change, all under the single-document write lock. This is how you build counters, job queues, and optimistic locks without transactions. In the Node driver 6.x it returns the document directly (pass `includeResultMetadata: true` for the old wrapper shape).

```javascript
const job = await db.collection('jobs').findOneAndUpdate(
  { status: 'queued', runAfter: { $lte: new Date() } },
  { $set: { status: 'running', leasedBy: workerId, leaseExpiresAt: new Date(Date.now() + 60000) },
    $inc: { attempts: 1 } },
  { sort: { priority: -1, runAfter: 1 }, returnDocument: 'after' });
```

**Deletes.** `deleteMany` is atomic *per document*, not as a whole: it yields its locks periodically, so other operations interleave and a concurrent reader can see a half-deleted set. 🔴 `deleteMany({})` on a 500M-document collection generates 500M oplog entries, will blow out your oplog window, and will stall secondaries for hours. Use `drop()` (one oplog entry) or delete in bounded batches with a sleep between them.

**`bulkWrite`** mixes insert/update/replace/delete in one call with `ordered` semantics, and is the difference between 10,000 round trips and 1. 📐 A round trip on a cloud VPC is ~0.5–1 ms; 10,000 sequential `updateOne` calls is 5–10 seconds of pure latency, versus ~150 ms for the same work batched. MongoDB 8.0 added a proper server-side `bulkWrite` **command** (run against `admin`, exposed as `client.bulkWrite()` in drivers) that can span **multiple collections and databases in a single request** — before 8.0, `bulkWrite` was per-collection.

```python
from pymongo import UpdateOne, InsertOne
ops = [UpdateOne({"_id": r["sku"]}, {"$set": {"price": r["price"]},
                                     "$currentDate": {"updatedAt": True}}, upsert=True)
       for r in price_feed]
res = catalog.bulk_write(ops, ordered=False)
print(res.matched_count, res.modified_count, res.upserted_count)
```

⚠️ `modifiedCount` can be less than `matchedCount`: an update that sets a field to the value it already has matches but does not modify, and the server does not write an oplog entry for it. Idempotent retry logic that asserts `modifiedCount === 1` will fire spuriously.

Finally, counting. `countDocuments(filter)` runs a real `$group` scan and is 🔴 O(n) — `countDocuments({})` on 200M documents reads 200M index entries. `estimatedDocumentCount()` reads collection metadata in O(1) but can be wrong after an unclean shutdown and counts orphaned documents on a sharded cluster. The legacy `count()` is deprecated. Know which one you called.

### 1.6 Cursors

`find()` does not return documents; it returns a cursor. 📐 The initial reply carries **101 documents or ~1 MB, whichever comes first**; each subsequent `getMore` returns up to **16 MB**. `batchSize` overrides both, and is a real tuning knob: for a 200-byte document, the default first batch is 20 KB and you will make thousands of `getMore` round trips over a large scan; `batchSize(5000)` cuts that by 50×. Going too large hurts too — the server materializes the whole batch before replying, so a huge `batchSize` on large documents increases time-to-first-byte and server memory.

📐 An idle cursor is killed after **10 minutes** (`cursorTimeoutMillis` = 600000) by the cursor reaper. `noCursorTimeout` disables that — and is a footgun, because ⚠️ a leaked no-timeout cursor pins a WiredTiger snapshot, which prevents reclamation of the history store and grows your disk without bound. Since 3.6 cursors are bound to a **logical session**, and sessions expire after 📐 **30 minutes** of no refresh (`localLogicalSessionTimeoutMinutes`), with drivers refreshing every 5 minutes for live sessions. So even a `noCursorTimeout` cursor dies 30 minutes after its client process disappears — which is a safety net, not a design. Always close cursors explicitly; every driver's idiomatic iteration (`for await` in Node, `with` / context manager in Python, try-with-resources in Java) does it for you.

```javascript
const cursor = db.collection('events').find({ tenantId }).batchSize(2000);
try { for await (const doc of cursor) { await handle(doc); } }
finally { await cursor.close(); }
```

**Sort memory.** A sort that cannot be satisfied by an index is a *blocking* sort: the server buffers matching documents and sorts them. 📐 The in-memory limit is **100 MB** (`internalQueryMaxBlockingSortMemoryUsageBytes` = 104,857,600); exceeding it fails with `QueryExceededMemoryLimitNoDiskUseAllowed` unless you pass `allowDiskUse` (available on `find` since 4.4; aggregation spills to disk by default since 6.0's `allowDiskUseByDefault: true`). 🎯 `sort()` **with** `limit()` is fundamentally different: the planner uses a bounded top-K heap, so only K documents are held and the 100 MB limit applies to K, not to the match set. `sort({createdAt:-1}).limit(20)` over 10M matches is fine; the same sort without a limit is not. Also note the ordering of operations — `skip` is applied server-side after the sort, so deep pagination re-sorts and re-skips every page (use range pagination on an indexed key instead; see section 3).

**Tailable cursors** (`tailable`, plus `awaitData`) stay open on a capped collection and block for new data instead of returning exhausted. They are the pre-3.6 mechanism; **change streams** replaced them for every real use and are resumable across failover (section 5).

### 1.7 Connecting: URIs, drivers, and the connection pool

```
mongodb://user:pass@shard-a-1:27017,shard-a-2:27017,shard-a-3:27017/appdb
  ?replicaSet=rs0&readPreference=secondaryPreferred&maxStalenessSeconds=90
  &w=majority&retryWrites=true&maxPoolSize=50&appName=checkout-svc
```

`mongodb+srv://` replaces the host list with one DNS name: the driver resolves `_mongodb._tcp.<host>` SRV records to get hosts and ports, and reads an optional TXT record for a *restricted* set of options (`authSource`, `replicaSet`, `loadBalanced` only). 🎯 SRV also flips two defaults: `tls=true` and `directConnection=false`. This is how Atlas can add or replace nodes without you redeploying — and also why a broken DNS resolver in a container looks like "MongoDB is down".

| Option | Default | Why it matters |
|---|---|---|
| `appName` | none | 🎯 Shows up in `currentOp`, the slow-query log, and Atlas profiler. Set it. It is the difference between "some client is hammering us" and "checkout-svc v2.3 is hammering us". |
| `maxPoolSize` | 100 | Per *server*, per client. 8 app pods × 100 × 3 nodes = 2400 potential connections; each costs ~1 MB of server RAM plus a thread in the default net stack. |
| `minPoolSize` | 0 | Set it to your steady-state concurrency to avoid connect storms after an idle period. |
| `serverSelectionTimeoutMS` | 30000 | How long an operation waits for a suitable server before throwing. 30 s is far too long for a user-facing request; 3000–5000 is usually right. |
| `connectTimeoutMS` | 10000 | TCP + TLS handshake budget. |
| `retryWrites` | true (4.2+) | Exactly-once retry of a single-document write across a failover, using the session's transaction number. Requires a replica set. |
| `retryReads` | true | Same for reads. |
| `w` | `majority` (5.0+) | Server-default write concern became `majority` in 5.0; it is `1` only when arbiters make majority unachievable. |
| `readPreference` | `primary` | See section 5 before changing this. |
| `maxIdleTimeMS` | 0 (never) | Set it behind NAT gateways / load balancers that silently drop idle TCP. |
| `compressors` | none | `zstd` typically cuts wire bytes 4–8× on document-heavy workloads for a few % CPU. |
| `timeoutMS` | unset | The modern **client-side operation timeout (CSOT)**: one budget covering server selection, checkout, and execution. Prefer it over tuning five different timeouts. |

**What the driver does at startup.** It parses the URI into a *seed list*, builds a topology object, and starts one **monitor connection per known server** issuing `hello` (renamed from `isMaster` in 5.0, backported to 4.4.2) every 📐 **10 s** (`heartbeatFrequencyMS`), or continuously via awaitable/streaming `hello` against 4.4+ servers, which detects a primary change in milliseconds instead of seconds. Each response tells the driver the server's type, its round-trip time, and the full member list — so the seed list only needs to reach *one* live member. `connect()` in most drivers does **not** block on discovery; the first operation blocks on *server selection*, which filters servers by read/write suitability and then by a latency window of 📐 **15 ms** (`localThresholdMS`) above the fastest eligible server, choosing between two random survivors by least in-flight operations.

**The pool.** One pool per server, connections checked out per operation and returned immediately after (not held for the life of a cursor — a `getMore` checks a connection back out). 📐 Only **2** connections may be established concurrently per pool (`maxConnecting`), deliberately, to prevent a thundering herd of TLS+SCRAM handshakes after a blip.

🔴 **The mistake: creating a `MongoClient` per request.** Each new client redoes DNS/SRV resolution, TCP, TLS, and SCRAM authentication. SCRAM-SHA-256 runs PBKDF2 with 15,000 iterations *on the server* — a few thousand connections per second of authentication will saturate server CPU on its own, before a single query runs. Plus you pay a full server-selection window on the first operation. The `MongoClient` is a long-lived, thread-safe, connection-pooling object: create exactly one per process and share it. In Lambda/Cloud Functions, hoist it outside the handler so it survives warm invocations, and set `maxPoolSize` low (1–5) because each concurrent invocation is its own container.

**How to debug connection problems.** `db.serverStatus().connections` gives `current`, `available`, `totalCreated` and (4.4+) `active`; a `totalCreated` that climbs by thousands per minute is a client-per-request bug. `db.currentOp()` shows `appName`, `client`, and `effectiveUsers` per operation. Enable driver CMAP/SDAM event logging (`MONGODB_LOG_ALL=debug` in Node, `logging` in PyMongo) when you need to see checkout waits.

### 1.8 Deployment topologies, and the "compatible" imposters

**Standalone `mongod`.** No oplog, therefore no replication, no failover, no change streams, no multi-document transactions, and no `w: majority`. It exists for local development and for `mongod --repair`. ⚠️ Never in production, and note that a single-node *replica set* (`rs.initiate()` on one member) gives you transactions and change streams locally — that is what your dev environment should be.

**Replica set.** One primary, N secondaries, asynchronous oplog replication, automatic election on failure. The practical minimum is three voting members with data; a PSA (primary-secondary-arbiter) set is a trap because losing the secondary makes `w: majority` unachievable while writes keep being accepted at `w: 1`. Everything about elections, read concerns, and causal consistency is section 5.

**Sharded cluster.** `mongos` routers (stateless), a config server replica set (CSRS) holding the routing table, and N shards each a replica set. You shard a *collection*, not a database, and the shard key choice is irreversible in spirit even though 5.0 added `reshardCollection`. Section 6.

**Atlas vs self-managed.** Atlas is the same `mongod` with managed ops plus features that exist *only* there: Atlas Search and Vector Search (Lucene indexes co-located with the data), Online Archive, Data Federation, Triggers, Charts, Queryable Encryption's managed KMS integration, and auto-scaling. 🎯 If your design depends on `$search` or `$vectorSearch`, you have chosen Atlas — those stages do not exist in the community or enterprise server. Self-managed gives you full control of the storage stack and no per-GB egress, and is genuinely fine at small scale; the crossover is usually the first 3am failover you have to handle yourself.

**"MongoDB-compatible" APIs.** Amazon DocumentDB and Azure Cosmos DB's Mongo API implement the wire protocol and a subset of commands over an entirely different engine. The compatibility is real for `insertOne`/`find`/`updateOne` and evaporates as soon as you touch anything structural. Concretely, the things that break: the **query planner is not MongoDB's**, so `explain()` output has a different shape, plan-cache introspection (`$planCacheStats`) doesn't exist, and index selection differs — every performance tuning technique in section 3 has to be relearned; **aggregation coverage is a moving subset**, with `$lookup` variants, `$graphLookup`, `$facet`, and expression operators missing or partially implemented depending on version; **change streams** exist with different retention and resume-token semantics; **no time-series or clustered collections**; **no Atlas Search / Vector Search / Queryable Encryption**; and on Cosmos's RU-based tier the cost model is request units with a 20 GB logical-partition ceiling, which is a fundamentally different capacity-planning exercise (Cosmos's newer vCore tier is much closer to real MongoDB). ⚠️ Benchmark and integration-test against the actual target — "MongoDB 5.0 compatible" is an API claim, not a behavior claim.

### 1.9 mongosh: the handful of commands you will actually use

`mongosh` (Node-based) replaced the legacy `mongo` shell, which was **removed in 6.0**. It auto-awaits promises, supports real ES2020 syntax, `--eval`, `--file`, and `EJSON` for lossless type round-tripping.

```javascript
db.stats(1024*1024)                  // dataSize/storageSize/indexSize in MB, objects, collections
db.orders.stats()                    // helper over $collStats
// The five fields to look at:
//   size            uncompressed BSON bytes  (what your app "sees")
//   storageSize     compressed bytes on disk (what you pay for)
//   avgObjSize      size/count  — sanity-check against your model
//   totalIndexSize  must fit in WiredTiger cache or reads go to disk
//   freeStorageSize reclaimable by compact (4.4+)
db.orders.aggregate([{ $collStats: { storageStats: {} } }])   // preferred in 6.2+

db.currentOp({ secs_running: { $gt: 3 }, op: { $ne: "none" } })
// look at: secs_running, planSummary (COLLSCAN = bad), waitingForLock,
//          appName, ns, command, numYields, opid  -> db.killOp(opid)

db.serverStatus().wiredTiger.cache          // "bytes currently in the cache", "pages read into cache"
db.serverStatus().opcounters                // query/insert/update/delete/command per second
db.serverStatus().connections               // current/available/totalCreated
db.serverStatus().metrics.cursor.open       // total/noTimeout  -> leak detection
db.hostInfo()                               // cores, memSizeMB, numa, kernel — verify what you're really on
db.orders.getIndexes(); db.orders.totalIndexSize()
db.setProfilingLevel(1, { slowms: 100 })    // then read db.system.profile
rs.status(); rs.printSecondaryReplicationInfo(); sh.status()
```

🎯 The two you will type most at 3am are `db.currentOp()` — read `secs_running`, `planSummary`, and `waitingForLock`, then `db.killOp()` the offender — and `db.<coll>.find(...).explain("executionStats")`, whose `totalKeysExamined` vs `totalDocsExamined` vs `nReturned` ratio tells you in one line whether the index is doing its job (section 3). Set `appName` in every connection string so `currentOp` tells you *which service* is at fault, not just that something is.


---

## 2. Schema Design & Data Modelling Patterns

### 2.1 The doctrine

Relational modelling starts from the data and derives the queries. Document modelling starts from the queries and derives the data. That is the whole discipline in one sentence, and everything below is elaboration.

Three laws follow from it:

1. **Data that is accessed together should be stored together.** A read that touches one document touches one B-tree leaf and one record. A read that touches five collections touches five index traversals, five record fetches, and — if the collections are sharded differently — five network round trips.
2. **Single-document writes are atomic, always, without a transaction.** This includes updates to deeply nested subdocuments and array elements. 🎯 This is not a footnote; it is the *primary design lever*. Every time you decide to embed, you are choosing to make a set of facts transactionally consistent for free.
3. **There is no schema in the server, so there is a schema in your code.** The question is only whether it is written down.

MongoDB has had multi-document ACID transactions since 4.0 (replica sets) and 4.2 (sharded clusters). They work and they are correct. They are also a *tax*: they pin a snapshot, hold locks, and default to a 60-second lifetime (`transactionLifetimeLimitSeconds`) 📐. If your schema needs a transaction on the hot path for an ordinary business operation, you usually modelled it wrong. Transactions are for the 5% — the money movement, the two-phase state machine — not the 95%.

#### The same domain, both ways

An e-commerce order. Third normal form:

```sql
orders(order_id PK, customer_id FK, placed_at, status, currency)
order_lines(order_id FK, line_no, sku FK, qty, unit_price_minor)
products(sku PK, title, brand_id FK)
addresses(address_id PK, customer_id FK, line1, city, postcode, country)
order_shipments(order_id FK, address_id FK, carrier, tracking_no)
```

Rendering an order confirmation page is a 5-table join. Every one of those joins exists because the relational model forbids repeating groups, not because your application wanted it.

The document version:

```javascript
{
  _id: ObjectId("664f1c2a8b4e2f0011a3c9d1"),
  orderNumber: "GB-2026-0084412",
  customerId: ObjectId("65a0..."),          // reference: customers live independently
  placedAt: ISODate("2026-07-14T09:31:02.117Z"),
  status: "AWAITING_DISPATCH",
  currency: "GBP",
  totals: { goodsMinor: 8497, shippingMinor: 399, taxMinor: 1779, grandMinor: 10675 },
  lines: [                                   // embedded: never read without the order
    { lineNo: 1, sku: "BOSCH-PSB-1800",
      titleSnapshot: "Bosch PSB 1800 LI-2 Cordless Drill",   // extended reference
      qty: 1, unitPriceMinor: 6999, taxRateBps: 2000 },
    { lineNo: 2, sku: "BOSCH-BIT-SET-32",
      titleSnapshot: "Bosch 32-piece Screwdriver Bit Set",
      qty: 2, unitPriceMinor: 749, taxRateBps: 2000 }
  ],
  shipTo: {                                  // embedded COPY, not a reference
    line1: "14 Ravensworth Terrace", city: "Newcastle upon Tyne",
    postcode: "NE4 6AA", country: "GB"
  },
  shipment: { carrier: "DPD", trackingNumber: "15024118893321", dispatchedAt: null }
}
```

One `findOne({orderNumber: "GB-2026-0084412"})`. One index seek, one document fetch, no joins, and the whole thing mutates atomically.

🎯 Note what the embedded `shipTo` really is: **a point-in-time copy, deliberately denormalised, because the invoice must not change when the customer edits their address book.** Half of "denormalisation" in document modelling is not a performance trick at all — it is capturing a fact as of a moment. Interviewers love candidates who spot this. Say "temporal snapshot", not "denormalisation for speed".

📐 Numbers to hold: max BSON document size **16 MB**; max nesting depth **100 levels**; `_id` is mandatory, immutable, and always uniquely indexed; since MongoDB **4.2** there is no index key length limit on WiredTiger (the old 1024-byte cap is gone); since **5.0** field names may contain `.` and `$`, but querying them requires `$getField`/`$setField`, so don't.

---

### 2.2 Embed or reference: the decision framework

Six questions, in priority order. The first "no" wins.

| # | Question | Embed if… | Reference if… |
|---|---|---|---|
| 1 | **Cardinality** | one-to-one, or one-to-few (< ~100, hard-bounded) | one-to-many (hundreds–thousands) or one-to-squillions |
| 2 | **Is growth bounded?** | the array cannot grow without limit | the child set grows with time/usage forever |
| 3 | **Access together?** | the child is never read without the parent | the child is queried, paged, or sorted on its own |
| 4 | **Update independence** | children change only when the parent does | children change at a different rate/by different actors |
| 5 | **Duplication cost** | the copy is a snapshot, or repair is cheap | the fact is authoritative and must stay current |
| 6 | **Access control / lifecycle** | same permissions, same retention | different readers, different TTL, different GDPR erasure unit |

Cardinality classes, the way MongoDB practitioners actually talk:

| Class | Example | Model |
|---|---|---|
| one-to-few (≤ ~100, bounded) | user → postal addresses; order → lines | embed array |
| one-to-many (100 – ~10⁴, bounded-ish) | product → reviews; post → comments | reference from child, or Subset pattern |
| one-to-squillions (unbounded) | sensor → readings; user → followers | reference from child, plus Bucket / Computed |

⚠️ The failure mode of a bad embed is not "slow" — it is a **cliff**. Everything is fine at 200 array elements and catastrophic at 200,000: the document straddles multiple WiredTiger pages, every `$push` rewrites the entire record on eviction, the working set explodes, and one day a write fails with `BSONObjectTooLarge` at 16 MB and your ingest pipeline stops. Arrays that grow with time are the single most common production incident in MongoDB schema design.

#### Worked example A — blog post + comments

10,000 posts, mean 40 comments, p99 3,000 comments (a viral post). Comment ≈ 320 bytes. Mean embedded doc ≈ 4 KB + body; p99 ≈ 960 KB.

Wrong: embed everything. The p99 documents wreck the cache and every new comment rewrites ~1 MB.
Right: **Subset pattern** — embed the latest 10 comments for first paint, keep all comments in their own collection.

```javascript
// posts
{ _id: ObjectId("..."), slug: "wiredtiger-eviction-explained",
  title: "...", body: "...", commentCount: 4127,
  recentComments: [ { _id: ObjectId("..."), author: "hjenkins",
                      body: "...", createdAt: ISODate("...") } ] }  // capped at 10

// comments  — index: { postId: 1, createdAt: -1 }
{ _id: ObjectId("..."), postId: ObjectId("..."), author: "hjenkins",
  body: "...", createdAt: ISODate("...") }
```

Keeping the subset bounded is a single atomic update — no read-modify-write, no transaction:

```javascript
db.posts.updateOne(
  { _id: postId },
  { $push: { recentComments: { $each: [comment], $position: 0, $slice: 10 } },
    $inc:  { commentCount: 1 } }
);
```

🎯 `$push` with `$each` + `$slice` (and optionally `$sort`) is the canonical bounded-array idiom. Negative `$slice` keeps the tail, positive keeps the head. Memorise it; it is the difference between the Subset pattern and an unbounded-array outage.

#### Worked example B — orders + line items

Bounded (a cart with 400 lines is a fraud case, not a use case), always read together, must be atomic with `totals`. **Embed, unconditionally** — the textbook one-to-few.

#### Worked example C — users + follows (many-to-many, squillions)

Never embed a follower list. A celebrity has 40 M followers; at 12 bytes per ObjectId that is 480 MB, thirty times the document limit. Model the edge as a first-class document:

```javascript
// follows — the edge collection
{ _id: ObjectId("..."), followerId: ObjectId("..."), followeeId: ObjectId("..."),
  createdAt: ISODate("...") }
// indexes:
//   { followerId: 1, createdAt: -1 }  -> "who do I follow", paged
//   { followeeId: 1, createdAt: -1 }  -> "who follows X", paged
//   { followerId: 1, followeeId: 1 }  unique -> idempotent follow
db.users.updateOne({ _id: followeeId }, { $inc: { followerCount: 1 } });  // Computed pattern
```

⚠️ The follow-up question is fan-out on write (push the post into every follower's timeline) versus fan-out on read. Fan-out-on-write for a 40 M-follower account is 40 M writes triggered by one HTTP request. 🔴 The industry answer is hybrid: fan-out-on-write below a threshold (say 10,000 followers), fan-out-on-read above it, merged at query time. Schema consequence: your `users` document needs a `fanoutMode` field, because the read path must know which strategy produced the timeline.

#### Worked example D — IoT readings

50,000 sensors × 1 reading / 10 s = 432 M documents/day. One document per reading is ~120 bytes of payload carrying ~60 bytes of `_id`, index entry, and field-name overhead. Use the **Bucket pattern** or, from MongoDB 5.0, a **time-series collection** (which is the bucket pattern implemented in the storage layer — see 2.4).

#### Worked example E — chat messages

Unbounded per conversation, but always read as "the last N in room R, then page backwards". Reference (one document per message, index `{roomId: 1, sentAt: -1}`), plus embedded denormalised `senderName`/`senderAvatarUrl` snapshots so rendering a room needs no `$lookup`, plus a Computed `lastMessage` on the room document so the inbox list is a single collection scan of rooms.

---

### 2.3 Referencing mechanics

A reference is just a field holding another document's `_id`. There is no foreign key, no `ON DELETE CASCADE`, no server-side integrity check. **DBRef** (`{ $ref: "products", $id: ObjectId("..."), $db: "shop" }`) is effectively dead: ~30 extra bytes per reference, most drivers no longer auto-resolve it, and it buys exactly one thing — the collection name travelling with the id — which you already know statically. ⚠️ Use it only when one field genuinely points into *different* collections per document, and even then prefer your own `{ refCollection: "products", refId: ObjectId("...") }` so it is queryable.

Referential integrity is your job. Three viable strategies:

| Strategy | Mechanism | Consistency | Cost |
|---|---|---|---|
| Transactional cascade | `session.withTransaction()` deleting parent + children | strong | latency, 60 s limit, write conflicts |
| Change-stream reconciler | watch deletes, clean up asynchronously | eventual (ms–s) | a service to run and monitor |
| Tombstone + lazy repair | mark parent deleted, filter dangling refs on read, sweep later | eventual (minutes) | read-path complexity, cheapest |

```javascript
// Change-stream cascade: cheap, resumable, no transaction on the hot path.
const stream = db.collection('brands').watch(
  [ { $match: { operationType: 'delete' } } ],
  { resumeAfter: savedToken, fullDocumentBeforeChange: 'required' } );  // pre-images: 6.0+
for await (const change of stream) {
  await db.collection('products').updateMany(
    { brandId: change.documentKey._id },
    { $set: { brandId: null, brandStatus: 'ORPHANED' } } );
  await saveToken(change._id);   // persist the resume token in the SAME write, ideally
}
```

📐 Change streams require a replica set (or sharded cluster) and are bounded by the oplog window — if your consumer is down longer than the oplog retains, the resume token becomes invalid and you get `ChangeStreamHistoryLost`. Pre- and post-images (`fullDocumentBeforeChange`) require MongoDB 6.0+ and `changeStreamPreAndPostImages: {enabled: true}` on the collection, which costs extra storage. ⚠️ Never point a cascade reconciler at a collection without also having a periodic full sweep — a lost resume token means silently orphaned data.

`$lookup` is a real left outer join and it is fine in moderation. Two rules: (a) the foreign field must be indexed, and (b) check `explain()` for the join `strategy` — you want `IndexedLoopJoin`; `NestedLoopJoin` means you forgot the index and are scanning the foreign collection **per input document**. 🔴 From 5.1 `$lookup` may target a sharded collection, but `$graphLookup`'s `from` collection still cannot be sharded. 🎯 The interview line: "$lookup is legal, but a schema that needs `$lookup` on the read hot path is a schema that hasn't finished being designed."

---

### 2.4 The pattern catalogue

**Attribute** — when documents have many similar, sparse, individually-queryable fields (product specs, lab measurements), you cannot index 300 optional field names. Pivot them into an array of key/value subdocuments and index once.

```javascript
// before: { screenSizeIn: 15.6, weightKg: 1.8, batteryWh: 70, ... 300 more }
// after:
{ sku: "TP-X1C-G11",
  specs: [ { k: "screenSizeIn", v: 15.6, u: "in" },
           { k: "weightKg",     v: 1.8,  u: "kg" },
           { k: "batteryWh",    v: 70,   u: "Wh" } ] }
db.products.createIndex({ "specs.k": 1, "specs.v": 1 });
db.products.find({ specs: { $elemMatch: { k: "weightKg", v: { $lte: 2.0 } } } });
```

Cost: one multikey index entry per array element (a 300-spec product creates 300 index keys), loss of type safety, and `$elemMatch` becomes mandatory. ⚠️ Without `$elemMatch`, `{"specs.k": "weightKg", "specs.v": {$lte: 2.0}}` matches a document where *different* array elements satisfy each clause — the classic cross-element bug.

**Bucket** — collapse many small documents into one document holding an array of measurements. Amortises `_id`, index entries, and per-document overhead, typically 5–10× on storage and far more on index size.

```javascript
{ sensorId: "TH-0142", bucketStart: ISODate("2026-07-27T09:00:00Z"),
  count: 360, sumC: 8021.4, minC: 20.1, maxC: 24.9,
  readings: [ { t: ISODate("2026-07-27T09:00:03Z"), c: 22.3, rh: 41 } ] }
db.readings.updateOne(
  { sensorId, bucketStart, count: { $lt: 360 } },        // 🎯 the guard that bounds the bucket
  { $push: { readings: r }, $inc: { count: 1, sumC: r.c },
    $min: { minC: r.c }, $max: { maxC: r.c },
    $setOnInsert: { sensorId, bucketStart } },
  { upsert: true } );
```

The `count: {$lt: 360}` predicate plus `upsert` is what makes the bucket self-rolling and race-free: if the bucket is full, the update matches nothing and inserts a new one. 📐 Target buckets of a few hundred KB, never megabytes — the whole bucket is rewritten on eviction.

From **5.0**, prefer a native time-series collection unless you need something it forbids:

```javascript
db.createCollection("readings", {
  timeseries: { timeField: "ts", metaField: "sensor", granularity: "seconds" },
  expireAfterSeconds: 7776000   // 90-day TTL, enforced by dropping whole buckets
});
```

It buckets and column-compresses internally, often 3–10× smaller than hand-rolled buckets, and TTL expiry drops entire buckets rather than deleting documents. Version reality: secondary indexes on measurement fields arrived in **6.0**; sharded time-series in **5.1**; custom `bucketMaxSpanSeconds`/`bucketRoundingSeconds` in **6.3**; **8.0** added block-based query processing that materially speeds up time-series aggregations. ⚠️ The internal `system.buckets.*` representation is not a public API and has changed across 6.x/8.x — never query or migrate it directly.

**Outlier** — 99.9% of documents fit the embed, 0.1% do not (the celebrity, the bulk order, the viral post). Do not model for the outlier; flag it: `{ _id, title, topComments: [ /* ≤50 */ ], hasOverflow: true }`, with the remainder in a `comment_overflow` collection read only when `hasOverflow` is true. 🎯 This is the pattern that keeps the fast path fast — the read code branches once on a boolean instead of every document paying for the worst case.

**Computed / precomputed aggregate** — store the answer, not the ingredients. Counters (`followerCount`, `commentCount`), rollups (daily revenue), and derived rankings. Maintain with `$inc` on write, or rebuild with an on-demand materialized view:

```javascript
db.orders.aggregate([
  { $match: { placedAt: { $gte: since } } },
  { $group: { _id: { d: { $dateTrunc: { date: "$placedAt", unit: "day" } },
                     currency: "$currency" },
              revenueMinor: { $sum: "$totals.grandMinor" }, orders: { $sum: 1 } } },
  { $merge: { into: "revenue_daily", on: "_id", whenMatched: "replace" } }   // 4.2+
]);
```

🔴 Cost: a hot counter is a single document under write contention. WiredTiger uses document-level concurrency control, so concurrent `$inc`s on the same `_id` produce write conflicts and internal retries. Watch `db.serverStatus().metrics.operation.writeConflicts`. If it climbs, shard the counter across N sub-documents (`counterShard: hash(uuid) % 16`) and sum on read.

**Subset** — covered in 2.2. Keep the hot 5% in the parent so the working set fits RAM.

**Extended reference** — copy the two or three fields of the referenced document that you actually render, alongside the id. `titleSnapshot` in the order example. Choose fields that are stable (a product title) or that you *want* frozen (a price at time of sale). ⚠️ Every extended reference needs a documented repair path: which field is authoritative, and what job fixes drift. "Denormalise with no repair path" is an anti-pattern, not a pattern.

**Approximation** — for values where exactness is worthless: page views, "trending" scores, likes above 10,000. Increment by 10 with probability 1/10, or write only when the value changes by >1%. Turns 1,000 writes/s into 100. 🎯 The right question in review is "who is harmed if this number is 3% wrong?" — usually nobody, and you just bought an order of magnitude.

**Polymorphic** — different shapes in one collection, distinguished by a discriminator field. Every payment method in `payment_methods`, every vehicle in `vehicles`.

```javascript
{ _id: ..., ownerId: ..., kind: "CARD",  brand: "visa", last4: "4242", expMonth: 11, expYear: 2029 }
{ _id: ..., ownerId: ..., kind: "SEPA",  iban_last4: "8891", mandateRef: "MND-77120" }
db.payment_methods.createIndex({ ownerId: 1, kind: 1, createdAt: -1 });
```

Rule: **fields with the same name must have the same meaning and type across all variants.** Shared fields go at the top level; variant-specific fields go under a nested `details` object if the names collide semantically.

**Single-collection design** — the aggressive form of polymorphic. All entities of one aggregate live in one collection with a type discriminator and a sort key, so one indexed range query returns a whole object graph:

```javascript
{ _id: "ORD#0084412",              docType: "ORDER",    sk: "A#ORDER" }
{ _id: "ORD#0084412#L1",  orderId: "ORD#0084412", docType: "LINE", sk: "B#LINE#001" }
{ _id: "ORD#0084412#SH1", orderId: "ORD#0084412", docType: "SHIPMENT", sk: "C#SHIP#001" }
db.order_graph.createIndex({ orderId: 1, sk: 1 });
db.order_graph.find({ orderId: "ORD#0084412" }).sort({ sk: 1 });   // whole order, one seek
```

🎯 Reach for this when children are individually mutable and individually queryable but almost always fetched with the parent — it gives you join-free graph reads without the 16 MB ceiling. Cost: no per-type validators, no per-type TTL, and application code that must switch on `docType` everywhere. Do not use it as a default; it is a DynamoDB idiom and MongoDB rarely needs it.

**Schema versioning** — every document carries `schemaVersion`. Non-negotiable for any collection that will outlive one release. See 2.7.

**Document versioning / audit** — keep the current document in the main collection and append immutable prior versions to a shadow collection: `contracts { _id, revision: 7, ... }` alongside `contracts_history { _id: {contractId, revision}, validFrom, validTo, snapshot, changedBy }`. Guard updates with the revision and you get optimistic concurrency for free — if `matchedCount === 0`, somebody else won:

```javascript
db.contracts.updateOne({ _id: id, revision: 7 }, { $set: {...}, $inc: { revision: 1 } });
```

**Archive / tiering** — hot data in the working collection, cold data moved out. A TTL index plus a nightly `$merge` into `orders_archive`; or a clustered collection (5.3+, `clusteredIndex` on `_id`) for append-only archives where `_id` encodes time and range scans dominate; or Atlas Online Archive (**Atlas-only**, tiers to object storage, queryable read-only through a federated endpoint with much higher latency). 📐 TTL deletion is driven by a background task that runs **every 60 seconds** and deletes in batches — it is not real-time, and a large backlog will lag for hours.

---

### 2.5 Trees and hierarchies

Five encodings. Pick by which query dominates, not by elegance.

| Encoding | Document | Direct children | All descendants | All ancestors | Move a subtree | Notes |
|---|---|---|---|---|---|---|
| Parent reference | `{_id, parentId}` | 1 indexed query | `$graphLookup` or N queries | `$graphLookup` | 1 write | simplest; best writes |
| Child references | `{_id, childIds: []}` | 1 query (`$in`) | recursive | query `childIds: X` | 2 writes | good for DAGs/menus |
| Array of ancestors | `{_id, parentId, ancestors: [...]}` | 1 query on `parentId` | 1 indexed query `{ancestors: X}` | already in the doc | rewrite whole subtree | 🎯 best all-round |
| Materialized path | `{_id, path: "/gb/ne/ncl"}` | regex + depth | anchored `^/gb/ne/` regex (uses index) | parse client-side | rewrite whole subtree | path is human-readable |
| Nested sets | `{_id, lft, rgt}` | awkward | range query `lft>a, rgt<b` | range query | renumber ~half the tree | ⚠️ unusable under concurrent writes |

```javascript
// Array of ancestors — the default choice for org charts, category trees, comment threads
{ _id: "ncl", name: "Newcastle", parentId: "ne", ancestors: ["gb", "ne"] }
db.locations.createIndex({ ancestors: 1 });
db.locations.find({ ancestors: "gb" });        // every descendant of GB, one indexed scan
db.locations.find({ parentId: "ne" });         // direct children
```

📐 `$graphLookup` (3.4+) has a **100 MB** memory limit per stage that `allowDiskUse` does *not* lift, cannot target a sharded `from` collection, and needs `maxDepth` to stay bounded. ⚠️ If your tree is deeper than ~10 levels or wider than ~10⁵ nodes, precompute `ancestors` and never traverse at query time.

Materialized paths with anchored regexes are fast only when the regex is left-anchored and case-sensitive (`/^\/gb\/ne\//`) — that is the one regex form that can use an index prefix. Anything else is a collection scan.

---

### 2.6 Anti-patterns and the symptom you will actually observe

| Anti-pattern | Symptom in production | Diagnosis |
|---|---|---|
| Unbounded array | update latency creeps up over months, then `BSONObjectTooLarge` | `$bsonSize` and `$size` percentiles (below) |
| Bloated documents | cache eviction storms; reads fetch 200 KB to render 2 KB | `avgObjSize` in `collStats` vs bytes actually projected |
| Too many collections | slow startup, high RSS, `too many open files` | `db.serverStatus().wiredTiger["data-handle"]` |
| Case-insensitive query without collation | `$regex: /^ann$/i` at 100% CPU | `explain()` shows `COLLSCAN` |
| `$where` / `$function` | one core pegged; queries un-indexable | `$where` in the query shape at all |
| Dates as strings | timezone bugs; `$dateTrunc` unusable; 24 bytes not 8 | `$type: "string"` on a field named `*At` |
| Denormalise with no repair path | support tickets about stale names | no reconciler job exists |
| `$lookup` everywhere | p99 blows up as the foreign collection grows | `strategy: "NestedLoopJoin"` in explain |
| Unbounded fan-out write | one API call → 10⁶ writes; replication lag | oplog rate spikes correlated with one endpoint |
| Relational schema in Mongo | 40 collections, every read a 6-stage pipeline | count `$lookup` stages per request |

Find your fat documents and fat arrays before they find you:

```javascript
db.orders.aggregate([
  { $project: { bytes: { $bsonSize: "$$ROOT" }, lines: { $size: { $ifNull: ["$lines", []] } } } },
  { $group: { _id: null, p50: { $percentile: { input: "$bytes", p: [0.5], method: "approximate" } },
                         maxBytes: { $max: "$bytes" }, maxLines: { $max: "$lines" } } }
]);
```

📐 `$bsonSize`/`$binarySize` require **4.4+**; `$percentile`/`$median` require **7.0+**. In mongosh, `Object.bsonsize(doc)` measures a single document client-side. `db.orders.stats()` gives you `avgObjSize`, `storageSize` (compressed on disk), `size` (uncompressed), and `indexSizes` per index — 🎯 `size / storageSize` is your real compression ratio, and `totalIndexSize` approaching `storageSize` means your indexes are your working set.

⚠️ Whole-document equality is field-order sensitive. `db.people.find({ address: { city: "Leeds", postcode: "LS1 4AP" } })` will **not** match a document stored as `{ postcode: ..., city: ... }`. Query with dot notation (`"address.city"`) unless you specifically want exact-shape matching. BSON preserves insertion order and MongoDB compares embedded documents field-by-field in order.

---

### 2.7 Schema governance and online migration

`$jsonSchema` (3.6+) is a subset of JSON Schema draft 4 plus the MongoDB `bsonType` keyword.

```javascript
db.createCollection("invoices", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["schemaVersion", "customerId", "currency", "amountMinor", "issuedAt"],
    properties: {
      schemaVersion: { bsonType: "int", minimum: 3 },
      customerId:    { bsonType: "objectId" },
      currency:      { enum: ["GBP", "EUR", "USD"] },
      amountMinor:   { bsonType: "long", minimum: 0 },
      issuedAt:      { bsonType: "date" },
      lines: { bsonType: "array", maxItems: 500,
               items: { bsonType: "object", required: ["sku", "qty"],
                        properties: { sku: { bsonType: "string" },
                                      qty: { bsonType: "int", minimum: 1 } },
                        additionalProperties: false } }
    },
    additionalProperties: true
  } },
  validationLevel: "moderate",   // strict | moderate | off
  validationAction: "warn"       // error | warn
});
```

`validationLevel: "moderate"` applies the validator to inserts and to updates of documents *that already pass* — it deliberately lets you keep writing to legacy documents that don't. 🎯 That combination (`moderate` + `warn`) is the correct way to introduce a validator on a live collection: you get `logs` telling you what would have failed, without a single rejected write.

What `$jsonSchema` **cannot** express: uniqueness (use a unique index), cross-document or cross-collection constraints (no foreign keys), default values (it validates, it never coerces or fills in), conditional cross-field rules beyond what `$expr` gives you, and the JSON Schema keywords `$ref`, `$schema`, `default`, `definitions`, `format`, `id`, and hypermedia — all unsupported. For cross-field rules combine it with `$expr`:

```javascript
validator: { $and: [ { $jsonSchema: {...} },
                     { $expr: { $lte: ["$discountMinor", "$amountMinor"] } } ] }
```

📐 MongoDB **5.0+** returns detailed validation failure documents (which keyword, which property, what was found) instead of the near-useless "Document failed validation". If you are on 4.x, upgrade before you rely on validators. `bypassDocumentValidation: true` exists on writes and on `$out`/`$merge` — ⚠️ audit who has `bypassDocumentValidation` privilege, because it silently defeats the whole scheme.

#### Migrating a schema online

Three techniques, usually combined:

| Technique | When | Risk |
|---|---|---|
| Lazy-on-read | low-traffic collections, long tail | migration never completes; two code paths forever |
| Background backfill | anything > ~10⁶ docs | write amplification, replication lag |
| Dual-write window | breaking rename/retype | app complexity for the window's duration |

The zero-downtime breaking change (rename `email` → `contact.emailPrimary`, six phases):

1. **Deploy readers that tolerate both.** Read `contact?.emailPrimary ?? email`. Ship this alone and let it bake.
2. **Dual write.** Every write sets both fields. Bump `schemaVersion` on documents written in the new shape.
3. **Backfill in batches**, server-side, no round trips (aggregation-pipeline updates, **4.2+**):

```javascript
let lastId = MinKey;
while (true) {
  const batch = db.users.find({ _id: { $gt: lastId }, schemaVersion: { $lt: 4 } },
                              { _id: 1 }).sort({ _id: 1 }).limit(2000).toArray();
  if (!batch.length) break;
  db.users.updateMany(
    { _id: { $in: batch.map(d => d._id) } },
    [ { $set: { "contact.emailPrimary": "$email", schemaVersion: 4 } } ]   // pipeline update
  );
  lastId = batch[batch.length - 1]._id;
  sleep(50);                        // 🔴 throttle: watch secondary lag, not throughput
}
```

4. **Verify.** `db.users.countDocuments({ schemaVersion: { $lt: 4 } })` must be 0 and stay 0 for a full deploy cycle.
5. **Stop writing the old field**, deploy, then `$unset` it in the same batched fashion.
6. **Tighten the validator** to `required: ["contact.emailPrimary"]` and `validationAction: "error"`.

🔴 Backfills are the most common self-inflicted outage in MongoDB operations. Adding a field to every document rewrites every record: storage can temporarily approach 2× (old blocks are not reclaimed until checkpoint/compaction), oplog volume spikes, and secondaries fall behind. Throttle on **`rs.printSecondaryReplicationInfo()`** and `db.serverStatus().wiredTiger.cache["bytes currently in the cache"]`, not on client-side timing. Reclaim space afterwards with `compact` on secondaries in rotation, or by rolling resyncs.

---

### 2.8 Modelling for the index

Full mechanics live in section 3, but the coupling is a *schema* decision and belongs here.

- **Covering queries are a schema property.** An index can only cover a query if every projected field is in the index. That means keeping the fields you list together small and adjacent in your model. Splitting `status` and `updatedAt` across a parent and a child collection makes `{status:1, updatedAt:-1}` covering impossible, whatever you do in section 3.
- **Selectivity is a schema property.** A boolean `isActive` has two values and can never be selective on its own; a `status` enum with eight values is barely better. If a field exists mainly to filter, model it so the *common* case is absent, then use a partial index. ⚠️ `partialFilterExpression` supports equality, `$exists: true`, `$type`, and range operators — it does **not** support `$exists: false` or `$ne`. So model soft deletes as `status: "ACTIVE" | "DELETED"` and index `partialFilterExpression: { status: "ACTIVE" }`, rather than relying on the absence of a `deletedAt` field.
- **Arrays multiply index keys.** A multikey index stores one key per array element. A 1,000-element array on a 10 M-document collection is 10 billion index entries — the index will dwarf the data. 📐 Also: you cannot create a compound index across two array fields (parallel arrays); the insert fails with `cannot index parallel arrays`.
- **Field names are stored in every document.** BSON has no schema table. 20 fields with 14-character names ≈ 280 bytes of names per document; at 500 M documents that is ~140 GB of pure field names. Snappy (default) or zstd (**4.2+**) block compression squeezes that hard on disk — but 🎯 **the WiredTiger cache holds pages uncompressed**, so long field names consume RAM and network bandwidth at full price. Shorten names in high-volume collections (billions of rows), never in low-volume ones — the readability loss is not worth 40 MB.
- **Key ordering** in compound indexes (ESR) is section 3's topic, but the schema must give the optimizer something to work with: put the equality-predicate field in the document at all, rather than deriving it at query time with `$expr`.

---

### 2.9 Multi-tenancy

| Model | Isolation | Scale ceiling | Ops cost | Use when |
|---|---|---|---|---|
| Shared collection + `tenantId` | logical only (app-enforced) | billions of docs; unlimited tenants | lowest | SaaS with many small tenants |
| Collection per tenant | per-collection RBAC + per-tenant indexes | ~10⁴ collections/indexes per replica set 📐 | medium | 10s–100s of tenants, divergent schemas |
| Database per tenant | strongest; per-DB users, backup, restore | ~10³ DBs before management pain | highest | regulated data, per-tenant restore SLAs |

🎯 Default to the shared collection with `tenantId` as the **first field of every index** and, if sharded, the **prefix of the shard key** (see section 6). It is the only model that scales tenant count without bound.

```javascript
db.documents.createIndex({ tenantId: 1, projectId: 1, updatedAt: -1 });
// enforce in one place, never per-query:
const scoped = (filter) => ({ tenantId: ctx.tenantId, ...filter });
```

⚠️ The failure mode is a missing `tenantId` in one query in one endpoint, and it leaks another customer's data. Enforce it structurally: a repository layer that cannot construct a filter without a tenant, plus a `$jsonSchema` `required: ["tenantId"]`, plus (self-hosted or Atlas) a read-only user with a `$expr`-free view per tenant if the surface is small enough. Never rely on code review.

Why collection-per-tenant hurts: every collection and every index is a separate WiredTiger table with its own file, file handle, checkpoint participation, and cache handle. 🔴 10,000 tenants × (1 collection + 4 indexes) = 50,000 tables: startup takes minutes, `db.stats()` becomes expensive, and checkpoint duration grows with table count regardless of data volume. Atlas guidance caps around **10,000 collections+indexes per replica set** on dedicated tiers (500 on shared tiers) 📐. Watch `db.serverStatus().wiredTiger["data-handle"]["connection data handles currently active"]`.

---

### 2.10 The boring things people get wrong

**Money.** Never `double`. Two acceptable representations: integer **minor units** (`amountMinor: NumberLong(10675)`) or `Decimal128` (`NumberDecimal("106.75")`, 3.4+, IEEE 754-2008 128-bit, 34 significant digits, exact decimal arithmetic in `$sum`/`$multiply`). Minor units are 8 bytes and fastest; Decimal128 is 16 bytes and handles currencies with non-2 exponents and unit prices with 4+ decimals. ⚠️ Always store `currency` in the same document as the amount, and never sum across currencies without grouping by it. Do not mix representations within a collection — cross-type numeric comparison works, but sorts and `$group` keys get subtle.

**Time.** BSON `Date` is a signed 64-bit millisecond offset from the Unix epoch, always UTC, with no timezone attached. Store instants as `Date`, full stop. 🎯 If the *local wall clock* is part of the business meaning — a recurring 09:00 meeting, a store's opening hours, a scheduled report — store the IANA timezone name **as a separate field** (`"Europe/London"`), because a UTC instant plus a fixed offset is destroyed by the next DST transition. Render with `$dateToString`/`$dateTrunc`'s `timezone` argument (`$dateTrunc`, `$dateAdd`, `$dateDiff`, `$dateSubtract` are **5.0+**). ⚠️ Dates as ISO strings cost 24+ bytes instead of 8, sort correctly only if zero-padded and UTC, and lock you out of every date operator and TTL index.

**Case-insensitivity and i18n.** Use collation, not `$regex //i`, not a duplicated `nameLower` field:

```javascript
db.createCollection("customers", { collation: { locale: "en", strength: 2 } });  // 2 = case+diacritic-insensitive
db.customers.createIndex({ surname: 1 });     // inherits the collection default collation
db.customers.find({ surname: "MacDonald" });  // index-backed, case-insensitive
```

📐 An index is only usable by a query whose collation **matches the index's collation** — a query with the default (binary) collation cannot use an `en`/strength-2 index and will collection-scan. That is the single most common collation bug. For per-locale content, embed a locale-keyed object (`{ title: { en: "...", de: "..." } }`) when locales are few and fixed, or use the Attribute pattern (`[{ locale: "en", title: "..." }]`) when they are open-ended and you must index them. Text search: only **one** `$text` index per collection and one language per index — for real multilingual search use Atlas Search (`$search`, Atlas-only) rather than `$text`.

**Soft deletes.** Use a `status` enum, not a nullable `deletedAt`, for the partial-index reason in 2.8. Add `deletedAt` for the *audit* fact and a TTL index on it if the retention policy is "purge 30 days after deletion". ⚠️ A soft-deleted document still occupies its unique-index slot: if `email` is unique, the deleted user blocks re-registration. Either move deletions to a `users_deleted` collection, or make the unique index partial on `status: "ACTIVE"`.

**Enums.** Store short, stable, uppercase strings (`"AWAITING_DISPATCH"`), not integers. Integers save nothing meaningful after block compression, and they make every log line, every `mongosh` session, and every incident 3× harder. Pin them with `enum:` in `$jsonSchema` so an unknown value cannot be written; adding a value is then a deliberate `collMod`, which is exactly the friction you want.

**Polymorphic arrays.** An array whose elements have different shapes must give every element a discriminator, and must not reuse a field name for two different types:

```javascript
// good
blocks: [ { type: "TEXT",  markdown: "..." },
          { type: "IMAGE", assetId: ObjectId("..."), widthPx: 1600 },
          { type: "EMBED", provider: "youtube", externalId: "..." } ]
```

⚠️ Mixed BSON types in one indexed field defeat index bounds: MongoDB sorts across types by a fixed type order (null < numbers < strings < objects < arrays < binary < ObjectId < boolean < date …), so a range query on a field that is sometimes a string and sometimes a number produces bounds you did not intend and results you cannot explain. Keep one type per field name, everywhere, forever. If you must relax that, encode the type in the field name (`priceMinor` vs `priceText`), not in the value.

**`null` vs missing.** They are different, and both are matched by `{field: null}` — but only *missing* is matched by `{field: {$exists: false}}`, and only *missing* is skipped by a sparse index. 🎯 Pick one convention per field and enforce it in the validator; "sometimes absent, sometimes null" is how you get a partial index that silently omits 8% of your data.


---

## 3. Indexing Internals & Query Optimization

### 3.1 What an index physically is

A MongoDB index is a WiredTiger B+tree stored in its own file, entirely separate from the collection. Run `ls` on a `--dbpath` and you will see `collection-7--28349...wt` next to `index-8--28349...wt`; the mapping lives in the `_mdb_catalog.wt` table. The collection itself is also a WiredTiger table, keyed by a 64-bit `RecordId` — so a "normal" MongoDB collection is a B+tree keyed by an integer that nothing in your application ever sees.

An index entry is two things glued together. **The KeyString** is an order-preserving, type-aware byte encoding of the indexed values; field *names* are not stored (the key pattern lives once in the catalog), so `{ customerId: 1, createdAt: -1 }` stores only the ObjectId bytes then the date bytes. Descending fields have their bytes inverted so a single forward byte-comparison implements the whole sort order, and type information that the comparison bytes cannot recover (int vs long vs double) is appended as a small **TypeBits** trailer. **The RecordId** is the pointer into the collection table: a variable-length-encoded int64 (5–8 bytes in practice) on a normal collection, and the full `_id` value on a **clustered collection** — which is why secondary indexes there are fatter.

🎯 The single most useful consequence of KeyString: *index order is byte order*. Every capability an index has — equality seek, range scan, sort avoidance, prefix matching, `$min`/`$max` — is a consequence of being able to seek to a byte prefix and walk forward. Every limitation is a consequence of *not* being able to do that. When you are unsure whether an index can serve a query, ask: "can I express this as a contiguous byte range in the concatenated key?"

**Page layout and compression.** MongoDB configures index tables differently from collection tables:

| | Collection table | Index table |
|---|---|---|
| `internal_page_max` | 4 KB | 16 KB |
| `leaf_page_max` | 32 KB | 16 KB |
| `memory_page_max` | 10 MB | 10 MB |
| Block compressor | `snappy` (default; `zstd`/`zlib`/`none` available since 4.2) | **none** |
| Prefix compression | no | **yes** |

📐 Index leaf pages are 16 KB and are **not** block-compressed. They are *prefix-compressed*: within a leaf page, each key stores only the bytes that differ from its predecessor plus a shared-prefix length. This is why a low-cardinality leading field is nearly free on disk — a million consecutive `status: "shipped"` keys share their entire leading prefix — and why a leading random UUID/ObjectId is expensive: no two adjacent keys share anything.

**Sizing an index — worked example.** 50 M orders, index `{ customerId: 1, createdAt: -1 }`. Per entry: ObjectId 12 B + 1 type byte, Date 8 B + 1 type byte (byte-inverted for descending), RecordId ~6 B encoded, TypeBits and per-key overhead ~2 B ≈ **30 bytes**. × 50 M = **1.5 GB raw**. With ~2 000 orders per customer, prefix compression removes most of the repeated ObjectId, landing around **0.9–1.1 GB on disk**. Verify, never guess:

```js
db.orders.stats().indexSizes   // { _id_: 1248657408, customerId_1_createdAt_-1: 987234304, ... }
db.orders.aggregate([{ $collStats: { storageStats: {} } }])   // same numbers, pipeline-friendly
```

🔴 **Why indexes must live in cache.** The WiredTiger cache defaults to `max(50% of (RAM − 1 GB), 256 MB)`. A B+tree lookup on a 1 GB index touches ~3 levels. If the internal pages are cached but leaves are not, every point query becomes a random 16 KB read. On NVMe that is ~100 µs and survivable; on EBS gp3 it is ~1 ms and your p99 dies. The number to watch:

```js
const c = db.serverStatus().wiredTiger.cache;
1 - c["pages read into cache"] / c["pages requested from the cache"]  // want > 0.99
c["bytes currently in the cache"] / c["maximum bytes configured"]     // steady-state ~0.8
c["tracked dirty bytes in the cache"] / c["maximum bytes configured"] // > 0.20 = eviction pressure
```

⚠️ **Write amplification.** An insert into a collection with 9 indexes is 10 B+tree modifications, each dirtying a page, each producing journal bytes. An `updateOne` that changes 3 indexed fields is 1 collection write + 6 index writes (delete old key, insert new key, per index). MongoDB *does* skip index maintenance for fields the update did not touch — that is the whole point of `$set` over full-document replacement. 🎯 Replacing a document (`replaceOne`, or `save()`-style writes) forces the server to compare every indexed path; on wide documents with many indexes this is measurably slower than a targeted `$set`.

📐 Hard limits worth memorizing: **64 indexes per collection**; **32 fields in a compound index**; **1 text index per collection**; **1 index key per `$near`**. The old **1024-byte index key limit** (`failIndexKeyTooLong`) was removed in **4.2** — pre-4.2 clusters silently refused to index long strings, which is a classic legacy-migration bug. The 127-byte limit on the fully-qualified index name (`db.collection.$name`) also went away in 4.2, but keep names short anyway: they appear in every explain plan and every log line.

### 3.2 The index type catalogue

| Type | Creation | Serves | Cannot |
|---|---|---|---|
| Single-field | `{ status: 1 }` | eq, range, sort (either direction) | — |
| Compound | `{ status: 1, createdAt: -1 }` | any **prefix** of the key pattern | skip a leading field |
| Multikey | automatic when a path holds an array | `$elemMatch`, element eq | cover a query; index parallel arrays; sort on the array path |
| Text | `{ description: "text" }` | `$text` stemmed OR-search | phrase-rank, fuzzy, facets, sort by anything but score |
| 2dsphere | `{ location: "2dsphere" }` | `$near`, `$geoWithin`, `$geoIntersects` on GeoJSON | flat-plane math |
| 2d | `{ location: "2d" }` | legacy `[lng, lat]` pairs, `$geoWithin` `$box`/`$polygon` | GeoJSON, `$geoIntersects` |
| Hashed | `{ userId: "hashed" }` | equality only; shard-key distribution | ranges, sorts, arrays, unique (alone) |
| Wildcard | `{ "$**": 1 }` + `wildcardProjection` | unpredictable/user-defined field names | unique, TTL, shard key, geo/text/hashed |
| Partial | `partialFilterExpression` | a documented subset of the collection | be used unless the query provably implies the filter |
| Sparse | `sparse: true` | docs where the field exists | be used for a sort/count over all docs |
| TTL | `expireAfterSeconds` | expiry sweep | be compound; expire non-Date values |
| Clustered | `create({ clusteredIndex: … })` | `_id` range scans with zero FETCH | any key other than `{_id: 1}` |

**Compound and the prefix rule.** An index on `{ merchantId: 1, status: 1, createdAt: -1 }` serves queries on `merchantId`, on `{merchantId, status}`, and on all three — but **not** on `status` alone. Direction only matters when you sort on 2+ fields: `sort({ status: 1, createdAt: -1 })` is served by that index; `sort({ status: 1, createdAt: 1 })` is not (but `sort({ status: -1, createdAt: 1 })` is, because a *complete* reversal is just a backward walk). 🎯 This "exact match or exact reverse" rule is the most commonly missed compound-index fact in interviews.

**Multikey.** When any indexed path contains an array, MongoDB writes **one index entry per array element** and flips a sticky `multikey: true` flag in the catalog. The flag never un-flips when the arrays go away — only a rebuild clears it. Since 3.4 the catalog also records `multiKeyPaths`, i.e. *which* component fields were array-valued, which lets the planner keep tight bounds on the non-array components.

```js
db.orders.insertOne({
  _id: 1, customerId: "c-99",
  items: [ { sku: "KB-01", qty: 2 }, { sku: "MS-07", qty: 1 } ]
});
db.orders.createIndex({ "items.sku": 1, "items.qty": 1 });   // OK: one array path
db.orders.createIndex({ "items.sku": 1, "tags": 1 });        // fails at INSERT time if both are arrays
```

⚠️ **Cannot index parallel arrays.** The index above is created happily; the *write* fails with `cannot index parallel arrays [tags] [items]` because the entry count would be the Cartesian product. This is a runtime failure on a document you insert six months later — exactly the kind of bug that pages you at 3am.

⚠️ Bounds on a multikey compound index are computed *per element only inside `$elemMatch`*. `find({ "items.sku": "KB-01", "items.qty": { $gte: 5 } })` matches a document where one element has the sku and a *different* element has qty ≥ 5, and the planner therefore can only use one of the two predicates as a real bound. Write `find({ items: { $elemMatch: { sku: "KB-01", qty: { $gte: 5 } } } })` and you get compound bounds on both. 🎯 Multikey indexes can never produce a **covered** query — the array shape cannot be reconstructed from the index entries — and cannot provide a sort on the array path, so you always get a blocking `SORT`.

**Text.** One per collection, weights per field, language-specific stemming and stopwords.

```js
db.products.createIndex(
  { title: "text", description: "text" },
  { weights: { title: 10, description: 1 }, default_language: "english", name: "product_text" }
);
db.products.find({ $text: { $search: "\"mechanical keyboard\" -membrane" } },
                 { score: { $meta: "textScore" } })
           .sort({ score: { $meta: "textScore" } });
```

⚠️ `$text` must be in the *first* `$match` of an aggregation pipeline, cannot be used inside `$or` alongside non-text predicates that lack indexes, does not do fuzzy/typo matching, has no facets, no autocomplete, and its scoring is a crude TF-with-weights — not BM25. It is the right tool for "grep-ish search over a few million short strings and nothing more". Everything else belongs in Atlas Search (§3.9).

**Geo.** `2dsphere` (spherical, GeoJSON, S2 cell covering, index version 3 default since 3.2) is what you want; `2d` is legacy coordinate pairs on a flat plane. `$near`/`$nearSphere` **require** a geo index and return results sorted by distance ascending — a free sort you should exploit. `$geoWithin` and `$geoIntersects` do not require an index but are pathological without one.

```js
db.stores.createIndex({ location: "2dsphere" });
db.stores.aggregate([
  { $geoNear: { near: { type: "Point", coordinates: [-0.1276, 51.5072] },
                distanceField: "metresAway", maxDistance: 5000,
                query: { open24h: true }, key: "location", spherical: true } },
  { $limit: 20 }
]);
```

⚠️ `$geoNear` must be the **first** pipeline stage, and if the collection has more than one geo index you must pass `key`. `$maxDistance` is in **metres** for GeoJSON and **radians** for legacy pairs — a 6 371 000× unit bug waiting to happen.

**Hashed.** `{ userId: "hashed" }` stores a 64-bit hash of the field. Equality only; a range predicate cannot be bounded. Since **4.4** you may build compound indexes containing exactly one hashed field (`{ region: 1, userId: "hashed" }`), which is what makes compound hashed shard keys possible (see section 6, Sharding). Hashed indexes reject array values.

**Wildcard.** Introduced in **4.2** for genuinely schemaless subtrees — user-defined custom attributes, per-tenant metadata bags. Either scope by path, `createIndex({ "attributes.$**": 1 })`, or scope by projection, `createIndex({ "$**": 1 }, { wildcardProjection: { attributes: 1, tags: 1 } })` — `wildcardProjection` is only legal when the key is literally `"$**"`.

🔴 A wildcard index behaves like *N single-field indexes fused into one B+tree*, one entry per indexed leaf path per document. On documents with 40 dynamic attributes you have just multiplied your index write cost by 40. ⚠️ It cannot be `unique`, TTL, hashed, geo or text, cannot back a shard key, and for a multi-predicate query the planner uses only one wildcard path as bounds and filters the rest. **7.0** added *compound wildcard indexes* (`{ tenantId: 1, "attributes.$**": 1 }`), which is the only form that makes wildcards viable in a multi-tenant OLTP system.

**Partial vs sparse.** Sparse indexes omit documents *missing the field entirely* — but a document with `deletedAt: null` **is** indexed, which surprises everyone. Partial indexes take an arbitrary (restricted) predicate and are strictly more powerful:

```js
db.orders.createIndex({ merchantId: 1, createdAt: -1 },      // index only the ~0.5% still open
  { partialFilterExpression: { status: { $in: ["pending", "processing"] } }, name: "open_orders" });
```

`partialFilterExpression` accepts equality, `$exists: true`, `$gt/$gte/$lt/$lte`, `$type`, and top-level `$and` (with `$or`/`$in` support added in the 5.x line — if `createIndex` throws `Expression not supported`, your server is older than you think). 🎯 The planner will use a partial index **only if it can prove the query's predicate implies the filter**. `find({ merchantId: "m-1", status: "pending" })` uses it; `find({ merchantId: "m-1" })` does not; `find({ merchantId: "m-1", status: { $ne: "shipped" } })` does not either. Rule: **partial beats sparse in every case except when you want "field exists" semantics and nothing more** — and even then `{ partialFilterExpression: { deletedAt: { $exists: true } } }` is clearer.

**Unique, and nullable uniqueness.** A unique index treats a missing field as `null`, so only *one* document may omit it. The fix is unique + partial:

```js
db.users.createIndex({ taxId: 1 },
  { unique: true, partialFilterExpression: { taxId: { $type: "string" } } });
```

Now unlimited documents may lack `taxId` (or hold `null`), but every string value is unique. 📐 In a sharded cluster a unique index must be **prefixed by the shard key** — the server cannot enforce global uniqueness on an unrelated field. **6.0** added `collMod` with `prepareUnique: true`, which starts rejecting new duplicates so you can clean up existing ones before flipping `unique: true` without a full rebuild.

**TTL.** A single-field index on a Date, plus `expireAfterSeconds`.

```js
db.sessions.createIndex({ lastSeenAt: 1 }, { expireAfterSeconds: 3600 });
// "expire at an exact wall-clock instant" pattern:
db.jobs.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 });
db.runCommand({ collMod: "sessions",
  index: { keyPattern: { lastSeenAt: 1 }, expireAfterSeconds: 7200 } });   // 5.0+
```

Mechanics you must know: 📐 a background thread (`TTLMonitor`) wakes every **60 seconds** (`ttlMonitorSleepSecs`) and issues real deletes on the **primary only**; secondaries expire data by applying the resulting oplog entries. So (a) deletion lags expiry by up to 60 s plus however long the sweep takes, (b) TTL deletes are ordinary replicated writes that consume oplog, journal and index-maintenance budget, and (c) TTL does nothing on a secondary or a hidden node in isolation. If the field is an **array of dates**, the **earliest** date governs expiry. Non-Date values (including strings that look like dates) are simply never expired — a silent unbounded-growth bug. 🔴 On a 200 M-document collection with a 7-day TTL you are deleting ~330 docs/sec forever; that is a permanent background write load and a permanent source of oplog churn. **6.0** batched TTL deletions, which cut the per-document overhead substantially, but the right answer at real volume is a time-series collection or drop-a-collection-per-day, not a TTL index.

**Collation and case-insensitivity.** A collation is `{ locale, strength, caseLevel, numericOrdering, … }`. Strength 1 ignores case and diacritics, 2 ignores case only, 3 (default) is case- and accent-sensitive.

```js
db.customers.createIndex({ email: 1 }, { collation: { locale: "en", strength: 2 }, name: "email_ci" });
db.customers.find({ email: "Ada@Example.com" }).collation({ locale: "en", strength: 2 }); // email_ci
db.customers.find({ email: "Ada@Example.com" });   // COLLSCAN — collation mismatch, index unusable
```

⚠️ **An index is only usable by a query with the *identical* collation.** If you set a collection-level default collation, every index inherits it and every simple-binary query silently stops using indexes. Two further traps: `$regex` **cannot** use an index when a non-simple collation is in effect, and a case-insensitive index does not help `$regex: /^ada/i` anyway. 🎯 For prefix search, the correct pattern is a denormalized `emailLower` field with an ordinary binary index and an anchored case-sensitive regex `/^ada/` — that produces real index bounds; `/^ada/i` produces a full scan of the index.

**Hidden indexes (4.4+).** The safest deprecation tool in the product: `db.runCommand({ collMod: "orders", index: { name: "legacy_status_1", hidden: true } })`, watch p99 for 48 hours, then `dropIndex`. The index is still maintained (unique/TTL constraints still apply, and unhiding is instant) but invisible to the planner. `_id_` cannot be hidden.

**Clustered collections (5.3+).** The collection *is* the `_id` B+tree; there is no separate `_id_` index and no RecordId indirection.

```js
db.createCollection("telemetry", {
  clusteredIndex: { key: { _id: 1 }, unique: true, name: "telemetry_clustered" },
  expireAfterSeconds: 86400 });
```

`_id`-range queries become a single ordered scan with zero FETCH — excellent for append-only ingest keyed by a monotonic id. The cost: 🔴 every secondary index entry stores the full `_id` value instead of a 6-byte RecordId, so a 40-byte composite `_id` inflates every secondary index accordingly. The key must be `{_id: 1}`, and you cannot convert an existing collection.

### 3.3 ESR: Equality, Sort, Range

The rule: in a compound index, put **E**quality-predicate fields first, then the fields you **S**ort on, then **R**ange-predicate fields. Not folklore — a direct consequence of index bounds.

An IXSCAN walks a *contiguous* byte range. An equality predicate pins its component to a single value, so everything after it remains contiguous. A range predicate spans many values, so any component *after* it is no longer in a single sorted order — the scan sees `createdAt` restarting for every distinct `total`. That is precisely why a range before a sort destroys the sort.

**Query under test** — the 50 most recent large shipped EU orders:

```js
db.orders.find({ status: "shipped", region: "eu-west", total: { $gte: 100 } })
         .sort({ createdAt: -1 }).limit(50);
```

**Attempt 1 — ERS (range before sort), the wrong ordering:** `createIndex({ status: 1, region: 1, total: 1, createdAt: -1 })`.

```json
"winningPlan": { "stage": "LIMIT", "limitAmount": 50, "inputStage": {
  "stage": "SORT",                          // ← BLOCKING. Everything below runs to completion first.
  "sortPattern": { "createdAt": -1 }, "memLimit": 104857600, "type": "simple",
  "totalDataSizeSortedBytesEstimate": 41882112, "usedDisk": false,
  "inputStage": { "stage": "FETCH", "inputStage": { "stage": "IXSCAN",
    "indexBounds": { "status": ["[\"shipped\", \"shipped\"]"],
                     "region": ["[\"eu-west\", \"eu-west\"]"],
                     "total":  ["[100, inf.0]"],
                     "createdAt": ["[MaxKey, MinKey]"] } } } } }
```

`executionStats`: `nReturned: 50`, `totalKeysExamined: 148_902`, `totalDocsExamined: 148_902`, `executionTimeMillis: 1_190`. 🎯 The `LIMIT` cannot push down through a blocking `SORT` — the server must materialize and sort all 148 902 matching documents to know which 50 are newest. The tell in the explain output is the word **`SORT`**; if you see it, the index did not provide the order.

**Attempt 2 — ESR, correct:** `createIndex({ status: 1, region: 1, createdAt: -1, total: 1 })`.

```json
"winningPlan": { "stage": "LIMIT", "limitAmount": 50, "inputStage": {
  "stage": "FETCH", "inputStage": { "stage": "IXSCAN",
    "keyPattern": { "status": 1, "region": 1, "createdAt": -1, "total": 1 },
    "isMultiKey": false, "direction": "forward",
    "indexBounds": { "status": ["[\"shipped\", \"shipped\"]"],
                     "region": ["[\"eu-west\", \"eu-west\"]"],
                     "createdAt": ["[MaxKey, MinKey]"],
                     "total":  ["[100, inf.0]"] } } } }
```

`executionStats`: `nReturned: 50`, `totalKeysExamined: 331`, `totalDocsExamined: 50`, `executionTimeMillis: 1`. No `SORT` stage: the index is already in `createdAt: -1` order within the `(shipped, eu-west)` block, so the scan stops after 50 rows survive. 🎯 Note `totalKeysExamined: 331` > `nReturned: 50` — the trailing `total` bound is evaluated **against index keys**, so the 281 rejected rows never cost a document fetch. That is the whole value of putting the range field *in* the index rather than leaving it as a FETCH-level filter.

**Attempt 3 — ES only, range field omitted:** `createIndex({ status: 1, region: 1, createdAt: -1 })`. Same `IXSCAN`, same `nReturned: 50`, but now `totalKeysExamined: 331`, **`totalDocsExamined: 331`**, and the FETCH carries `"filter": { "total": { "$gte": 100 } }`. 🎯 `docsExamined` climbing to meet `keysExamined` while a `filter` sits on the FETCH stage is the canonical signature of "a predicate that should be in the index isn't". At 331 docs it is noise; at a 15% selectivity over 10 M rows it is a 6× read amplification.

⚠️ **When to break ESR.** If the equality field is extremely low cardinality (`status` with 4 values) and the range is extremely selective (`createdAt` in the last 60 seconds over 5 years of data), an **ESR** index still wins on sort but an **ER**-style index leading with the selective range can win when there is no sort at all. Rule of thumb: ESR is correct whenever a sort is present; without a sort, order by selectivity, most-selective-first.

### 3.4 The query planner

**Plan generation.** The planner parses the query into a `MatchExpression` tree, tags each leaf with the indexes that could satisfy it, and enumerates plans by choosing index assignments — capped at 📐 `internalQueryPlannerMaxIndexedSolutions` = **64** candidate plans. Each candidate becomes a stage tree (`IXSCAN → FETCH → SORT → PROJECTION → LIMIT`).

**The trial period ("plan racing").** Candidates are executed *concurrently, round-robin*, one `work()` unit at a time. A `work()` is one unit of progress: advance a key, fetch a doc, spill a sort. The race ends when a plan 📐 returns `internalQueryPlanEvaluationMaxResults` = **101** documents, hits EOF, or the whole field burns 📐 `internalQueryPlanEvaluationWorks` = **10 000** works (or `internalQueryPlanEvaluationCollFraction` = **0.3** × collection size, whichever is larger). Plans are then scored: base 1.0 plus productivity (`advanced / works`), plus small tie-breaker bonuses for not needing a FETCH and not needing a blocking SORT.

🎯 The scoring is *productivity per work unit over a bounded prefix of execution* — which is exactly why the planner mis-picks on queries whose cost is back-loaded. A plan that returns 101 rows quickly then degenerates into a 2 M-key scan looks identical, during the trial, to a plan that is uniformly fast.

**The plan cache.** Two identifiers appear in explain and in slow-query logs (both since 4.2): `queryHash` is a hash of the *query shape* — predicate structure (fields and operators, not values), sort, projection, collation; `planCacheKey` is `queryHash` combined with the *available index catalog*, so creating or dropping an index changes `planCacheKey` while `queryHash` stays constant. Entries are created **inactive** on first win and only become **active** after a second qualifying execution — this stops a one-off query from poisoning the cache. A cached plan is re-evaluated on every use: if its actual `works` exceeds the cached `works` by 📐 `internalQueryCacheEvictionRatio` = **10×**, the entry is evicted and the query is replanned. Cache capacity is bounded per collection (historically 5 000 entries via `internalQueryCacheMaxEntriesPerCollection`; 5.0+ additionally memory-bounds the cache via `planCacheSize`).

```js
db.orders.aggregate([ { $planCacheStats: {} },
  { $project: { queryHash: 1, planCacheKey: 1, isActive: 1, works: 1,
                "cachedPlan.stage": 1, timeOfCreation: 1 } } ]);
db.orders.getPlanCache().clear();   // or .clearPlansByQuery({ status: 1, region: 1 })
```

⚠️ Any index build or drop, a collection `collMod`, a stepdown, or a restart flushes the plan cache. The first execution of every hot query shape after a deploy therefore pays full multiplanning cost — this is why "the deploy was fine, then latency spiked for 30 seconds" is a real and reproducible pattern.

⚠️ **`explain()` never uses the plan cache.** It always multiplans. So `explain()` can show you a good plan while production is running a stale cached bad one. To see what production actually chose, read the `planSummary` field in the slow-query log or `$planCacheStats`.

**Version notes that change decisions.** 5.0 introduced the slot-based execution engine (SBE); **7.0** made `internalQueryFrameworkControl: trySbeRestricted` the default, meaning SBE is used only for pipelines with eligible `$group`/`$lookup` and the classic engine handles ordinary `find`. **8.0** added the **express path** for trivial point queries — you will see `EXPRESS_IXSCAN`, `EXPRESS_CLUSTERED_IXSCAN`, `EXPRESS_UPDATE`, `EXPRESS_DELETE` stages in explain, which bypass multiplanning entirely for things like `findOne({_id: …})` and single-index equality with `limit: 1`. If your 8.0 explain looks suspiciously bare, that is why. **8.0** also introduced `setQuerySettings`/`$querySettings` as the supported way to pin index choices, superseding the old index filters (`planCacheSetFilter`).

```js
db.adminCommand({ setQuerySettings: {
    find: "orders", filter: { status: "shipped", region: "eu-west" },
    sort: { createdAt: -1 }, $db: "shop" },
  settings: { indexHints: [{ ns: { db: "shop", coll: "orders" },
              allowedIndexes: ["status_1_region_1_createdAt_-1_total_1"] }] } });
```

**Index intersection.** MongoDB can combine two indexes with `AND_SORTED` (both scans sorted by RecordId, merge-join) or `AND_HASH` (hash one side). It is chosen rarely and almost never wins. 🎯 If you see `AND_HASH` or `AND_SORTED` in a winning plan, read it as a *diagnostic*: the planner is telling you it wants a compound index over those fields and you have not built one.

**Sort mechanics.** A sort is **non-blocking** when an index supplies the order (no `SORT` stage at all) and **blocking** otherwise. Blocking sorts appear as `SORT_KEY_GENERATOR` (computes sort keys, including array-aware keys) feeding a `SORT`. 📐 The in-memory ceiling is **100 MB** (`internalQueryMaxBlockingSortMemoryUsageBytes` = 104857600) since **4.4**; before 4.4 it was **32 MB** and the error `Sort exceeded memory limit of 33554432 bytes` is the fingerprint of a pre-4.4 server. Since 4.4, `find` accepts `allowDiskUse()`; in aggregation, 6.0 flipped `allowDiskUseByDefault` to `true`. ⚠️ Spilling to disk does not make the query fast — it makes it not fail. A `SORT` with `usedDisk: true` in your p99 path is an index bug, not a capacity problem. For `$or`/`$in` with a sort you may get `SORT_MERGE`, which interleaves several already-sorted index scans and *is* non-blocking — a genuinely good plan.

**Covered queries.** A query is covered when it is answered from index keys alone; explain shows `PROJECTION_COVERED` and `totalDocsExamined: 0`. All five requirements are mandatory: (1) every field in the filter **and** the projection is in the index; (2) `_id` is explicitly excluded with `{_id: 0}` unless `_id` is itself in the index; (3) no indexed field used by the query is an **array** — multikey kills coverage outright; (4) no projected field is a subfield of an indexed array element; (5) on a sharded collection `mongos` needs the shard key to filter orphans, so the index must include the shard key.

```js
db.orders.createIndex({ merchantId: 1, createdAt: -1, total: 1 });
db.orders.find({ merchantId: "m-42", createdAt: { $gte: ISODate("2026-07-01") } },
               { _id: 0, createdAt: 1, total: 1 }).explain("executionStats");
// executionStats.totalDocsExamined: 0   ← covered
```

🎯 Covered queries are the single largest available win for dashboard endpoints: you eliminate one random read per result row. On a 500-row page that is 500 fewer 16 KB page touches.

**`$skip` is a trap.** `find(...).sort({createdAt:-1}).skip(100000).limit(20)` walks and discards 100 000 index keys — 🔴 deep pagination is **O(offset)**, and page 5 000 costs 5 000× page 1. The fix is keyset (range/seek) pagination:

```js
// Node driver — index: { createdAt: -1, _id: -1 }
async function page(coll, after /* {createdAt, _id} | null */, size = 20) {
  const filter = after
    ? { $or: [ { createdAt: { $lt: after.createdAt } },
               { createdAt: after.createdAt, _id: { $lt: after._id } } ] } : {};
  const docs = await coll.find(filter).sort({ createdAt: -1, _id: -1 }).limit(size).toArray();
  const last = docs.at(-1);
  return { docs, next: last ? { createdAt: last.createdAt, _id: last._id } : null };
}
```

Every page costs the same 20 key reads. 🎯 The `_id` tiebreaker is not optional — without it, ties on `createdAt` cause documents to be skipped or repeated across page boundaries.

### 3.5 `explain()` as a craft

Three verbosities, and they are not interchangeable:

| Verbosity | Runs the query? | Gives you |
|---|---|---|
| `"queryPlanner"` (default) | no | winning plan, rejected plans, `indexBounds`, `queryHash`/`planCacheKey` |
| `"executionStats"` | yes (winning plan only) | `nReturned`, `totalKeysExamined`, `totalDocsExamined`, `executionTimeMillis`, per-stage `works` |
| `"allPlansExecution"` | yes (all candidates, trial period) | the above **plus** each rejected plan's trial numbers — use this to see *why* the loser lost |

```js
db.orders.find({ … }).explain("executionStats");
db.orders.explain("allPlansExecution").aggregate([ … ]);
db.orders.explain("executionStats").updateMany({ … }, { $set: { … } });  // yes, writes too — it does not apply them
```

**Reading the tree.** Stages nest via `inputStage` and execute **bottom-up**: the innermost stage runs first. `IXSCAN` (good) → `FETCH` (fine, but each one is a random read) → `SORT` (blocking, bad) → `PROJECTION_COVERED` (excellent) / `PROJECTION_SIMPLE` → `LIMIT`. A bare `COLLSCAN` at the bottom means no index was usable at all.

**The ratios that matter.** From `executionStats`:

| Metric | What you want | What it means when bad |
|---|---|---|
| `totalKeysExamined / nReturned` | ≈ 1 (≤ 3 acceptable) | index bounds are too wide — wrong field order, or a range where equality belongs |
| `totalDocsExamined / nReturned` | ≈ 1, or **0** if covered | a FETCH-level `filter` is rejecting documents — that predicate belongs in the index |
| `totalDocsExamined / totalKeysExamined` | ≈ 1 | if ≪ 1 you are filtering on keys (good); if = 1 with a FETCH filter, see above |
| `executionTimeMillis` | your SLO | includes plan-selection time on a cold cache; re-run twice |
| stage `works` | ≈ `advanced` | high `needTime` = the stage is doing work that yields nothing |

🎯 **`totalKeysExamined` ≫ `nReturned` is *the* canonical smell.** 200 000 keys to return 20 documents means the index scan is not actually narrowing anything and you are paying for a disguised collection scan.

**Annotated real output** (find on 12 M orders, 8.0, after the index was fixed):

```json
{
  "explainVersion": "2",
  "queryPlanner": {
    "namespace": "shop.orders",
    "indexFilterSet": false,                     // no legacy index filter / query setting pinned
    "queryHash": "8B3D4AB8",                     // shape id — group slow-log lines by this
    "planCacheKey": "D542626C",                  // shape + catalog — changes when indexes change
    "maxIndexedOrSolutionsReached": false,       // planner did not truncate enumeration
    "winningPlan": {
      "stage": "LIMIT", "limitAmount": 50,
      "inputStage": {
        "stage": "FETCH",                        // no "filter" key here = every fetched doc is a match
        "inputStage": {
          "stage": "IXSCAN",
          "keyPattern": { "status": 1, "region": 1, "createdAt": -1, "total": 1 },
          "indexName": "status_1_region_1_createdAt_-1_total_1",
          "isMultiKey": false,                   // multikey would forbid covering + index sort
          "multiKeyPaths": { "status": [], "region": [], "createdAt": [], "total": [] },
          "isSparse": false, "isPartial": false, // partial would require predicate implication
          "indexVersion": 2,
          "direction": "forward",                // forward walk of a -1 key = descending results
          "indexBounds": {
            "status":    ["[\"shipped\", \"shipped\"]"],   // [x,x] = equality, tightest possible
            "region":    ["[\"eu-west\", \"eu-west\"]"],
            "createdAt": ["[MaxKey, MinKey]"],             // full range = "scan it all, in order"
            "total":     ["[100, inf.0]"]                  // half-open range, key-level filter
          } } } },
    "rejectedPlans": [ /* inspect with allPlansExecution when the winner looks wrong */ ]
  },
  "executionStats": {
    "executionSuccess": true,
    "nReturned": 50,
    "executionTimeMillis": 1,
    "totalKeysExamined": 331,                    // 331/50 = 6.6 — the `total` range costs 281 keys
    "totalDocsExamined": 50,                     // 50/50 = 1.0 — perfect: no wasted document reads
    "executionStages": {
      "stage": "LIMIT", "nReturned": 50,
      "works": 332,                              // ~1 work per key + 1 for EOF
      "advanced": 50, "needTime": 281,           // needTime = keys rejected by the `total` bound
      "isEOF": 1,
      "inputStage": { "stage": "FETCH", "docsExamined": 50, "alreadyHasObj": 0,
        "inputStage": { "stage": "IXSCAN", "keysExamined": 331, "seeks": 1,
                        "dupsTested": 0, "dupsDropped": 0 } } }
  },
  "serverInfo": { "version": "8.0.4" }
}
```

📐 `seeks` matters: `seeks: 1` means one contiguous scan. A `seeks` count near `keysExamined` means the bounds are a long list of disjoint intervals (a big `$in`, or a range field ahead of a sort field) and every key costs a fresh tree descent.

**A 3am checklist for any slow query:**

1. Get the exact query and its `queryHash` from the slow log or `system.profile`. Never optimize a paraphrase.
2. `explain("executionStats")` → is there a `COLLSCAN`? Is there a `SORT`? Is there a `filter` on the `FETCH`?
3. Compute `totalKeysExamined / nReturned` and `totalDocsExamined / nReturned`. Anything over ~10 identifies the failing stage.
4. Read `indexBounds`. Any component showing `[MinKey, MaxKey]` that you *thought* you were filtering on is a field the index cannot bound.
5. Check `isMultiKey`. If true, coverage and index sorts are off the table — restructure the query with `$elemMatch` or the schema with a flattened field.
6. If the plan looks fine but production is slow, re-check with `allPlansExecution` and inspect `$planCacheStats` — production may be on a stale cached plan.
7. Cross-check with cache pressure: a "slow" IXSCAN with good ratios is usually an I/O problem, not an index problem.

### 3.6 Building indexes in production

**History that still matters.** Before **4.2** you chose `background: true` (slow, no exclusive lock, larger resulting index) or foreground (fast, held an exclusive database-level lock — an outage). **4.2 unified both** into the *hybrid* build: it takes an exclusive lock only briefly at the start and at commit, and streams concurrent writes into a side table that is drained at the end. The `background` option is accepted and **ignored** in 4.2+ and removed in later drivers. ⚠️ If you find `background: true` in your code, it is doing nothing; if you find a runbook that says "index builds lock the database", it predates 4.2.

**Cost.** 📐 `maxIndexBuildMemoryUsageMegabytes` defaults to **200 MB** per build (verify with `db.adminCommand({getParameter: 1, maxIndexBuildMemoryUsageMegabytes: 1})`); beyond that the external sort spills to `_tmp` under the dbpath. A build reads the whole collection — 🔴 evicting your entire working set from the WiredTiger cache in the process. That cache-eviction side effect, not the CPU, is what usually causes the latency spike during a build on a busy cluster.

**Replica sets.** Since **4.4** an index build on the primary is replicated as a `startIndexBuild` oplog entry; secondaries build in parallel and vote. The primary waits for a `commitQuorum` (default `"votingMembers"`) before committing, so the index becomes visible everywhere at roughly the same time.

```js
db.orders.createIndex({ merchantId: 1, createdAt: -1 }, { name: "merchant_recent" },
  "majority");     // commitQuorum: "votingMembers" (default) | "majority" | <int> | "0"
```

**Rolling builds** are still the right answer for multi-hundred-GB indexes on a latency-sensitive cluster: take one secondary out of the set (restart it as a standalone on a different port), build there, restart it as a member, let it catch up, repeat, then step down the primary and do it last. ⚠️ Never do a rolling build of a **unique** index — the members that lack it will accept duplicates that a later member cannot build over.

**Killing a build.**

```js
db.getSiblingDB("admin").aggregate([
  { $currentOp: {} },
  { $match: { "command.createIndexes": { $exists: true } } },
  { $project: { opid: 1, msg: 1, progress: 1, "command.createIndexes": 1 } } ]);
db.adminCommand({ killOp: 1, op: 8123456 });   // or, 4.4+: db.orders.dropIndex("merchant_recent")
```

`msg` reads like `Index Build: scanning collection` with `progress: { done: 4120000, total: 12000000 }`. 🎯 On 4.4+, killing the build on the **primary** aborts it cluster-wide; a secondary may not abort unilaterally — it must follow the primary's decision. That change trips up anyone carrying a 4.0-era runbook.

`createIndexes` options worth knowing: `name`, `unique`, `partialFilterExpression`, `sparse`, `expireAfterSeconds`, `hidden`, `collation`, `wildcardProjection`, `weights`/`default_language` (text), `2dsphereIndexVersion`, `bits`/`min`/`max` (2d), `storageEngine` (per-index WiredTiger config string).

### 3.7 Finding waste

```js
db.orders.aggregate([ { $indexStats: {} },
  { $project: { name: 1, ops: "$accesses.ops", since: "$accesses.since", key: "$spec.key" } },
  { $sort: { ops: 1 } } ]);
```

⚠️ `accesses.ops` counts *since the last server start*, **per node**. An index used only by a monthly report on a secondary looks dead on the primary. Rule: collect from every member, and require ≥ 2 full business cycles of uptime before believing a zero.

**Redundancy classes to hunt:**

- **Prefix-redundant**: `{merchantId: 1}` is entirely subsumed by `{merchantId: 1, createdAt: -1}`. Drop the short one — unless it is `unique` and the long one isn't, in which case the short one is a constraint, not an index.
- **Reverse-duplicate**: `{a: 1, b: 1}` and `{a: -1, b: -1}` are the same index for every purpose. Drop one.
- **Same-fields-different-order**: `{status: 1, createdAt: 1}` vs `{createdAt: 1, status: 1}` are genuinely different — keep both only if you actually have two query shapes.
- **Single-field-per-predicate ("index per query")**: a collection with 23 indexes because someone added one per endpoint. 🔴 At 23 indexes, an insert is 24 B+tree writes and your index footprint likely exceeds your document footprint. Consolidate into a handful of ESR-ordered compound indexes whose prefixes cover the query set.

📐 Practical ceilings: hard limit **64** indexes; a healthy OLTP collection has **5–12**; if total index size exceeds ~50–60% of the WiredTiger cache you are trading write throughput for read cache and losing both. The safe removal workflow is always: `$indexStats` → hide → observe 48 h → drop.

### 3.8 The real tuning workflow

**1. Find the slow queries.** Enable the profiler on a *sample*, not on everything:

```js
db.setProfilingLevel(1, { slowms: 50, sampleRate: 0.1 });   // 4.0+ supports sampleRate
db.system.profile.aggregate([
  { $match: { op: "query", millis: { $gt: 50 } } },
  { $group: { _id: { hash: "$queryHash", plan: "$planSummary" }, n: { $sum: 1 },
              worst: { $max: "$millis" }, keys: { $avg: "$keysExamined" },
              docs: { $avg: "$docsExamined" }, ret: { $avg: "$nreturned" } } },
  { $sort: { n: -1 } }, { $limit: 20 } ]);
```

🔴 `system.profile` is a **capped collection (1 MB by default)** — on a busy server it wraps in seconds. Size it up (`db.setProfilingLevel(0); db.system.profile.drop(); db.createCollection("system.profile", {capped:true, size: 256*1024*1024})`) before you rely on it, and turn profiling **off** when you are done: it writes a document per sampled op.

Level 0 with a tuned `slowms` is often better: every slow op still lands in the `mongod` log as `Slow query` JSON containing `planSummary`, `keysExamined`, `docsExamined`, `queryHash`, and — since 4.2 — `queryFramework` and `cpuNanos`. ⚠️ `planSummary: "IXSCAN { ... }"` in the log is the plan **actually used** (cache included); `explain()` may disagree.

**2. Explain it** (§3.5). **3. Index it** — with an explicit `name`, an explicit `commitQuorum`, off-peak.

**4. Verify.** Re-run `explain("executionStats")` and confirm `totalDocsExamined ≈ nReturned` and no `SORT`. Then confirm the *cached* plan changed:

```js
db.orders.find({ status: "shipped", region: "eu-west", total: { $gte: 100 } })
         .sort({ createdAt: -1 }).limit(50).explain().queryPlanner.planCacheKey;
db.orders.aggregate([{ $planCacheStats: {} }, { $match: { planCacheKey: "D542626C" } }]);
```

**5. Watch.** `$indexStats` should show the new index accumulating ops within minutes. If it does not, the planner is not choosing it — usually a collation mismatch, an unproven partial filter, or a plan-cache entry that has not aged out.

### 3.9 `$text` vs Atlas Search vs vector

`$text` is a stemmed inverted index inside the same WiredTiger store, planned by the same query planner. Atlas Search is a **separate Lucene process (`mongot`) colocated with each node**, kept in sync by tailing the change stream, queried through `$search`/`$searchMeta` as the **first stage** of an aggregation pipeline. It is Atlas-only; there is no self-hosted equivalent.

| Capability | `$text` index | Atlas Search (`$search`) |
|---|---|---|
| Availability | anywhere | **Atlas only** |
| Indexes per collection | 1 | many, independently defined |
| Analyzers | fixed per-language stemming + stopwords | standard, keyword, simple, language, **custom** (char filters, tokenizers, token filters) |
| Fuzzy / typo tolerance | none | `fuzzy: { maxEdits: 1..2, prefixLength }` |
| Autocomplete | none (prefix regex only) | `autocomplete` operator (edgeGram/nGram) |
| Faceting | none | `$searchMeta` with `facet` — counts without a second query |
| Relevance | TF × field weights | BM25, `boost`, `function` scoring, `scoreDetails` |
| Phrase / proximity | exact phrase only | `phrase` with `slop`, `near`, `span` |
| Highlighting | none | yes |
| Sorting | by `textScore` only | by score or any indexed field |
| Consistency | synchronous with the write | **eventual** (change-stream lag, typically sub-second) |
| Vector / semantic | none | `$vectorSearch` (ANN over embeddings, HNSW) |

```js
db.products.aggregate([
  { $search: { index: "products_search", compound: {
      must: [ { text: { query: "mechnical keybord", path: ["title", "description"],
                        fuzzy: { maxEdits: 2, prefixLength: 2 } } } ],
      filter: [ { range: { path: "price", lte: 200 } } ],
      should: [ { text: { query: "wireless", path: "title",
                          score: { boost: { value: 3 } } } } ] } } },
  { $addFields: { relevance: { $meta: "searchScore" } } }, { $limit: 20 } ]);

db.products.aggregate([{ $searchMeta: { index: "products_search",
  facet: { operator: { text: { query: "keyboard", path: "title" } },
           facets: { brandFacet: { type: "string", path: "brand", numBuckets: 10 },
                     priceFacet: { type: "number", path: "price",
                                   boundaries: [0, 50, 100, 200, 500] } } } } }]);
```

🎯 The decision rule: if a product manager has ever said the words "typo", "did you mean", "facet", "autocomplete" or "relevance", `$text` is the wrong tool and no amount of weight-tuning will save it. ⚠️ The trade you accept is eventual consistency — a document written and immediately searched may not be found for a few hundred milliseconds. For read-your-own-writes flows, query by `_id` through the normal path, not through `$search`.


---

## 4. Query Language & the Aggregation Framework

MongoDB has two query languages that share one execution engine: the *find* language (a BSON predicate tree matched against documents) and the *aggregation pipeline* (an ordered list of stages, each a document transformer). They are not alternatives. The pipeline's first `$match` is compiled into exactly the same `CanonicalQuery` a `find` would produce, planned by the same query planner, served by the same index scan; everything after that first cursor stage is pipeline machinery. Once you internalise that, "should I use find or aggregate?" dissolves: use `find` when the answer is documents you already store, use the pipeline when the answer is a computation.

### 4.1 The find language: the semantics people get wrong

#### 4.1.1 Comparison operators and the negation problem

`$eq`, `$gt`, `$gte`, `$lt`, `$lte`, `$in` all translate to *index bounds* — contiguous (or, for `$in`, a finite union of point) intervals in a B-tree. `$ne` and `$nin` translate to the complement of an interval, which in a totally ordered index is `[MinKey, x) ∪ (x, MaxKey]`. That is technically indexable, and the planner will produce it, but it examines nearly every key and fetches nearly every document.

```javascript
db.orders.find({ status: { $ne: "cancelled" } }).explain("executionStats")
// IXSCAN indexBounds: { status: [ "[MinKey, \"cancelled\")", "(\"cancelled\", MaxKey]" ] }
// totalKeysExamined: 41803112   nReturned: 41120004
```

🎯 The interview answer: `$ne`/`$nin` *can* use an index but cannot be **selective**, because selectivity comes from excluding key ranges and negation excludes exactly one. Model positively — store `status: "active"` and query equality — or push the exclusion to write time with a partial index (see section 3, Indexing).

⚠️ `$ne`/`$nin` against arrays negate the *whole field*: `{ tags: { $ne: "beta" } }` excludes documents where *any* element is `"beta"`. There is no "some element is not beta" reading; for that you need `{ tags: { $elemMatch: { $ne: "beta" } } }`.

📐 `$in` with a large list is fine up to a point: when the planner also needs the index to satisfy a sort it "explodes" the `$in` into one index scan per value, but only up to `internalQueryMaxScansToExplode` = **200**. Past 200 values plus a `.sort()`, you get a blocking `SORT` instead — a silent latency cliff. Type ordering also surprises people: BSON compares MinKey < Null < Numbers < String < Object < Array < BinData < ObjectId < Boolean < Date < Timestamp < Regex < MaxKey, and `{age: {$gt: 5}}` never matches `age: "42"`. No coercion, ever. This is the most common cause of "my query returns nothing" after a sloppy ETL wrote numbers as strings.

#### 4.1.2 Logical operators, and how `$or` really plans

`$and` is implicit between sibling keys; you need it explicitly only when a key would repeat (`{price: {$gt: 10, $lt: 50}}` needs no `$and`, but `{$and: [{tags: "a"}, {tags: "b"}]}` does). `$or` is planned as a **union of independent plans**: the planner subplans each clause separately, picks the best plan for each, and feeds an `OR` stage that deduplicates by `RecordId`. In `explain` you see `stage: "SUBPLAN"` at the root over multiple `IXSCAN`s.

🎯 The consequence people miss: **if any single `$or` branch has no usable index, the whole query degrades to a `COLLSCAN`.** Nine indexed branches and one unindexed branch equals a full collection scan. When every branch's index *also* delivers the requested sort order, the planner uses `SORT_MERGE` — a k-way merge that streams in sorted order with no blocking sort. That is worth engineering for: index each branch as `{branchField: 1, sortField: 1}`.

`$nor` is `NOT (a OR b)`. `$not` wraps an *operator expression*, not a value (`{qty: {$not: {$gt: 5}}}` is legal, `{qty: {$not: 5}}` is not). ⚠️ `$not` also matches documents where the field is **missing** — this is how phantom rows appear in exclusion reports.

#### 4.1.3 null vs missing vs `$exists` — the distinction that breaks reports

Three distinct states: field absent; field present with value `null`; field present with a non-null value. `{ cancelledAt: null }` matches the **first two**, plus documents where `cancelledAt` is an array containing `null`.

```javascript
db.subscriptions.find({ cancelledAt: null })                        // absent OR null
db.subscriptions.find({ cancelledAt: { $type: "null" } })           // BSON type 10 only
db.subscriptions.find({ cancelledAt: { $exists: false } })          // absent only
db.subscriptions.find({ cancelledAt: { $exists: true, $ne: null }}) // present and non-null
```

⚠️ `$exists: false` cannot be served efficiently: a normal index stores `null` for a missing field and cannot distinguish the two, so the server must fetch and re-check; against a **sparse** index it cannot use the index at all, because the missing documents are precisely the ones absent from it. If you must query this at scale, store an explicit sentinel. `$type` accepts aliases (`"string"`, `"int"`, `"long"`, `"decimal"`, `"date"`, `"objectId"`, `"array"`, `"null"`, `"binData"`) or numeric codes, with `"number"` as a convenience alias for the four numeric types. `{field: {$type: "array"}}` matches only if the field is *itself* an array — arrays are the one type where the usual "match the element" rule is suspended.

#### 4.1.4 Arrays: the cross-element bug everyone ships once

A dotted path predicate on an array of subdocuments matches if *some element* satisfies it — but each predicate is evaluated independently, against possibly different elements.

```javascript
{ _id: 1, studentId: "s-8812", scores: [ { subject: "math", value: 58 },
                                         { subject: "art",  value: 96 } ] }

db.transcripts.find({ "scores.subject": "math", "scores.value": { $gt: 90 } })  // MATCHES (wrong)
db.transcripts.find({ scores: { $elemMatch: { subject: "math", value: { $gt: 90 } } } })  // no match (right)
```

🎯 `$elemMatch` is not merely correctness sugar; it is the *only* way to get **compound index bounds on a multikey index**. Given `{"scores.subject": 1, "scores.value": 1}` (legal — both paths traverse the same array), the plain two-predicate form can bound only the leading field and must filter the second. With `$elemMatch` on the shared array prefix the planner compounds both bounds. Confirm in `explain`'s `indexBounds`: two tight intervals means you got it, `[MinKey, MaxKey]` on the second field means you did not.

`$all` means "contains all of these" and also accepts `$elemMatch` sub-expressions, where different elements may satisfy different clauses. `$size` takes an exact integer only — for "more than 3 tags", denormalise a `tagCount`; 🔴 `$expr: {$gt: [{$size: "$tags"}, 3]}` works but is a full collection scan on every query. ⚠️ `{"lines.0.sku": "SKU-441"}` is ambiguous by design: it matches array index 0 **or** a literal subfield named `"0"`. And sorting on an array field sorts by the array's **minimum** element ascending, **maximum** descending — almost never what a "sort by tag" UI intends.

#### 4.1.5 Evaluation operators

**`$regex`.** An anchored, case-sensitive, prefix-only regex compiles to index bounds: `/^SKU-44/` becomes `["SKU-44", "SKU-45")`, a range scan. Anything else (`/44/`, `/^SKU-44/i`, `/^(a|b)/`) is a full scan with per-key regex evaluation. 🎯 `$options: "i"` destroys index bounds, full stop; the workarounds are a case-insensitive **collation** on both index and query (strength 1 or 2), or a denormalised `nameLower` field.

**`$expr`** lets you use aggregation expressions inside `find`, including comparing two fields of the same document — impossible otherwise. 📐 Since MongoDB 5.0, `$expr` with `$eq/$lt/$lte/$gt/$gte` on an indexed field can generate index bounds. ⚠️ `$expr` never uses a **multikey** index, and it does not type-bracket: `$expr: {$gt: ["$qty", 5]}` compares across types by BSON order, unlike `{qty: {$gt: 5}}`.

```javascript
db.invoices.find({ $expr: { $gt: ["$amountPaid", "$amountDue"] } })
// $jsonSchema is the same dialect as collection validators — run it as a query first:
db.customers.find({ $nor: [ { $jsonSchema: schema } ] })   // documents that WOULD fail validation
```

`$mod` (`{qty: {$mod: [4, 0]}}`) is a pure filter, never bounds. `$where` (JavaScript predicate) is deprecated — `$expr` and `$function` supersede it. **`$text`** requires the single per-collection text index; only one `$text` per query, it must sit in the **first** `$match` of a pipeline, it cannot be inside `$or` with a non-text clause or inside `$elemMatch`, and relevance is exposed only through `{score: {$meta: "textScore"}}` (sorting on which is a blocking sort). For real search — analyzers, synonyms, fuzzy, faceting — use Atlas `$search` (4.9).

#### 4.1.6 Bitwise and geospatial

`$bitsAllSet`, `$bitsAnySet`, `$bitsAllClear`, `$bitsAnyClear` take a bitmask, a position array, or BinData. They never produce index bounds — they are filters over a candidate set you must narrow some other way. Still the right tool for compact permission/feature-flag masks.

Geospatial splits into `2dsphere` (GeoJSON, spherical — the one you want) and legacy `2d`. `$geoWithin` and `$geoIntersects` are ordinary indexable predicates usable anywhere. `$near`/`$nearSphere` are *implicitly sorted* and therefore illegal inside `$or`, `$elemMatch`, or a non-first `$match`; in a pipeline you use `$geoNear`, which must be the **first stage**, requires a geo index, and writes distance into `distanceField`.

```javascript
db.stores.createIndex({ location: "2dsphere" })
db.stores.aggregate([
  { $geoNear: { near: { type: "Point", coordinates: [-73.9857, 40.7484] }, spherical: true,
                distanceField: "metersAway", maxDistance: 2000, query: { open24h: true } } },
  { $limit: 10 } ])
```

### 4.2 The aggregation execution model

#### 4.2.1 Streaming vs blocking

Documents flow one at a time from stage to stage. A **streaming** stage (`$match`, `$project`, `$addFields`, `$unwind`, `$limit`, `$skip`, `$replaceRoot`, `$redact`, `$lookup`) emits output as soon as it has input. A **blocking** stage must consume its *entire* input before emitting anything: `$sort`, `$group`, `$bucket`, `$bucketAuto`, `$facet`, `$setWindowFields`, `$sortByCount`, `$count`, `$densify`. Blocking stages are where latency, memory and spilling live.

| Stage | Blocking? | Memory bound | Notes |
|---|---|---|---|
| `$match`, `$project`, `$set`, `$unwind`, `$limit` | no | O(1) | pure streaming |
| `$sort` | yes | 100 MB | becomes bounded top-k if followed by `$limit` |
| `$group` | yes | 100 MB | per-accumulator memory tracked separately |
| `$setWindowFields` | yes | 100 MB | **per partition** |
| `$bucket` / `$bucketAuto` | yes | 100 MB | `$bucketAuto` buffers to size the buckets |
| `$facet` | yes | 100 MB per sub-pipeline | duplicates the input stream |
| `$graphLookup` | yes | 100 MB | ignores `allowDiskUse` through 7.x |
| `$lookup` | no (per doc) | — | but each output doc must stay under 16 MB |

📐 **100 MB** is the per-stage limit (`internalQueryMaxBlockingSortMemoryUsageBytes`, `internalDocumentSourceGroupMaxMemoryBytes`). 📐 **16 MB** is the hard BSON limit on any single document *at any point* in the pipeline — a `$group` with `$push` over a million events dies with `BSONObjectTooLarge` long before it reaches 100 MB of total state.

📐 Version behaviour that changes decisions: through 5.x, exceeding 100 MB threw `QueryExceededMemoryLimitNoDiskUseAllowed` unless you passed `allowDiskUse: true`. **From 6.0** the server parameter `allowDiskUseByDefault` defaults to `true`, so blocking stages spill automatically and you must pass `allowDiskUse: false` to *forbid* it. MongoDB 8.0 broadened spilling (including `$graphLookup` and the SBE `$group`/`$lookup` implementations), moved spill storage onto WiredTiger temporary tables, and surfaces it in `explain` as `usedDisk`, `spills`, `spilledBytes`, `spilledDataStorageSize`.

🔴 Spilling is not free — it is write amplification on the same volume serving your working set, competing with WiredTiger checkpoints. A pipeline that spills 4 GB at 09:00 shows up as a p99 spike on unrelated collections. Fix the pipeline; do not celebrate that it "still works".

#### 4.2.2 The optimizations the server applies for you

Before execution the server rewrites your pipeline. The ones that matter:

- **Predicate pushdown / `$match` coalescing**: adjacent `$match`es merge into one `$and`; a `$match` moves *ahead of* `$project`, `$addFields`, `$unwind`, `$redact`, `$sort` provided it does not reference a computed field; a `$match` after `$group` that only touches `_id` sub-fields is pushed **before** the `$group`. 🎯 That is why `$match` on a group key is free and `$match` on an aggregated value (`total > 500`) is not — the latter cannot move and must consume the whole group.
- **`$sort` + `$limit` fusion** into a bounded top-k sort holding only `k` documents (with `$skip` in between, `k = skip + limit`). `$skip`+`$skip` and `$limit`+`$limit` also merge.
- **Projection / dependency pushdown**: the server computes the field set the pipeline actually needs and pushes it into the `$cursor` stage so WiredTiger returns less. A 40 KB document with a 38 KB `rawPayload` you never reference costs far less — unless you use `$$ROOT`, `$function`, or a dynamic `$replaceRoot`, which defeat the analysis.
- **`$lookup` + `$unwind` fusion**: an immediately following `$unwind` on the `as` field means the intermediate array is never materialised — critical when a join key matches 100k foreign documents.
- **`$sort` absorption into an index**: if an index provides the order, the `SORT` stage disappears entirely. `$match` inside `$lookup` sub-pipelines is likewise pushed into the foreign query.

#### 4.2.3 Reading the optimized pipeline

`explain` shows the pipeline **after** rewriting — that is the whole point of running it: `db.orders.explain("executionStats").aggregate(pipeline, { allowDiskUse: true })`. What to look at, in order:

1. `stages[0].$cursor.queryPlanner.winningPlan` — `IXSCAN` or `COLLSCAN`? Which index?
2. `stages[0].$cursor.executionStats`: `totalKeysExamined`, `totalDocsExamined`, `nReturned`. 🎯 A healthy first stage has `totalDocsExamined ≈ nReturned`; a ratio above ~10:1 means the index is not selective enough for this pipeline.
3. Does a `SORT` exist that you did not ask for? `$setWindowFields` and some `$group` plans insert one. Check `usedDisk`, `spills`, `totalDataSizeSortedBytesEstimate`.
4. `$group`'s `maxAccumulatorMemoryUsageBytes` — how close to 100 MB you actually ran.
5. `explainVersion`: `"1"` is the classic engine, `"2"` is the slot-based engine (SBE). 📐 Since 7.0 the default `internalQueryFrameworkControl` is `trySbeRestricted` — SBE only for `$group`/`$lookup`-bearing pipelines, classic otherwise; `forceClassicEngine` is the emergency lever when an SBE plan regresses.
6. On sharded clusters, `splitPipeline` names which stages ran on the shards and which on the merging node. 🎯 Everything after the split runs on **one** node — usually why a pipeline that is fast on one shard is slow on twelve (see section 6, Sharding).

### 4.3 The stages, with the details that bite

#### 4.3.1 Reshaping

`$project` is inclusion-or-exclusion (no mixing, except excluding `_id`) and doubles as an expression evaluator. `$addFields` (alias `$set`, 4.2+) adds without dropping; `$unset` (4.2+) drops; `$replaceWith` (4.2 alias of `$replaceRoot`) promotes a subdocument to the top. Prefer `$set`/`$unset` — `$project` inclusion lists rot as documents gain fields. `$$REMOVE` omits a field conditionally: `{ discountCode: { $cond: ["$isPromo", "$discountCode", "$$REMOVE"] } }`.

`$unwind` turns one document with an N-element array into N documents. Two options are non-optional in production: `preserveNullAndEmptyArrays: true` (otherwise documents with a missing or empty array **vanish** — this is how "our revenue report is 8% low" happens) and `includeArrayIndex: "lineNo"` when position matters.

#### 4.3.2 Grouping and accumulators

`$group` builds a hash table keyed by `_id` (a document, an expression, or `null` for a grand total). Accumulators: `$sum`, `$avg`, `$min`, `$max`, `$first`/`$last` (meaningful only after a `$sort`), `$push`, `$addToSet`, `$stdDevPop`, `$stdDevSamp`, `$mergeObjects`, `$count` (5.0), the N-family `$firstN`/`$lastN`/`$minN`/`$maxN`/`$top`/`$topN`/`$bottom`/`$bottomN` (5.2), and `$percentile`/`$median` (7.0, `method: "approximate"` — a t-digest).

🎯 `$topN` replaced a generation of ugly `$sort`+`$group`+`$slice` pipelines. "Top 3 orders per customer" is now one stage:

```javascript
{ $group: { _id: "$customerId",
            biggest: { $topN: { n: 3, sortBy: { total: -1 }, output: ["$_id", "$total", "$placedAt"] } } } }
```

🔴 `$push`/`$addToSet` are unbounded, and `$addToSet` also holds a hash set per group. A `$group` over 2M groups each accumulating fifty 200-byte subdocuments is 20 GB of pipeline state: it spills, then it crawls, then one group exceeds 16 MB and the job dies at minute 40.

#### 4.3.3 Joins: `$lookup` and `$graphLookup`

`$lookup` is a **nested-loop join** — for each input document it runs a query against the foreign collection. Three forms:

```javascript
// 1. equality join
{ $lookup: { from: "products", localField: "lines.sku", foreignField: "_id", as: "product" } }

// 2. correlated sub-pipeline (3.6+): multiple join conditions, arbitrary stages
{ $lookup: { from: "inventory", let: { sku: "$lines.sku", wh: "$warehouseId" },
             pipeline: [ { $match: { $expr: { $and: [ { $eq: ["$sku", "$$sku"] },
                                                      { $eq: ["$warehouseId", "$$wh"] } ] } } },
                         { $project: { onHand: 1, _id: 0 } } ], as: "stock" } }

// 3. concise correlated form (5.0+): localField/foreignField AND pipeline together
{ $lookup: { from: "products", localField: "lines.sku", foreignField: "_id",
             pipeline: [ { $project: { _id: 0, category: { $arrayElemAt: ["$categoryPath", 0] } } } ],
             as: "product" } }
```

📐 **Index the `foreignField`.** Without it every input document triggers a collection scan of the foreign collection: 1M inputs × a 500k-document scan is 5×10¹¹ document visits, which is what "the aggregation hangs" actually means. Since 5.0 the SBE `explain` reports the join strategy:

| Strategy | Chosen when | Cost |
|---|---|---|
| `IndexedLoopJoin` | index exists on `foreignField` | O(n · log m) — the only acceptable one on a hot path |
| `HashJoin` | no index, `allowDiskUse: true`, foreign side fits | O(n + m), builds the whole hash table in memory/spill |
| `NestedLoopJoin` | no index, no disk use | O(n · m) 🔴 |

⚠️ Sharding: before 5.1 the `from` collection could **not** be sharded; from 5.1 it can, but the sub-query is dispatched per-document across the cluster, which is frequently worse than duplicating the data. `$out`/`$merge` are not allowed inside a `$lookup` sub-pipeline.

`$graphLookup` does recursive traversal — org charts, category trees, reply threads, dependency graphs:

```javascript
db.employees.aggregate([
  { $match: { _id: "emp-1042" } },
  { $graphLookup: { from: "employees", startWith: "$managerId", connectFromField: "managerId",
      connectToField: "_id", as: "reportingChain", maxDepth: 8, depthField: "level",
      restrictSearchWithMatch: { active: true } } },
  { $set: { chain: { $sortArray: { input: "$reportingChain", sortBy: { level: 1 } } } } } ])
```

📐 `maxDepth: 0` means "one hop". Always set it — an accidental cycle without `maxDepth` is bounded only by the 100 MB limit. ⚠️ Through 7.x `$graphLookup` **ignores** `allowDiskUse` and hard-fails at 100 MB; index `connectToField` or every hop re-scans.

#### 4.3.4 Multi-branch and bucketing

`$facet` runs several sub-pipelines over the *same* input stream in one pass — one scan, many answers. 🎯 The catch: **only the stages before `$facet` can use an index**; each sub-pipeline starts from the already-materialised stream. Put your selective `$match` (and any index-satisfied `$sort`) before the `$facet`, never inside it. Sub-pipelines may not contain `$facet`, `$out`, `$merge`, `$geoNear`, `$collStats`, `$indexStats`, or `$planCacheStats`.

`$bucket` takes explicit ascending `boundaries` of one type plus a `default` — ⚠️ without `default`, an out-of-range value is a **fatal error**, not a skipped document. `$bucketAuto` picks boundaries to equalise population, optionally snapped to a `granularity` (`"R20"`, `"1-2-5"`, `"POWERSOF2"`, `"E12"`, …) so axis labels are human-readable. `$sortByCount: "$category"` is exactly `$group` by that expression with `count: {$sum: 1}` then `$sort: {count: -1}`.

#### 4.3.5 Output stages: `$out` vs `$merge`

| | `$out` | `$merge` |
|---|---|---|
| Semantics | replace the entire target collection | per-document upsert |
| Atomicity | builds a temp collection, then renames | none across documents |
| Target may be sharded / may be the source | no / no | yes / yes |
| Incremental | no | yes — this is the point |
| Allowed in a transaction | no | no |

`$merge` is the materialized-view engine:

```javascript
{ $merge: { into: { db: "analytics", coll: "daily_metrics" },
            on: ["day", "tenantId", "metric"],   // requires a UNIQUE index on these fields
            whenMatched: "replace",              // replace | keepExisting | merge | fail | [pipeline]
            whenNotMatched: "insert" } }         // insert | discard | fail
```

📐 The `on` fields **must** be backed by a unique index on the target (only `_id` is exempt) or the stage errors immediately. The pipeline form of `whenMatched` gives read-modify-write with `$$new` bound to the incoming document: `whenMatched: [{ $set: { events: { $add: ["$events", "$$new.events"] }, updatedAt: "$$NOW" } }]`. ⚠️ That additive form is **not idempotent** — re-running a window double-counts. See 4.5(c) for the pattern that is.

#### 4.3.6 Set, sample, and utility stages

`$unionWith` (4.4+) is SQL's `UNION ALL` — **no deduplication** — and the sub-collection may carry its own pipeline. `$documents` (5.1+) injects literal documents and must be the first stage of a collectionless `db.aggregate()` or live inside `$unionWith`/`$lookup`. Together they are how you join against a constant list and how you unit-test expressions:

```javascript
db.aggregate([
  { $documents: [ { region: "emea", target: 480000 }, { region: "amer", target: 910000 } ] },
  { $lookup: { from: "revenue_by_region", localField: "region", foreignField: "_id", as: "actual" } },
  { $set: { attainment: { $round: [ { $divide: [ { $first: "$actual.total" }, "$target" ] }, 3 ] } } } ])
```

`$sample` has two implementations and the difference is a factor of a thousand. 📐 If `$sample` is the **first** stage, `N` is **under 5%** of the collection, and the collection holds **more than 100** documents, the server uses WiredTiger's pseudo-random cursor — O(N). Violate any condition and it assigns `$rand` to every document and runs a top-k sort — O(collection). Check `explain` for `MULTI_ITERATOR` (fast) versus `SORT` (slow).

`$redact` walks the document tree evaluating an expression returning `$$DESCEND`, `$$PRUNE`, or `$$KEEP` — per-field, per-level access control in one stage. `$collStats`, `$indexStats`, `$planCacheStats` must be first and are diagnostic (see section 7). `$count: "matching"` is sugar for `$group` + `$project`.

#### 4.3.7 `$setWindowFields`, `$densify`, `$fill`

`$setWindowFields` (5.0+) is SQL's `OVER (PARTITION BY … ORDER BY … ROWS/RANGE BETWEEN …)`.

```javascript
{ $setWindowFields: { partitionBy: "$accountId", sortBy: { postedAt: 1 }, output: {
    runningBalance: { $sum: "$amount", window: { documents: ["unbounded", "current"] } },
    trailing7d:     { $avg: "$amount", window: { range: [-7, 0], unit: "day" } },
    prevAmount:     { $shift: { output: "$amount", by: -1, default: 0 } },
    rankInAccount:  { $denseRank: {} },
    rowNumber:      { $documentNumber: {} } } } }
```

`documents` windows count rows; `range` windows use the `sortBy` value and require `unit` for dates. Operators include `$rank`, `$denseRank`, `$documentNumber`, `$shift`, `$derivative`, `$integral`, `$expMovingAvg`, `$locf`, `$linearFill`, plus every `$group` accumulator. ⚠️ `$rank`/`$denseRank`/`$documentNumber` take `{}` and reject a `window`. 📐 The 100 MB limit applies **per partition**, so `partitionBy: null` over a large collection is the failure mode.

`$densify` (5.1) manufactures the missing rows in a series — the fix for "my chart has gaps on days with no orders" — and `$fill` (5.3) then populates values via `value`, `method: "linear"`, or `method: "locf"`:

```javascript
{ $densify: { field: "day", partitionByFields: ["tenantId"],
              range: { step: 1, unit: "day", bounds: [ISODate("2026-06-01"), ISODate("2026-07-01")] } } },
{ $fill: { partitionBy: "$tenantId", sortBy: { day: 1 },
           output: { revenue: { value: 0 }, activeUsers: { method: "locf" } } } }
```

### 4.4 Expression operators worth mastering

Control flow: `$cond: [test, then, else]`, `$switch: {branches: [{case, then}, …], default}`, `$ifNull: [expr, fallback]` (variadic since 5.0). Use `$switch` past two branches — nested `$cond` is unreadable and no faster.

Strings: `$concat`, `$toLower`/`$toUpper`, `$trim`/`$ltrim`/`$rtrim`, `$split`, `$substrCP` (⚠️ `$substrBytes` will slice a UTF-8 character in half and emit invalid data), `$strLenCP`, `$replaceAll`, and the `$regexFind`/`$regexFindAll`/`$regexMatch` family. `$regexFind` returns `{match, idx, captures}`, which makes it a parser: `{ $set: { source: { $first: { $getField: { field: "captures", input: { $regexFind: { input: "$landingUrl", regex: /utm_source=([a-z0-9_-]+)/i } } } } } } }`.

Dates (mostly 5.0+): `$dateTrunc` (bucket to `unit`/`binSize` with `timezone` and `startOfWeek`), `$dateAdd`/`$dateSubtract`, `$dateDiff`, `$dateToParts`/`$dateFromParts`, `$dateToString`/`$dateFromString`, `$toDate`. 🎯 Always pass `timezone` explicitly — IANA names like `"America/New_York"` are DST-aware, `"+05:30"` is a fixed offset. Grouping revenue by UTC month and by local month give different numbers, and finance will find out.

Arrays: `$map`, `$filter` (with `limit` since 5.2), `$reduce` (with `$$value`/`$$this`), `$zip`, `$slice`, `$arrayElemAt`, `$first`/`$last`, `$size`, `$in`, `$indexOfArray`, `$concatArrays`, `$reverseArray`, `$sortArray` (5.2), `$arrayToObject`/`$objectToArray`, and the set operators `$setUnion`/`$setIntersection`/`$setDifference`/`$setIsSubset`.

```javascript
{ $set: {
    orderTotal: { $reduce: { input: "$lines", initialValue: NumberDecimal("0"),
                             in: { $add: ["$$value", { $multiply: ["$$this.qty", "$$this.unitPrice"] }] } } },
    backordered: { $filter: { input: "$lines", as: "l", cond: { $lt: ["$$l.onHand", "$$l.qty"] } } } } }
```

Type conversion: `$convert` with `to`, `onError`, `onNull` is the only safe form. `$toInt`/`$toDouble`/`$toDecimal`/`$toDate`/`$toObjectId`/`$toString` are shorthands **without** error handling — one bad row aborts the entire pipeline. 🎯 Use `NumberDecimal` for money: `double` is binary floating point, and summing 3M order lines in `double` drifts non-deterministically across shard merge orders.

`$let` scopes intermediates (`{$let: {vars: {net: {$subtract: ["$gross","$tax"]}}, in: {$divide: ["$$net","$gross"]}}}`). `$getField`/`$setField` (5.0) are the only way to touch field names containing dots or starting with `$` — common in captured third-party payloads. `$rand` returns a uniform double in [0,1) for sampling in a non-first stage.

🔴 `$function` and `$accumulator` (4.4+) run JavaScript in an embedded interpreter **once per document**. They defeat SBE, defeat projection pushdown, cannot be optimized or pushed down, and serialise BSON↔JS on every call — routinely 20–100× the cost of the equivalent native expression. They need `security.javascriptEnabled` and are unavailable on Atlas shared tiers. Legitimate use: a genuinely irreducible algorithm over already-narrowed data. Illegitimate use: string formatting.

### 4.5 Three worked pipelines

#### (a) Revenue by month and category — `$lookup` + `$facet`

`orders` holds 42.1M documents averaging 1.9 KB with 3.4 lines each; `products` holds 312k with the SKU as `_id`, so the join index is free.

```javascript
// orders
{ orderId: "ORD-9931844", customerId: "cust-77120", status: "delivered",
  placedAt: ISODate("2026-03-14T18:22:07Z"),
  lines: [ { sku: "SKU-441-BLK", qty: 2, unitPrice: NumberDecimal("38.50") },
           { sku: "SKU-902-RED", qty: 1, unitPrice: NumberDecimal("119.00") } ] }
// products
{ _id: "SKU-441-BLK", title: "Trail Runner 2", categoryPath: ["footwear","running"], brand: "Kestrel" }
```

```javascript
db.orders.createIndex({ status: 1, placedAt: 1 });   // the index that makes this fast

db.orders.aggregate([
  { $match: { status: { $in: ["paid", "shipped", "delivered"] },
              placedAt: { $gte: ISODate("2026-01-01"), $lt: ISODate("2026-07-01") } } },
  { $project: { placedAt: 1, lines: 1 } },                      // drop 1.4 KB of shipping/audit
  { $unwind: "$lines" },
  { $lookup: { from: "products", localField: "lines.sku", foreignField: "_id",
               pipeline: [ { $project: { _id: 0, category: { $arrayElemAt: ["$categoryPath", 0] } } } ],
               as: "product" } },
  { $unwind: { path: "$product", preserveNullAndEmptyArrays: true } },
  { $set: { lineRevenue: { $multiply: ["$lines.qty", "$lines.unitPrice"] },
            month: { $dateTrunc: { date: "$placedAt", unit: "month", timezone: "America/New_York" } },
            category: { $ifNull: ["$product.category", "uncategorised"] } } },
  { $facet: {
      byMonthCategory: [ { $group: { _id: { month: "$month", category: "$category" },
                                     revenue: { $sum: "$lineRevenue" }, units: { $sum: "$lines.qty" } } },
                         { $sort: { "_id.month": 1, revenue: -1 } } ],
      topSkus:         [ { $group: { _id: "$lines.sku", revenue: { $sum: "$lineRevenue" } } },
                         { $sort: { revenue: -1 } }, { $limit: 20 } ],
      grandTotal:      [ { $group: { _id: null, revenue: { $sum: "$lineRevenue" }, lines: { $sum: 1 } } } ] } }
], { allowDiskUse: true, comment: "finance/monthly-revenue-v3" })

// { byMonthCategory: [ { _id: { month: ISODate("2026-01-01T05:00:00Z"), category: "footwear" },
//                        revenue: NumberDecimal("1841002.50"), units: 21094 }, … ],
//   topSkus: [ { _id: "SKU-902-RED", revenue: NumberDecimal("288119.00") }, … ],
//   grandTotal: [ { _id: null, revenue: NumberDecimal("11904733.25"), lines: 10583114 } ] }
```

The `$match` selects 3.11M orders with `totalKeysExamined: 3114882` and `totalDocsExamined: 3114882` — a ratio of 1.0, so the index is doing its job. `$unwind` produces 10.58M line documents. The early `$project` matters: 3.11M × 1.4 KB = **4.3 GB** of BSON that is never built. The `$lookup` runs as `IndexedLoopJoin` against `_id` (10.58M probes, ~9 s of the 41 s total). 🎯 `$facet` collapses three aggregations into one scan; without it you would read 3.11M orders three times. Peak `$group` memory 61 MB, no spill. ⚠️ Note `preserveNullAndEmptyArrays: true` — a SKU deleted from the catalog would otherwise silently delete its revenue.

#### (b) Sessionization and funnel — `$setWindowFields`

`events` holds 2.1B documents, 480M in the analysed month: `{ tenantId: "acme", userId: "u-88213", ts: ISODate("2026-06-14T09:02:11.441Z"), name: "product_view", deviceId: "d-41" }`.

```javascript
db.events.createIndex({ tenantId: 1, userId: 1, ts: 1 });   // partition order, for free

db.events.aggregate([
  { $match: { tenantId: "acme", ts: { $gte: ISODate("2026-06-01"), $lt: ISODate("2026-07-01") },
              name: { $in: ["session_start","product_view","add_to_cart","checkout_start","purchase"] } } },
  { $setWindowFields: { partitionBy: "$userId", sortBy: { ts: 1 },
      output: { prevTs: { $shift: { output: "$ts", by: -1 } } } } },
  { $set: { gapSec: { $ifNull: [ { $dateDiff: { startDate: "$prevTs", endDate: "$ts", unit: "second" } }, 99999 ] } } },
  { $set: { isNewSession: { $cond: [ { $gt: ["$gapSec", 1800] }, 1, 0 ] } } },
  { $setWindowFields: { partitionBy: "$userId", sortBy: { ts: 1 },
      output: { sessionSeq: { $sum: "$isNewSession", window: { documents: ["unbounded", "current"] } } } } },
  { $group: { _id: { userId: "$userId", sessionSeq: "$sessionSeq" },
              startedAt: { $min: "$ts" }, endedAt: { $max: "$ts" },
              steps: { $addToSet: "$name" }, eventCount: { $sum: 1 } } },
  { $group: { _id: null, sessions: { $sum: 1 },
      viewed:    { $sum: { $cond: [ { $in: ["product_view",   "$steps"] }, 1, 0 ] } },
      carted:    { $sum: { $cond: [ { $in: ["add_to_cart",    "$steps"] }, 1, 0 ] } },
      checkout:  { $sum: { $cond: [ { $in: ["checkout_start", "$steps"] }, 1, 0 ] } },
      purchased: { $sum: { $cond: [ { $in: ["purchase",       "$steps"] }, 1, 0 ] } },
      medianDurationSec: { $median: { method: "approximate",
        input: { $dateDiff: { startDate: "$startedAt", endDate: "$endedAt", unit: "second" } } } } } },
  { $set: { cartRate:     { $round: [ { $divide: ["$carted",    "$viewed"] }, 4 ] },
            checkoutRate: { $round: [ { $divide: ["$checkout",  "$carted"] }, 4 ] },
            purchaseRate: { $round: [ { $divide: ["$purchased", "$checkout"] }, 4 ] } } }
], { allowDiskUse: true })

// { sessions: 4128877, viewed: 3901220, carted: 1104882, checkout: 622011, purchased: 401998,
//   medianDurationSec: 214, cartRate: 0.2832, checkoutRate: 0.563, purchaseRate: 0.6463 }
```

🎯 The index choice is the whole trick. `{tenantId: 1, userId: 1, ts: 1}` does **not** tighten the `ts` predicate — `userId` sits between them, so `ts` is filtered, not bounded, and `totalKeysExamined` is 61M for 18.4M returned. But it delivers documents already ordered by `(userId, ts)`, exactly `partitionBy` + `sortBy`, so `$setWindowFields` streams. Swap to `{tenantId: 1, ts: 1}` and keys examined drop to 18.4M — but the plan gains a blocking `SORT` over 18.4M documents (~7 GB), it spills, and runtime goes from 96 s to 11 minutes. Fewer keys examined is not always faster.

To verify, run `explain("executionStats")` and check the stage list: you want **no** `SORT` before `$_internalSetWindowFields` (what `$setWindowFields` is renamed to after optimization) and `usedDisk: false`. ⚠️ The second `$setWindowFields` exists only because `isNewSession` is produced by the first — a `$setWindowFields` cannot reference a field created in its own `output`.

#### (c) Incremental rollup with `$merge`, run on a schedule

```javascript
db.getSiblingDB("analytics").daily_metrics.createIndex(
  { day: 1, tenantId: 1, metric: 1 }, { unique: true, name: "merge_key" });
```

```javascript
const LATE_ARRIVAL_HOURS = 6;

async function rollup(db, watermark) {
  const from = new Date(watermark.getTime() - LATE_ARRIVAL_HOURS * 3600_000);
  const to   = new Date(Date.now() - 60_000);            // never include the current minute

  await db.collection("events").aggregate([
    { $match: { ts: { $gte: from, $lt: to } } },
    { $group: { _id: { day: { $dateTrunc: { date: "$ts", unit: "day", timezone: "UTC" } },
                       tenantId: "$tenantId", metric: "$name" },
                events: { $sum: 1 }, users: { $addToSet: "$userId" } } },
    { $set: { day: "$_id.day", tenantId: "$_id.tenantId", metric: "$_id.metric",
              uniqueUsers: { $size: "$users" }, computedAt: "$$NOW" } },
    { $unset: ["_id", "users"] },
    { $merge: { into: { db: "analytics", coll: "daily_metrics" },
                on: ["day", "tenantId", "metric"],
                whenMatched: "replace",        // idempotent: full recompute of the window
                whenNotMatched: "insert" } }
  ], { allowDiskUse: true, maxTimeMS: 900_000, comment: "rollup/daily_metrics" }).toArray();

  await db.collection("rollup_state").updateOne(
    { _id: "daily_metrics" }, { $set: { watermark: to } }, { upsert: true });
}
```

🎯 The design point: **recompute an overlapping window and `replace`, rather than incrementally `$add`.** Replace is idempotent — crash halfway, re-run, same answer. The additive `whenMatched` pipeline double-counts on any retry, and no transaction wraps the rollup to save you. The `LATE_ARRIVAL_HOURS` overlap is what makes replace *correct* for events that land after their timestamp. ⚠️ `$merge` is per-document upsert and is **not** atomic across the result set: a dashboard reading `daily_metrics` mid-run sees a partial update. If that matters, merge into a staging collection and rename, or add a `generation` field readers filter on. 🔴 `$addToSet` for `uniqueUsers` is the cost centre — a tenant with 4M daily actives holds 4M strings in one group; past a few hundred thousand, switch to HLL-style sketches computed in the app. Real numbers: 71M events in a 30-hour window, 14.2k output documents, 5m12s wall clock, 340 MB peak with spilling.

### 4.6 Aggregation performance rules that actually pay

1. **`$match` first, always.** The first stage is the only one the planner can turn into an index scan. Anything you can move up, move up.
2. **`$limit` as early as correctness allows**, always paired with `$sort` for top-k — the fusion turns unbounded memory into `k` documents.
3. **Project away large fields before `$group`/`$sort`.** Blocking memory is documents × document size; dropping a 30 KB blob before a sort over 500k documents is 15 GB versus 400 MB.
4. **Index the leading `$match` *and* any `$sort` preceding a blocking stage.** A sort satisfied by an index costs nothing; one that is not is the most expensive thing in your pipeline.
5. **`$lookup` is a join in a database with no join optimizer.** Index the `foreignField`. On hot request paths prefer embedding (see section 2), a denormalised copy, or `$lookup` applied only to the ≤ 50 documents left after `$limit` — join *after* pagination, never before.
6. **Blocking stage count is your latency budget.** Two `$group`s means two full materialisations; `$facet` collapses N scans into one; `$setWindowFields` collapses a self-join into one.
7. **Precompute when the query shape is fixed and freshness in minutes is acceptable.** A `$merge` rollup every 5 minutes turns a 40-second dashboard query into a 3 ms `find`. This is almost always right for analytics users look at repeatedly.
8. **Watch pipeline-induced fan-out**: `$unwind` on a 200-element array multiplies document count by 200 for every later stage. Filter arrays with `$elemMatch` early, `$unwind` late.
9. 📐 A pipeline is capped at **1000 stages** (5.0+). If you are generating stages in a loop and approaching that, you are writing a query compiler and should stop.

### 4.7 map-reduce is dead

`mapReduce` was **deprecated in MongoDB 5.0**. It runs JavaScript per document, cannot use the planner beyond its `query` option, parallelises poorly across shards, and is an order of magnitude slower than the equivalent pipeline. Every `mapReduce` translates: `emit(k, v)` → `$group: {_id: k, …}`; the reduce function → a native accumulator; `finalize` → a trailing `$set`/`$project`; `out: {merge: …}` → `$merge`. If a reduce genuinely cannot be expressed with native accumulators, `$accumulator` (4.4+) gives you `init`/`accumulate`/`merge`/`finalize` in JavaScript inside a real pipeline — but re-read the 🔴 in 4.4 first.

### 4.8 Running aggregations from the application

```javascript
const cursor = db.collection("orders").aggregate(pipeline, {
  allowDiskUse: true,
  maxTimeMS: 120_000,
  comment: { app: "reporting-api", tenant: tenantId, traceId },   // any BSON since 4.4
  hint: { status: 1, placedAt: 1 },
  batchSize: 1000,
  readConcern: { level: "majority" },
  readPreference: { mode: "secondaryPreferred", tags: [{ nodeType: "ANALYTICS" }] },
  let: { minTotal: NumberDecimal("100") }      // referenced as $$minTotal (5.0+)
});
for await (const doc of cursor) { /* stream — never .toArray() an unbounded result */ }
```

| Option | What it actually does | When you need it |
|---|---|---|
| `allowDiskUse` | permits/forbids spilling for blocking stages | set `false` on user-facing queries so they fail fast instead of thrashing disk |
| `maxTimeMS` | cooperative deadline checked at interrupt points | **always** on request-triggered work; it is not a hard kill |
| `comment` | tagged into `currentOp`, profiler, slow-query log | the only way to attribute a runaway op to a code path at 3am |
| `hint` | forces an index | when the plan cache picks wrong; query settings (8.0) are the durable fix |
| `batchSize` | documents per `getMore` round trip | large results over WAN; also caps first-batch memory |
| `readConcern` | `local`/`majority`/`snapshot`/`available` | `snapshot` for multi-collection consistency (see section 5) |
| `readPreference` | which node serves it | analytics offload, below |
| `let` | server-side variables | parameterised pipelines without string building |

🎯 `maxTimeMS` is checked at *interrupt points*, not preemptively — a `$function` in a tight JS loop blows straight past it. It covers the `aggregate` plus its `getMore`s, while an idle cursor between `getMore`s is governed by 📐 `cursorTimeoutMillis`, default **600000** (10 minutes). Debugging live: `db.currentOp({ "command.comment.app": "reporting-api" })` → read `opid`, `secs_running`, `planSummary`, `numYields` → `db.killOp(opid)`. Set `db.setProfilingLevel(1, { slowms: 500 })` and query `db.system.profile` on `command.pipeline` for the historical view.

**Analytics against secondaries.** `readPreference: "secondaryPreferred"` moves the scan off the primary — right for reports, wrong for anything read-after-write. Three costs: (1) secondaries apply oplog batches under the same locks readers take, so a 6-minute pipeline measurably affects replication lag; (2) data is stale by that lag — bound it with `maxStalenessSeconds`, 📐 minimum **90**; (3) causal consistency is not automatic — use a session with `causalConsistency: true` if the report must reflect a write you just made. On Atlas, **analytics nodes** are non-voting, never-electable members targeted with `readPreferenceTags: [{nodeType: "ANALYTICS"}]`; they are the correct home for anything that spills.

**Atlas-only search stages.** `$search` and `$vectorSearch` must be the **first** stage; they execute in the separate `mongot` process against Lucene indexes, not WiredTiger, so no MongoDB index is involved. `$search` exposes relevance via `{$meta: "searchScore"}` and facet/aggregate metadata via `$$SEARCH_META`. `$vectorSearch` takes `path`, `queryVector`, `numCandidates` (📐 a good starting point is 10–20× `limit`), `limit`, an optional `filter`, and `exact: true` for brute-force ENN instead of approximate HNSW. Neither exists on self-hosted deployments — plan for that before designing your search UX.

### 4.9 Bulk writes, upserts, and retryable writes

```javascript
const ops = rows.map(r => ({
  updateOne: {
    filter: { tenantId: r.tenantId, externalId: r.externalId },
    update: { $set:         { name: r.name, updatedAt: new Date() },
              $setOnInsert: { createdAt: new Date(), source: "sync-v4" },
              $inc:         { version: 1 } },
    upsert: true } }));
await db.collection("customers").bulkWrite(ops, { ordered: false });
```

📐 `maxWriteBatchSize` is **100,000** operations and the command document is capped at 16 MB (plus a 16 KB overhead allowance); drivers split larger arrays automatically, but each split is a separate round trip. `ordered: false` lets the server continue past errors and parallelise across shards; `ordered: true` stops at the first failure. For a sync job, unordered is 3–10× faster.

**Upsert idempotency requires a unique index on the filter fields.** Without unique `{tenantId: 1, externalId: 1}`, two concurrent upserts both find nothing and both insert — duplicates, silently. With it, one gets `E11000` and you retry, at which point the document exists and the update path runs. ⚠️ A correct upsert loop **must** catch duplicate-key errors and retry once; this is a documented race, not a bug.

**Retryable writes** (`retryWrites=true`, the driver default since 4.2) make a write idempotent across one network blip or failover by attaching an `lsid` + `txnNumber` the server remembers. The rules that matter:

- `insertOne`, `updateOne`, `deleteOne`, `replaceOne`, `findOneAndUpdate`, and `bulkWrite` containing **only** single-document ops are retryable.
- ⚠️ `updateMany` and `deleteMany` are **never** retryable, and one of them inside a `bulkWrite` makes the *entire* batch non-retryable. If mass updates must survive failover, split them into per-`_id` single-document operations driven from a resumable cursor.
- `$inc` is idempotent *only* because of the retryable-write machinery, not inherently. Roll your own application-level retry loop around `$inc` and you will double-count; use `$set` with a computed absolute value, or store a per-attempt idempotency token in the document.
- Retryable writes require a replica set or sharded cluster (a standalone has no oplog to record the token) and are incompatible with `w: 0`.

MongoDB 8.0 added a cluster-level `bulkWrite` command, exposed as `client.bulkWrite()`, accepting operations across **multiple collections and databases** in one round trip — genuinely useful for outbox patterns where you write a domain document and an event document together. 🎯 It is still not atomic across namespaces; it is a batching optimisation, not a consistency one. For atomicity across documents you need a transaction (see section 5).


---

## 5. Replication, Transactions & Consistency

A MongoDB replica set is a Raft-derived state machine replication group with one writable leader and up to 49 followers. Everything in this section — durability, failover, transactions, change streams, causal consistency — is a consequence of two facts: **all writes go through one node's oplog**, and **that oplog is replayed by everyone else asynchronously**. If you hold those two facts in your head, every semantic below is derivable rather than memorized.

### 5.1 What a replica set actually buys you

Three things, in descending order of honesty:

1. **High availability.** Automatic failover in roughly 10–12 seconds. This is the real reason replica sets exist.
2. **Rolling maintenance with zero downtime.** Upgrade binaries, resize disks, rebuild indexes, change OS — one node at a time, stepping down the primary last. This is worth more operationally than most teams realize.
3. **Read scaling.** Heavily qualified. 🎯 Secondaries do not reduce write load — *every* secondary applies *every* write. Adding secondaries to a write-bound cluster makes it worse (more oplog fetchers, more journal I/O per node, nothing shared). Secondary reads are useful for **workload isolation** (analytics, backups, reporting) and **geo-local latency**, not for throughput scaling. Throughput scaling is sharding (see section 6).

What it does *not* buy you: a backup (replication faithfully replicates `deleteMany({})` in milliseconds), and it does not buy you strong consistency for free — you have to ask for it with read/write concern.

### 5.2 Members, topology, and the numbers that constrain it

📐 **50 members maximum; 7 voting members maximum.** Members beyond 7 must be configured `votes: 0` (and a non-voting member must also have `priority: 0`). The 7-vote cap exists because every voting member heartbeats every other voting member — the quorum protocol is O(n²) chatter and Raft-style majorities get slower and more failure-prone as n grows.

| Member config | Can be primary | Votes | Visible to drivers | Typical use |
|---|---|---|---|---|
| Standard (`priority: 1`) | yes | yes | yes | The default. Use three of these. |
| `priority: 0` | no | yes | yes | DR node in a remote region you never want auto-promoted |
| `hidden: true` (implies `priority: 0`) | no | yes | **no** | Backups, ETL source, index experiments |
| `secondaryDelaySecs: N` (requires hidden + priority 0) | no | yes | no | "Oh no" insurance against logical corruption |
| `votes: 0, priority: 0` | no | no | yes | Read-only replicas past the 7-vote limit |
| Arbiter | no | yes | n/a | Almost always a mistake — see below |
| Atlas *analytics node* | no | no | yes (via `nodeType: ANALYTICS` tag) | BI/Charts/Spark isolation. Atlas-only concept; self-hosted equivalent is a hidden or `votes:0` node plus read-preference tags |

```js
rs.initiate({
  _id: "orders-rs",
  members: [
    { _id: 0, host: "mongo-a.use1:27017", priority: 2, tags: { region: "us-east-1", dc: "use1-az1" } },
    { _id: 1, host: "mongo-b.use1:27017", priority: 1, tags: { region: "us-east-1", dc: "use1-az2" } },
    { _id: 2, host: "mongo-c.usw2:27017", priority: 0, tags: { region: "us-west-2", dc: "usw2-az1" } },
    { _id: 3, host: "mongo-bk.use1:27017", priority: 0, hidden: true, secondaryDelaySecs: 3600,
      votes: 1, tags: { workload: "backup" } }
  ],
  settings: {
    electionTimeoutMillis: 10000,
    heartbeatIntervalMillis: 2000,
    heartbeatTimeoutSecs: 10,
    getLastErrorModes: { multiRegion: { region: 2 } }   // custom write-concern mode
  }
})
```

📐 Heartbeats fire **every 2 seconds** to every other member; a member is declared unreachable after **10 seconds** without a response (`heartbeatTimeoutSecs`), and a secondary that hasn't seen a live primary for `electionTimeoutMillis` (**10000 ms**) calls an election.

⚠️ **Arbiters are usually a mistake.** An arbiter votes but stores no data. In a PSA (primary–secondary–arbiter) set, if the one secondary goes down you still have a primary — but you now have *one copy of your data*, `w: "majority"` cannot be satisfied by two nodes when one is an arbiter... actually it can (majority of 3 voters = 2, and the arbiter can't ack a write, so majority requires primary + secondary). So the moment the secondary dies, **every `w:"majority"` write blocks forever**. Worse, WiredTiger must retain every snapshot back to the stalled majority commit point, so cache fills with un-releasable history until the node degrades or OOMs. 🔴 A PSA set with a down secondary is a cache-pressure time bomb, not a degraded-but-fine cluster. MongoDB acknowledges this: 📐 since 5.0 the *implicit default write concern* is `w:"majority"` **except** when arbiters are present and the number of data-bearing voting members is less than or equal to the majority of voting members — in which case it silently becomes `w:1`. That is MongoDB quietly telling you your topology cannot do majority durability. Also note that since 5.0 you can no longer disable majority read concern (`--enableMajorityReadConcern false` was removed), which was the old PSA escape hatch. Use three data-bearing nodes. A third node costs less than the incident.

### 5.3 The oplog

`local.oplog.rs` is a capped collection of **idempotent** operation descriptions. Idempotency is the whole design: a secondary can replay the same entry twice and land in the same state, which is what makes crash recovery and batch application safe.

```js
use local
db.oplog.rs.find().sort({ $natural: -1 }).limit(2).pretty()
```
```js
{
  op: "u", ns: "shop.orders", ui: UUID("..."),
  o: { $v: 2, diff: { u: { status: "SHIPPED", shippedAt: ISODate("2026-07-27T10:15:02Z") } } },
  o2: { _id: ObjectId("66a1...") },
  ts: Timestamp({ t: 1785490502, i: 7 }), t: NumberLong(14),
  v: 2, wall: ISODate("2026-07-27T10:15:02.113Z")
}
```

🎯 Notice what is *not* there: the update was issued as `{ $inc: { shipmentAttempts: 1 } }` in the application, but the oplog records the resulting **absolute value** (or a `$v:2` delta against a known `_id`). Non-idempotent operators are always rewritten into idempotent form. This is also why `updateMany` touching 40,000 documents produces **40,000 oplog entries**, not one. 🔴 A single "small" bulk update can generate hundreds of MB of oplog and blow your replication window.

📐 Default oplog size: **5% of free disk**, floor **990 MB**, ceiling **50 GB**. That default is almost always wrong for a write-heavy system.

The metric that matters is not oplog *size*, it is the **oplog window** — how many hours of history it holds:

```js
rs.printReplicationInfo()
// configured oplog size:   51200MB
// log length start to end: 27331secs (7.59hrs)   <-- THIS number
// oplog first event time:  Sun Jul 27 2026 02:39:31
// oplog last event time:   Sun Jul 27 2026 10:15:02
```

🎯 The oplog window is your real safety margin. It is simultaneously: how long a secondary can be down before it needs a full resync, how long an initial sync is allowed to take, how far back a change stream can resume, and how long a `--oplogReplay`-style PITR restore can reach. 📐 Target **at least 24 hours**, and 48–72h if initial syncs on your data volume take more than a few hours.

Resize online (no restart, since 3.6):
```js
db.adminCommand({ replSetResizeOplog: 1, size: 102400 })   // MB, must run on every member
```
Since 4.4 you can also pin a *time* floor, which is far more useful than a size guess — the oplog will exceed its configured size rather than drop entries younger than this:
```yaml
# mongod.conf
replication:
  oplogSizeMB: 51200
  oplogMinRetentionHours: 48
```
🔴 With `oplogMinRetentionHours` set, a runaway bulk job can grow the oplog until the disk fills. Alert on `db.getReplicationInfo().logSizeMB` versus free space, not just on the window.

**Monitoring lag correctly.** The naive metric — "difference between primary's clock and secondary's last applied optime" — is wrong on idle systems, which is why the primary writes a **no-op oplog entry every 10 seconds** when otherwise idle. Use:

```js
rs.printSecondaryReplicationInfo()
// source: mongo-b.use1:27017
//   syncedTo: Sun Jul 27 2026 10:15:02 GMT+0000
//   0 secs (0 hrs) behind the primary
```
and in monitoring, scrape `rs.status()` and compute per-member `primary.optimeDate - member.optimeDate`. ⚠️ Distinguish the two optimes: `lastAppliedOpTime` (applied to the in-memory/state, satisfies `w:<n>`) versus `lastDurableOpTime` (fsynced to journal, required for `j:true` and for majority-journaled write concern). A node with tiny apply lag but large durable lag has a **disk problem**, and it will stall your `w:"majority"` writes even though it looks healthy. Also watch `metrics.repl.buffer.count` and `metrics.repl.apply.batches` in `db.serverStatus()`; a persistently full apply buffer means the secondary's writer threads (📐 `replWriterThreadCount`, default **16**) cannot keep up with the primary's write rate — usually an I/O ceiling or a secondary with less RAM than the primary.

### 5.4 Initial sync, and what happens when a node falls off the oplog

If a secondary's last applied optime is older than the primary's oldest oplog entry, it can no longer catch up incrementally. It enters `RECOVERING` and stays there. `rs.status()` will show the member in state 3 with `infoMessage: "could not find member to sync from"`. There is no partial recovery: you must resync.

**Logical initial sync** (the default): clone all databases document-by-document from a sync source, build indexes as it goes, then apply all oplog entries generated during the clone. Since 4.4 it will retry through transient network failures for 📐 24 hours (`initialSyncTransientErrorRetryPeriodSeconds = 86400`) instead of restarting from scratch. 🔴 Cost: it is bounded by index build time, not just data transfer — a 2 TB collection with six indexes can take 12+ hours, and your oplog window must exceed that whole duration or the sync fails and restarts.

**File-copy-based initial sync (FCBIS)**, 4.4+, **MongoDB Enterprise / Atlas only**: `initialSyncMethod: fileCopyBased`. It copies WiredTiger data files directly from a sync source, so indexes arrive pre-built. Typically 2–4× faster on index-heavy datasets. ⚠️ It takes a backup cursor on the sync source, which pins WiredTiger history on that node for the duration — never point it at your primary.

The cheap alternative operators forget: **restore from a filesystem snapshot of another secondary**, then let the node catch up from the oplog. If your window is 48h and your snapshot is 2h old, this is minutes instead of hours.

### 5.5 Elections

MongoDB uses **PV1** (`protocolVersion: 1`, mandatory since 4.0), a Raft derivative. Key deviations from textbook Raft: secondaries may replicate from other secondaries (**chained replication**, on by default), and there is a *catch-up phase* after election before the new primary accepts writes.

The sequence when a primary dies:

1. Secondaries stop receiving heartbeats. After 📐 `electionTimeoutMillis` (**10000 ms**) with no reachable primary, an eligible secondary starts a **dry-run election** — it asks peers "would you vote for me?" *without* incrementing the term. This prevents a partitioned node from repeatedly bumping the term and disrupting a healthy majority.
2. If the dry run wins, the candidate increments its **term**, votes for itself, and requests real votes. A voter grants a vote only if the candidate's last oplog entry is at least as recent as its own, and only once per term.
3. With a majority of votes, the candidate becomes primary in the new term. 📐 `settings.catchUpTimeoutMillis` defaults to **-1 (unlimited)** since 4.0 — the new primary first pulls any entries it is missing from the most up-to-date reachable secondary, so writes that reached *some* node are usually preserved even without `w:"majority"`. Then it writes a no-op into the oplog marking the term change and opens for writes.

**Priority takeover:** if a healthy secondary has higher priority than the current primary and is within 10 seconds of it, it forces an election to reclaim primacy. This is how you pin a primary to a preferred data center — and 🎯 it means a flapping high-priority node causes repeated failovers. Set `priority: 0` on nodes you never want to lead rather than relying on being lucky.

⚠️ **Even numbers of voters are strictly worse.** 4 voters need 3 to elect (same fault tolerance as 3 voters needing 2 — one node), but add a partition mode where 2-vs-2 leaves *nobody* with a majority and the whole set goes read-only. 5 voters tolerate 2 failures. Go 3 → 5 → 7, never 2, 4, or 6.

**What clients experience.** The election itself is fast (a vote round is milliseconds); the ~10 s is almost entirely the detection timeout. Modern drivers cut *their* detection latency to near-zero using **streaming SDAM** (awaitable `hello`, server 4.4+ / drivers from 2020) — the server pushes a topology change instead of the driver polling every `heartbeatFrequencyMS` (📐 default **10000 ms**). During the gap, operations queue against `serverSelectionTimeoutMS` (📐 default **30000 ms**) rather than failing instantly.

🎯 The reason failover is *invisible* rather than merely *short* to a correct application is **retryable writes and retryable reads** (§5.11): the driver holds the operation, waits for a new primary, and re-sends it exactly once with the same transaction number. With `retryWrites: true` (default in drivers since 4.2) and `retryReads: true` (default since 4.2), a 12-second failover shows up as a 12-second latency spike on a handful of requests, not as errors. Applications that report errors during failover almost always have `retryWrites=false` in a legacy connection string, or are using non-retryable operations, or have `serverSelectionTimeoutMS` tuned below the election timeout.

### 5.6 Rollback

A primary partitioned from the majority may accept writes that never reach anyone else. When it rejoins and discovers a higher term, it must discard everything after the **common point** with the new primary's history.

Since 4.0 this is **recover-to-a-stable-timestamp**: WiredTiger simply reverts the node to its last stable checkpoint and replays forward, which takes seconds rather than the old refetch-document-by-document approach. The discarded documents are written to BSON files:

```
<dbpath>/rollback/<db>.<collection>/removed.2026-07-27T10-15-02.0.bson
```

📐 `rollbackTimeLimitSecs` defaults to **86400** — if the gap between the common point and the node's last oplog entry exceeds one day, the node refuses to roll back and shuts down, requiring a resync.

⚠️ Those rollback files are a forensic artifact, not a recovery mechanism. Re-applying them blindly resurrects deletes and clobbers newer writes. Treat their existence as an alert: "we acknowledged writes we then lost."

🎯 **If every write used `w:"majority"`, you never have to think about any of this.** A majority-acknowledged write is, by definition, on a majority of voters, and any future primary must contain it. Rollback can only ever discard writes that were acknowledged at `w:1`. This is the single strongest argument for the 5.0 default change.

### 5.7 Write concern in depth

Write concern is `{ w, j, wtimeout }` and it is settable per-operation, per-collection handle, per-database, per-client, or cluster-wide.

- **`w: 1`** — primary acknowledged in memory. Fast. Can be rolled back.
- **`w: <n>`** — n members have applied it. Rarely the right answer; a fixed `n` doesn't track topology changes.
- **`w: "majority"`** — a majority of *voting, data-bearing* members. 📐 Because `settings.writeConcernMajorityJournalDefault` defaults to **true**, `w:"majority"` also implies journal durability on those members — you do not need to add `j:true`.
- **`w: 0`** — fire and forget. The driver doesn't even wait for a network round trip. ⚠️ Not retryable, silently drops duplicate-key and validation errors, and cannot be used in transactions. Only acceptable for genuinely disposable telemetry.
- **Tag sets** — `w: "multiRegion"` resolving via `settings.getLastErrorModes` (the name is a fossil of the removed `getLastError` command) to a rule like `{ region: 2 }`, meaning "acknowledged in at least 2 distinct regions." This is how you get cross-region durability guarantees that `majority` alone can't express.

📐 **`j: true`** forces an fsync of the journal before acknowledging. WiredTiger otherwise flushes the journal every **100 ms** (`storage.journal.commitIntervalMs`), so `j:true` on a low-throughput system costs up to one full flush interval of latency; on a high-throughput system group commit amortizes it heavily.

⚠️ **`wtimeout` does not undo the write.** This is the most misunderstood API in MongoDB. `{ w: "majority", wtimeout: 200 }` means "tell me within 200 ms whether a majority acked." If it times out you get a `WriteConcernError` — but the write **is already committed on the primary** and will almost certainly replicate a moment later. There is no rollback. Code that catches the timeout and retries the insert creates duplicates; code that treats it as a failure and tells the user "payment failed" is lying. Handle it as *unknown*, and make the operation idempotent (deterministic `_id`, or an upsert on a business key).

```js
await db.collection("payments").insertOne(
  { _id: idempotencyKey, orderId, amountMinor: 4999, currency: "EUR", state: "AUTHORIZED" },
  { writeConcern: { w: "majority", wtimeout: 5000 } }
);
```

Cluster-wide default (4.4+), so you don't depend on every service's connection string:
```js
db.adminCommand({
  setDefaultRWConcern: 1,
  defaultWriteConcern: { w: "majority", wtimeout: 10000 },
  defaultReadConcern: { level: "majority" }
})
db.adminCommand({ getDefaultRWConcern: 1 })
```

| Requirement | Write concern | Survives primary crash | Survives loss of a majority | Typical added latency (3-node, same region, NVMe) |
|---|---|---|---|---|
| Metrics you can lose | `{ w: 0 }` | no | no | ~0 ms (no round trip) |
| Cache-like data | `{ w: 1 }` | no (in-flight lost) | no | ~0.3 ms |
| Single-node durability | `{ w: 1, j: true }` | yes (same node) | no | 1–100 ms (journal flush) |
| Business data (default 5.0+) | `{ w: "majority" }` | **yes** | no | +1 network RTT ≈ 1–3 ms same-AZ, 2–5 ms cross-AZ |
| Regional-failure durability | `{ w: "multiRegion" }` tag | yes | **yes** | +1 inter-region RTT ≈ 30–70 ms US-East↔US-West |
| Paranoid | `{ w: "majority", j: true }` | yes | no | as majority (already journaled) |

📐 **MongoDB 5.0 changed the implicit default write concern from `w:1` to `w:"majority"`.** If you upgraded a 4.x cluster and p99 write latency jumped ~2 ms and throughput dropped, that is why. Do not "fix" it by reverting to `w:1` globally — override it only on the specific hot collections where losing a write is genuinely acceptable.

### 5.8 Read concern in depth

Read concern controls *which version of history* you observe. The mechanism underneath is WiredTiger MVCC plus the **majority commit point**: secondaries continuously report their `lastApplied`/`lastDurable` optimes to the primary via `replSetUpdatePosition`; the primary computes the timestamp a majority has reached and broadcasts it. Every node keeps a WiredTiger read snapshot at that timestamp — the *majority-committed snapshot* — and `oldest_timestamp` is advanced to release older history.

| Read concern | Guarantee | Can return data that later disappears? | Sees own uncommitted-to-majority writes? | Cost | Where |
|---|---|---|---|---|---|
| `local` (default on primary) | Most recent data on the queried node | **Yes** (rollback) | yes | none | anywhere |
| `available` | Same as local, but skips shard-version checks | Yes | yes | none; lowest latency | sharded only (identical to `local` on a plain replica set) |
| `majority` | Data acknowledged by a majority; never rolled back | No | no (lags by ~1 RTT) | reads an older snapshot | anywhere |
| `linearizable` | Real-time linearizable single-document read | No | n/a | **+1 majority write round trip per read** | primary only |
| `snapshot` | All reads in the operation/transaction see one consistent point in time | No | no | pins history in cache | transactions; 5.0+ also standalone reads |

⚠️ **`available` can return orphaned documents** on a sharded cluster — documents left behind by an incomplete chunk migration that logically belong to another shard. It is the default for non-causally-consistent secondary reads in a sharded cluster, which means **secondary reads on a sharded cluster can return duplicates of the same `_id` from two shards.** If your reporting job on secondaries occasionally double-counts, this is why. Fix: use `readConcern: "local"` or `"majority"` explicitly, or read from the primary.

**`linearizable`** is the only read concern that provides real-time guarantees. Mechanism: the primary performs the read, then issues a **no-op write with `w:"majority"`** and waits for it. If it is still primary when that write commits, no other primary existed during the read window, so the read is linearizable. ⚠️ Constraints that bite: read preference must be `primary`, the query must match **a single document** via a filter that uniquely identifies it, and — critically — **you must supply `maxTimeMS`**, because a partitioned ex-primary will block on that no-op write indefinitely.

```js
db.accounts.findOne(
  { _id: "acct_88213" },
  { readConcern: { level: "linearizable" }, maxTimeMS: 5000 }
);
```

🎯 **`readConcern: "majority"` + `w: "majority"` is close to but NOT linearizable.** Majority read concern guarantees *durability* of what you read, not *recency*. A primary that has been partitioned away for 8 seconds but hasn't yet stepped down still has a valid majority-committed snapshot from before the partition, and will happily serve it. Client A can therefore read `balance: 100` from the stale primary at wall-clock time T while client B reads `balance: 40` from the new primary at T−1. Both reads are majority-durable; neither will be rolled back; the pair is not linearizable. Majority read concern eliminates *dirty reads*, not *stale reads*. Linearizable costs an extra majority round trip per read and is essentially never worth it — the correct fix for "I must see the latest value" is almost always a causally consistent session (§5.10) or reading from the primary with `local`.

📐 **`snapshot` outside transactions** landed in 5.0 for `find`, `aggregate`, and `distinct`, optionally pinned with `atClusterTime`. The window of retained history is `minSnapshotHistoryWindowInSeconds`, 📐 default **300 seconds** in 5.0+. Exceed it and you get `SnapshotTooOld` (code 239). 🔴 Raising it increases WiredTiger cache and disk pressure linearly with your write rate, because history cannot be reclaimed.

### 5.9 Read preference

| Mode | Behavior | Honest use case |
|---|---|---|
| `primary` (default) | Errors if no primary | Anything read-after-write |
| `primaryPreferred` | Primary, else any secondary | Read-mostly data where staleness during failover is tolerable |
| `secondary` | Errors if no secondary available | Analytics, ETL, backup readers |
| `secondaryPreferred` | Secondary, else primary | The classic "offload reads" setting — and the classic bug source |
| `nearest` | Lowest-latency member within `localThresholdMS`, primary included | Multi-region latency optimization |

📐 `localThresholdMS` defaults to **15 ms**: `nearest` picks randomly among all members whose measured RTT is within 15 ms of the fastest. That randomization is deliberate load spreading, and it means `nearest` **includes the primary** — it is not a synonym for `secondary`.

**Tag sets** filter candidates; they are tried in order, first non-empty match wins:
```js
db.collection("orders").find({ customerId }).readPref("secondary", [
  { dc: "use1-az1" },   // prefer same AZ
  { region: "us-east-1" }, // else same region
  {}                    // else anything
]);
```

📐 **`maxStalenessSeconds` has a hard minimum of 90 seconds** and must be at least 2× the driver's `heartbeatFrequencyMS` (10 s). It is computed from each member's `lastWriteDate` compared against the freshest known member, refreshed on heartbeats — so it is a coarse safety net that keeps you off a badly lagging node, **not** a consistency guarantee. There is no `maxStalenessSeconds: 5`.

**Hedged reads** (4.4+, `mongos`/sharded only): send the read to two members and take whichever answers first. ⚠️ Deprecated in MongoDB 8.0 — it doubles read load to shave a tail that connection-level improvements largely fixed. Do not build new systems on it.

⚠️⚠️ **The blunt warning.** Secondary reads are eventually consistent, full stop. Secondaries apply the oplog in **batches**, and a read on a secondary sees the state at a batch boundary — so lag is not smooth, it is stepwise, and under load a secondary can be tens or hundreds of milliseconds behind even when your "replication lag" dashboard reads 0 seconds (because it samples at 1-second granularity). Every "user updated their profile then immediately saw the old name" bug in MongoDB history is `secondaryPreferred` plus a read-your-own-writes flow. 🎯 If a read is on the same user-visible path as a preceding write, it must go to the primary or use a causally consistent session. `secondaryPreferred` is also treacherous *because it works in staging*: with no load, lag is ~0 and the bug never reproduces until production.

### 5.10 Causal consistency and client sessions

A **client session** is a server-tracked context (`lsid`) that carries a logical clock. Every response from any node gossips back `$clusterTime` (the cluster-wide logical clock, HMAC-signed so a malicious client cannot fast-forward it) and `operationTime` (the timestamp of the operation just performed). The driver stores the max it has seen in the session and attaches `afterClusterTime` to subsequent reads. A secondary receiving `afterClusterTime: T` **blocks** until it has applied up to T before answering.

📐 Causally consistent sessions guarantee exactly four properties, and only when reads use `readConcern: "majority"` and writes use `w: "majority"`:

1. **Read your writes** — a read after a write in the session sees that write.
2. **Monotonic reads** — you never see time go backwards across reads.
3. **Monotonic writes** — writes execute in the order you issued them.
4. **Writes follow reads** — a write issued after a read is ordered after the data that read observed.

```js
const session = client.startSession({ causalConsistency: true }); // default true
try {
  const orders = client.db("shop").collection("orders");
  await orders.updateOne(
    { _id: orderId },
    { $set: { status: "PAID", paidAt: new Date() } },
    { session, writeConcern: { w: "majority" } }
  );
  // Safe on a secondary: the node blocks until it has applied the update above.
  const fresh = await orders.findOne(
    { _id: orderId },
    { session, readConcern: { level: "majority" }, readPreference: "secondaryPreferred" }
  );
  console.log(fresh.status); // guaranteed "PAID"
} finally { await session.endSession(); }
```

```python
with client.start_session(causal_consistency=True) as s:
    coll.update_one({"_id": order_id}, {"$set": {"status": "PAID"}}, session=s)
    doc = coll.with_options(
        read_concern=ReadConcern("majority"),
        read_preference=ReadPreference.SECONDARY_PREFERRED,
    ).find_one({"_id": order_id}, session=s)
```

⚠️ The guarantee is scoped to the session object. Two HTTP requests from the same user hitting two application instances are two different sessions and get **no** cross-request guarantee. To get read-your-writes across a stateless web tier you must propagate the `operationTime`/`clusterTime` yourself — return it to the client (a cookie or header), then `session.advanceClusterTime()` / `advanceOperationTime()` on the next request. This is the only correct pattern for "sticky consistency" behind a load balancer, and almost nobody implements it, which is why almost everybody just reads from the primary.

🔴 Causal reads on a lagging secondary **wait**. If a secondary is 4 seconds behind, your `afterClusterTime` read blocks for 4 seconds (bounded by `maxTimeMS`). Consistency you asked for is latency you pay for.

### 5.11 Retryable writes and retryable reads

**Mechanism.** With `retryWrites=true`, the driver attaches the session `lsid` plus a monotonically increasing `txnNumber` to each write. The primary records the *result* of the statement in `config.transactions` keyed by `(lsid, txnNumber)`. If the driver retries after a network error or failover, the new primary (which received that record via the oplog) recognizes the `txnNumber` as already applied and **returns the stored result instead of re-executing**. That is exactly-once semantics for a single write across a failover.

📐 The driver retries **once**. Not with backoff, not forever — once, after re-running server selection (bounded by `serverSelectionTimeoutMS`, default 30 s). That single retry is enough because it is issued *after* a new primary has been elected.

| Retryable | Not retryable |
|---|---|
| `insertOne`, `insertMany` (ordered or not) | Any write with `w: 0` |
| `updateOne`, `replaceOne`, `deleteOne` | `updateMany`, `deleteMany` (multi-statement, non-idempotent to replay) |
| `findAndModify` / `findOneAndUpdate` etc. | Aggregations with `$out` or `$merge` |
| `bulkWrite` containing only single-doc ops | `bulkWrite` containing any multi-doc op |

**Retryable reads** (default `retryReads=true` since the 4.2 driver generation) cover `find`, `aggregate`, `distinct`, `count`, `listCollections`, `listIndexes` and friends. ⚠️ `getMore` is **not** retryable — a cursor lives on a specific server, and if that server fails mid-iteration the cursor dies. Long-running scans must be restartable at the application level (checkpoint the last `_id` and re-query with `{_id: {$gt: last}}`), not merely wrapped in a try/catch.

🎯 The correctness point: without retryable writes, "network error on an `insertOne`" is genuinely ambiguous — the write may or may not have happened, and blind retry duplicates it. Retryable writes convert that ambiguity into a definite answer. This is why `retryWrites=false` (still lurking in old connection strings, and mandatory for some sharded-cluster edge cases pre-4.2) is a correctness bug, not a performance tweak.

### 5.12 Multi-document transactions

Available on replica sets since **4.0** and across shards since **4.2**. They provide **snapshot isolation** with `readConcern: "snapshot"`, all-or-nothing commit, and — with `w:"majority"` — durability against failover.

The API is a retry loop, and you should never hand-roll it:

```js
const session = client.startSession();
try {
  await session.withTransaction(async (s) => {
    const accounts = client.db("bank").collection("accounts");
    const ledger  = client.db("bank").collection("ledger");

    const debited = await accounts.updateOne(
      { _id: "acct_88213", balanceMinor: { $gte: 25000 } },
      { $inc: { balanceMinor: -25000 } },
      { session: s }
    );
    if (debited.modifiedCount !== 1) {
      throw new Error("INSUFFICIENT_FUNDS");   // aborts, and is NOT retried
    }
    await accounts.updateOne({ _id: "acct_41007" }, { $inc: { balanceMinor: 25000 } }, { session: s });
    await ledger.insertOne(
      { transferId, from: "acct_88213", to: "acct_41007", amountMinor: 25000, at: new Date() },
      { session: s }
    );
  }, {
    readConcern:    { level: "snapshot" },
    writeConcern:   { w: "majority" },
    readPreference: "primary"          // transactions ALWAYS read from the primary
  });
} finally {
  await session.endSession();
}
```

⚠️ **Every operation must receive `{ session }`.** An operation inside the callback that forgets it silently executes *outside* the transaction — it commits immediately, is not rolled back on abort, and there is no error. This is the single most common transaction bug in MongoDB codebases. In review, grep the callback body for any collection call lacking `session`.

`withTransaction` exists because two error **labels** must be handled and they are handled differently:

- **`TransientTransactionError`** — the whole transaction failed atomically (write conflict, primary stepdown, snapshot too old). Nothing was committed. **Retry the entire callback from the top**, including re-reading. 
- **`UnknownTransactionCommitResult`** — the commit was sent but the outcome is unknown. **Retry `commitTransaction` only**, not the body; the commit is idempotent by `txnNumber`.

If you must write the loop manually:
```js
while (true) {
  try {
    session.startTransaction({ readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } });
    await doWork(session);
    while (true) {
      try { await session.commitTransaction(); break; }
      catch (e) {
        if (e.hasErrorLabel && e.hasErrorLabel("UnknownTransactionCommitResult")) continue;
        throw e;
      }
    }
    break;
  } catch (e) {
    if (e.hasErrorLabel && e.hasErrorLabel("TransientTransactionError")) continue;
    await session.abortTransaction().catch(() => {});
    throw e;
  }
}
```
📐 `withTransaction` gives up retrying after **120 seconds** in drivers implementing the classic spec; newer drivers with client-side operation timeout (`timeoutMS`) use that budget instead.

**Semantics and what you do *not* get.** Snapshot isolation, not serializability. Reads inside the transaction see a single consistent snapshot taken at the first operation; they do **not** see the transaction's effect on other sessions' concurrent writes, and MongoDB does **not** take read locks. Writes use **first-committer-wins**: if another session modifies a document your transaction has written since your snapshot, WiredTiger raises a `WriteConflict` (code 112), which surfaces as a `TransientTransactionError` and your whole transaction replays. 🎯 This means **write skew is possible** — two transactions each reading a constraint and writing different documents can both commit and violate an invariant that neither individually broke. If you need that, you must materialize the invariant into a single document and update it (the classic "reserve inventory by conditional `$inc` on the SKU doc").

📐 Hard numbers to memorize:
- `transactionLifetimeLimitSeconds`: **60** seconds. Beyond that the server aborts the transaction, no matter what your client thinks.
- `maxTransactionLockRequestTimeoutMillis`: **5** ms — a transaction waits only 5 ms to acquire a lock before failing with a write conflict. This is deliberate: it makes contention fail fast into the retry loop instead of building convoys.
- Practical size limit: keep it under ~**1000 documents modified**. Pre-4.2 the entire transaction had to fit in a single 16 MB oplog entry; 4.2+ splits across multiple entries, so the hard cap is gone — but the *cache* cap is not.

🔴 **Cost model.** An open transaction pins a WiredTiger snapshot, which prevents `oldest_timestamp` from advancing, which prevents history reclamation cluster-wide. Its uncommitted changes live in cache and cannot be evicted. A handful of long transactions on a busy cluster drives cache utilization past the 80% eviction trigger and the whole node slows down — you will see `wiredTiger.cache.tracked dirty bytes in the cache` climbing and application-thread eviction in `db.serverStatus()`. Compare costs concretely: a single-document `findOneAndUpdate` with `w:"majority"` is roughly **1–2 ms** on a healthy 3-node set. The equivalent 3-document transaction is roughly **4–8 ms** (session setup, snapshot, per-op round trips, a majority-committed commit record). A **distributed transaction across 3 shards** adds two-phase commit — a coordinator elected on one shard writes to `config.transaction_coordinators`, sends prepare to all participants, collects votes, then commits — typically **20–100 ms**, and it holds prepared (locked) documents on every participant for the whole window. ⚠️ Cross-shard transactions also cannot be retried invisibly during a shard failover if a participant is down mid-prepare; they block.

🎯 **The opinion: if your application uses transactions constantly, your schema is wrong.** MongoDB's fundamental atomicity unit is the single document, and the document model exists precisely so that the things that must change together can live together. "Update the order and its three line items atomically" is not a transaction problem; it is a signal that line items belong embedded in the order (see section 2). Reaching for transactions to patch a normalized-by-reflex schema converts MongoDB into a slower relational database.

Transactions genuinely *are* right when the entities have independent lifecycles and cannot be co-located: moving value between two accounts that each have their own document and their own concurrent access pattern; maintaining a denormalized cross-collection invariant during a migration; implementing the **outbox pattern** (write the domain change and the outbox event in one transaction so a change-stream publisher can never publish a phantom event). Those are real. "Insert into three collections during signup" usually is not — make it idempotent instead.

### 5.13 Change streams

A change stream is an aggregation pipeline over the oplog with a resumable cursor. Requirements: replica set or sharded cluster, WiredTiger. 🎯 Change streams read at **majority read concern**, always — you can therefore never receive an event for a write that later gets rolled back. That property is what makes them safe as a CDC source, and it is why events are delivered slightly behind the primary's latest write.

```js
const pipeline = [
  { $match: { "ns.coll": "orders", operationType: { $in: ["insert", "update", "replace"] },
              "fullDocument.status": "SHIPPED" } },
  { $project: { _id: 1, operationType: 1, "documentKey._id": 1, "fullDocument.customerId": 1,
                "fullDocument.status": 1, clusterTime: 1 } }
];

const stream = client.db("shop").watch(pipeline, {
  fullDocument: "updateLookup",
  startAfter: await loadResumeTokenFromDurableStore(),   // or startAtOperationTime / resumeAfter
  maxAwaitTimeMS: 1000
});

for await (const change of stream) {
  await handle(change);                                  // must be idempotent
  await saveResumeToken(change._id);                     // checkpoint AFTER processing
}
```

**Scopes:** `collection.watch()`, `db.watch()` (4.0+), `client.watch()` for the whole deployment (4.0+). Wider scope means more oplog to filter; 🎯 always put `$match` **first** in the pipeline — it is pushed down and executed on each shard's oplog scan, so it saves network and mongos merge work rather than just filtering client-side.

**Resume tokens.** Every event carries `_id: { _data: "826..." }`, an opaque encoding of cluster time, UUID, and document key. Three ways to position a stream:

| Option | Semantics | Version |
|---|---|---|
| `resumeAfter: <token>` | Start immediately after that event | 3.6 |
| `startAfter: <token>` | Same, but also works across an `invalidate` event | 4.2 |
| `startAtOperationTime: <Timestamp>` | Start at a wall-clock-ish cluster time; use for first-ever start | 4.0 |

🎯 **Delivery is at-least-once, and only if you checkpoint the token after processing.** Checkpoint before processing and you get at-most-once (silent data loss on crash). Because a resumed stream can replay the last event, every consumer must be idempotent — key your downstream writes on `documentKey._id` plus `clusterTime`, or use the event `_id` as a dedupe key.

⚠️ **`ChangeStreamHistoryLost` (error code 286)** means your saved resume token is older than the oldest oplog entry. There is no resume — your only options are to restart from `startAtOperationTime: now` (and accept a gap, then reconcile with a full scan) or to rebuild the downstream from a snapshot. This is the failure mode that turns a 20-minute consumer outage into a full Elasticsearch reindex. 🔴 Your oplog window is your change stream's maximum tolerable consumer downtime. Alert on consumer lag as a fraction of the oplog window, not in absolute seconds.

**Invalidate events.** `drop`, `rename`, and `dropDatabase` on a watched collection emit an `invalidate` event and **close the cursor**. `resumeAfter` on the invalidate token fails; `startAfter` (4.2+) is what lets a supervisor re-open past it. This matters for anyone whose deployment process recreates collections.

**Pre- and post-images.** `fullDocument: "updateLookup"` performs a *separate lookup of the current document at event-delivery time* — so it can return a version newer than the update that triggered the event, or `null` if the document was since deleted. ⚠️ That is not a "before" image and it is not point-in-time. Since **6.0** you can enable proper images:

```js
db.runCommand({ collMod: "orders", changeStreamPreAndPostImages: { enabled: true } });
// then
db.orders.watch([], { fullDocument: "whenAvailable", fullDocumentBeforeChange: "required" });
```
🔴 Pre/post images are stored in `config.system.preimages` and are written **on every update** to the enabled collection — roughly doubling write amplification and adding storage proportional to document size × update rate. On a 4 KB document updated 2,000/s that is ~8 MB/s of extra writes and ~700 GB/day before expiry. Set retention explicitly:
```js
db.adminCommand({ setClusterParameter: { changeStreamOptions: { preAndPostImages: { expireAfterSeconds: 3600 } } } });
```
Enable pre-images per collection, never globally. 6.0 also added `showExpandedEvents` for DDL events (`createIndexes`, `dropIndexes`, `shardCollection`), and 7.0 added `$changeStreamSplitLargeEvent` for events that would exceed the 16 MB BSON limit when a large document plus its pre-image are combined.

**Sharded ordering.** `mongos` merges per-shard streams by cluster time to produce a globally ordered stream. ⚠️ Consequence: a shard receiving no writes would stall the merge, which is why the **10-second periodic no-op write** exists. It also means change stream latency is bounded below by the slowest shard — one lagging shard delays events from all of them.

**Architectures this enables:** CDC into Kafka (the official MongoDB Kafka Connector is a change stream plus offset management — its offsets *are* resume tokens, with the same 286 failure mode), search index maintenance into Elasticsearch/Atlas Search, cross-service cache invalidation, materialized view maintenance, and the **outbox pattern** — write domain change and event document in one transaction, watch the outbox collection, publish, mark published. 🎯 Watching the outbox rather than the domain collections is strictly better: you control the event schema, you get an explicit replay log, and you don't leak internal document structure to consumers.

### 5.14 Debugging replication at 3am

```js
// 1. Who is primary, what state is everyone in, how far behind?
rs.status()          // members[].stateStr, optimeDate, lastHeartbeatRecv, syncSourceHost,
                     // electionCandidateMetrics (why THIS node won), electionParticipantMetrics
rs.printSecondaryReplicationInfo()

// 2. Do I have oplog runway?
rs.printReplicationInfo()      // "log length start to end" is the number that matters

// 3. Is a specific op stuck on write concern?
db.currentOp({ "command.writeConcern": { $exists: true }, secs_running: { $gt: 1 } })
db.serverStatus().opWriteConcernCounters   // 5.0+: distribution of write concerns actually used

// 4. Is the majority commit point advancing?
db.serverStatus().repl.lastCommittedOpTime   // compare against repl.lastWrite over time

// 5. Cache pressure from long snapshots / transactions?
db.serverStatus().wiredTiger.cache["tracked dirty bytes in the cache"]
db.serverStatus().transactions               // currentActive, currentOpen, totalAborted
db.adminCommand({ aggregate: 1, pipeline: [{ $currentOp: { idleSessions: true } }, 
                  { $match: { "transaction.parameters.txnNumber": { $exists: true } } }], cursor: {} })

// 6. Election history / stepdown reasons
db.adminCommand({ getLog: "global" })        // grep for "Starting an election", "transition to PRIMARY"
```

Symptom-to-cause table for the pager:

| Symptom | Most likely cause | First check |
|---|---|---|
| Writes hang, no errors | `w:"majority"` unsatisfiable (secondary down, PSA set) | `rs.status()` member states; `opWriteConcernCounters` |
| Latency spike every ~60 s | `transactionLifetimeLimitSeconds` reaping abandoned transactions | `serverStatus().transactions.totalExpired` |
| `WriteConflict` storm | Hot document contended by many transactions | `$currentOp` on the collection; redesign to a single-doc `$inc` |
| Secondary lag climbing, primary CPU fine | Secondary I/O bound, or a huge `updateMany` fanned out | `metrics.repl.buffer`, secondary disk queue depth |
| App sees stale reads only in prod | `secondaryPreferred` + real lag | Read preference in the connection string |
| Change stream consumer dies, won't restart | `ChangeStreamHistoryLost` (286) | Oplog window vs. consumer downtime |
| Node stuck `RECOVERING` forever | Fell off the oplog | `rs.printReplicationInfo()` first event time vs. node's optime |


---

## 6. Sharding & Horizontal Scale

Sharding is MongoDB's answer to the problem that a single replica set has one primary, one page cache, and one disk. It solves that problem completely and charges you for it forever: every query you write, every index you create, every backup you take, and every incident you debug becomes harder in ways that do not go away. The engineering skill here is not "how do I shard" — the mechanics are a weekend of reading. It is "have I actually exhausted the alternatives, and if not, which shard key will I still be happy with in three years."

### 6.1 The decision: when to shard, and the much stronger case for not sharding

There are exactly four honest reasons to shard. Everything else is a reason to fix something else.

1. **Working set exceeds RAM on the largest machine you can buy, and the resulting cache miss rate is killing latency.** This is the real one, and it is a *working set* argument, not a *dataset* argument. A 40 TB collection where 99% of reads hit last week's 200 GB is not a sharding candidate; it is an archiving candidate.
2. **Write throughput exceeds what one primary can absorb.** One primary means one oplog, one journal, one set of index B-trees taking exclusive latches. When you are saturating that at an acceptable p99, you need more primaries. 🎯 Note that this is the only trigger sharding fixes that read replicas cannot touch — secondaries do not absorb writes, they replay all of them.
3. **Storage exceeds one node.** Less about the disk (you can attach 64 TB) and more about operational time constants: initial sync of a 20 TB member, backup restore windows, index builds, compaction. 📐 A practical ceiling most teams converge on is **2–4 TB of on-disk data per shard**, because that is roughly where initial sync stays under a few hours and a restore stays inside an SLA.
4. **Data residency / regulatory placement.** German user rows must live on hardware in Frankfurt. There is no way to do this in a single replica set. Zone sharding (§6.5) is the mechanism, and this trigger can justify sharding at 50 GB.

Everything you must do first, in the order of best return per hour of work:

| Alternative | Typical gain | Effort | When it stops working |
|---|---|---|---|
| Fix indexes (kill COLLSCANs, add covering indexes) | 10–1000× on the bad queries | Days | Already optimal |
| Fix schema (embed, remove unbounded arrays, shrink field names) | 1.5–4× on working set size | Weeks | Documents already lean |
| Vertical scale (RAM is the lever) | Linear until instance limits | Hours | ~1–4 TB RAM per box |
| Route reads to secondaries | Up to 2× on read capacity (3-node RS) | Days | Writes are the bottleneck |
| Archive / tier cold data out | 5–50× on working set | Weeks | Data is genuinely all hot |
| Pre-aggregate / materialize | 10–100× on analytics reads | Weeks | Truly ad-hoc access |
| **Shard** | Linear in shard count, if key is right | Months + forever | Shard key was wrong |

⚠️ **Sharding is a one-way door in practice.** Unsharding exists — MongoDB 8.0 added `unshardCollection` and `moveCollection` — but by the time you want out, you have a collection whose access patterns were reshaped around the shard key, application code that always passes it, and a data volume that makes any full rewrite a multi-day online operation. Treat 8.0's unshard as an escape hatch for a mistake caught in month one, not as a reason to shard casually.

🔴 The cost that surprises people is not the shards. It is the mongos tier, the config server replica set, the tripled monitoring surface, the fact that your backup is now a distributed consistency problem, and that a junior engineer's `find({email: ...})` is now a broadcast to 12 shards instead of an index hit on one.

### 6.2 Architecture: routers, config servers, shards

A sharded cluster is three tiers.

**Shards** are ordinary replica sets. Each owns a disjoint subset of every sharded collection's key space, plus the *entirety* of every unsharded collection in the databases for which it is the **primary shard**. A cluster with 8 shards and one un-sharded 200 GB `product_catalog` collection has all 200 GB on exactly one shard.

**Config servers** are themselves a replica set (CSRS, mandatory since 3.4). They hold the `config` database: `config.shards` (shard membership + connection strings), `config.databases` (which shard is primary for each DB, and whether the DB is partitioned), `config.collections` (shard key, UUID, `unique`, timestamp, resharding state), `config.chunks` (one document per chunk: `{uuid, min, max, shard, history, jumbo}`), `config.tags` (zone ranges), `config.settings` (chunk size, balancer state/window), `config.changelog` and `config.actionlog` (audit trail of splits, migrations and balancer rounds — invaluable at 3am), and `config.rangeDeletions` on each *shard* for pending orphan cleanup. 📐 Config server data is tiny — a 40,000-chunk cluster is a few tens of MB — but its availability is load-bearing.

**mongos** routers are stateless query proxies. They hold an in-memory routing table (the chunk map, versioned per collection by a `shardVersion` / `placementVersion` tuple), fan queries out, merge results, and own the two-phase commit coordinator handoff for cross-shard transactions. They persist nothing. Kill one, lose nothing.

**Life of a query, end to end** (`db.trips.find({riderId: "r_88213", startTime: {$gt: ISODate("2026-07-01")}})`, shard key `{riderId: 1, startTime: 1}`):

1. Driver picks a mongos from its connection pool (drivers load-balance across the seed list).
2. mongos consults its cached chunk map for `rides.trips`, extracts the shard key bounds from the predicate, and finds that `riderId: "r_88213"` lands entirely inside one chunk → **targeted** query to exactly one shard.
3. mongos sends the query with the attached `shardVersion`. If the shard's own metadata version is newer, it rejects with `StaleConfig`; mongos refreshes from the config servers and transparently retries. This is why routing is safe without distributed locking.
4. The shard's primary (or secondary, per read preference) runs the query, applying a **shard filter** — an implicit "does this document's shard key belong to a range I own?" test — to hide orphaned documents.
5. Results stream back through mongos to the driver. For a targeted query mongos is a pass-through; for a scatter-gather it becomes a merge point.

🎯 The whole design rests on one idea: *routing metadata is cached everywhere and validated by version number on every operation*. That is why mongos can be stateless and why adding routers is free.

**Where to run mongos.** Two viable topologies:

- **Co-located with the application** (sidecar / DaemonSet). Lowest latency (no extra network hop), scales automatically with the app tier. ⚠️ But every mongos maintains its own connection pool to *every* shard node. 200 app pods × 1 mongos each × 8 shards × 3 nodes = 4,800 potential pool targets; connection storms on shard primaries are the classic failure. Tune `taskExecutorPoolSize` and `ShardingTaskExecutorPoolMaxSize` (the per-host pool ceiling is effectively unbounded by default) before you do this at scale.
- **A dedicated mongos tier behind a load balancer.** Adds ~0.3–1 ms per op, but caps total connections to shards and gives you a place to do connection limiting. Preferred above roughly 50 application instances.

mongos is CPU- and memory-hungry when it merges: sorted merges across shards and `$group` merger stages run *in the router*. 📐 A blocking sort in the merger is still subject to the **100 MB** in-memory sort limit; exceed it without `allowDiskUse: true` and you get `QueryExceededMemoryLimitNoDiskUseAllowed`.

### 6.3 The shard key: the decision that outlives you

The shard key determines (a) how data is distributed, (b) which queries can be targeted, and (c) whether a single hot document range can pin one shard at 100% CPU while seven idle. Judge every candidate on four axes:

**Cardinality** — the number of distinct values is the *maximum* number of chunks, and therefore the maximum shards you can ever use. `{countryCode: 1}` on a 40-shard cluster is broken by construction: ~200 values, and one of them is 30% of your data.

**Frequency** — even with high cardinality, if 5% of values carry 60% of documents you get jumbo chunks and hot shards. `{merchantId: 1}` looks great (2M merchants) until you notice Amazon is 8% of orders.

**Monotonicity** — 🎯 the classic interview answer. Any key that increases with time (`ObjectId` `_id`, a timestamp, an auto-increment counter, a ULID) means every insert targets the chunk holding `MaxKey`. That chunk lives on one shard. You have bought N shards and are writing to one, while the balancer continuously migrates the freshly-written data away — paying migration cost to achieve nothing. ⚠️ This is the single most common sharding disaster.

**Targetability** — does your dominant query carry a *prefix* of the shard key? `{riderId: 1, startTime: 1}` targets `{riderId: X}` and `{riderId: X, startTime: {$gt: T}}`, but *not* `{startTime: {$gt: T}}` alone, which broadcasts.

**Hashed vs ranged:**

| | Ranged | Hashed |
|---|---|---|
| Write distribution on monotonic key | Terrible (one hot chunk) | Perfect |
| Range queries on the key | Targeted to few shards | Always broadcast |
| Equality queries on the key | Targeted | Targeted |
| Zone sharding for geo/tiering | Works naturally | Effectively useless |
| Chunk pre-splitting on empty collection | Manual | Automatic (📐 default **2 chunks per shard**) |
| Compound support | Any number of fields | Since **4.4**, exactly one hashed field, others ranged |

📐 Since **4.4** the 512-byte shard key size limit is gone, documents may be *missing* shard key fields (treated as null), and compound hashed indexes are allowed. Since **4.2** you may update a document's shard key value — but only inside a transaction or as a retryable write, and never for `_id`.

#### Worked evaluation: five candidates for one real workload

Workload: a ride-hailing `rides.trips` collection. 6 billion documents, ~800 bytes each. 40M riders, 900k drivers, 340 cities. Reads: 78% "one rider's trips, newest first, last 90 days" (`{riderId, startTime desc}`), 12% "one trip by `_id`" (receipts/support), 8% "one city, one hour" (ops dashboards), 2% ad-hoc. Writes: 12k/s, all inserts plus a status-update path. Legal requirement: EU riders' trip data must reside in EU datacenters.

| Candidate | Write spread | Rider query | City query | Zones? | Verdict |
|---|---|---|---|---|---|
| `{_id: 1}` (ObjectId) | 🔴 One hot shard; monotonic | Broadcast | Broadcast | No | Disqualified |
| `{_id: "hashed"}` | Perfect | Broadcast (78% of reads!) | Broadcast | No | Disqualified |
| `{riderId: "hashed"}` | Perfect (riderIds are random) | Targeted, 1 shard | Broadcast | No | Good, but fails residency |
| `{riderId: 1, startTime: 1}` | Good — riderId is a random UUID, so ranges spread | Targeted, 1 shard, and index order matches sort | Broadcast | Only by riderId range (meaningless) | Strong runner-up |
| `{region: 1, riderId: 1, startTime: 1}` | Good (region has low cardinality but riderId splits within it) | Targeted **only if the app passes `region`** | Targeted to the region's shards | ✅ Yes | **Winner** |

The winner is not the "best distribution" key; it is the key that satisfies the hard constraint (residency) while keeping the 78% query targeted. The price is an application contract: **every rider query must carry `region`**, so `region` must live on the session/JWT, not be looked up. 🎯 A shard key that requires the app to always supply a field is a *schema and API decision*, not just a database decision — write it down and enforce it in a repository layer.

Note what `{region: 1, riderId: 1, startTime: 1}` buys beyond routing: chunk boundaries can split on `startTime` within a rider, so a rider with 40,000 trips never produces a jumbo chunk. Adding a fine-grained trailing field is the standard cure for frequency skew.

```js
// Index must exist before sharding a non-empty collection.
db.trips.createIndex({ region: 1, riderId: 1, startTime: 1 })

// Since 6.0, shardCollection implicitly enables sharding on the database.
sh.shardCollection("rides.trips", { region: 1, riderId: 1, startTime: 1 })
```

#### Stop guessing: `analyzeShardKey` (7.0+)

MongoDB 7.0 shipped the tool that makes shard key selection empirical instead of rhetorical. Turn on query sampling, let it run against production traffic, then ask for a verdict:

```js
// Sample 50 reads+writes per second for this namespace.
db.adminCommand({ configureQueryAnalyzer: "rides.trips", mode: "full", samplesPerSecond: 50 })

// After a few hours of representative traffic:
db.adminCommand({ analyzeShardKey: "rides.trips", key: { region: 1, riderId: 1, startTime: 1 } })
```

Read these fields in the output: `keyCharacteristics.numDistinctValues` (cardinality), `mostCommonValues` (frequency skew — if the top value is >1% you have a jumbo risk), `monotonicity.recordIdCorrelationCoefficient` (📐 close to **1.0 or -1.0** means monotonic, i.e. hot shard), and then `readDistribution.percentageOfSingleShardReads` and `writeDistribution.percentageOfSingleShardWrites`. 🎯 A key with >90% single-shard reads and no monotonicity is a good key; anything below ~60% single-shard reads means you are building a scatter-gather machine. ⚠️ Sampling is not free — it writes samples to `config.sampledQueries` with a TTL; run it in `mode: "full"` for hours, not weeks, and remember it costs CPU on the sampling nodes.

### 6.4 Chunks, splits, and the balancer

A **chunk** is a half-open interval `[min, max)` of the shard key space owned by exactly one shard. The union of all chunks covers `MinKey` → `MaxKey`. 📐 Default chunk size is **128 MB** (`config.settings` `_id: "chunksize"`, range 1–1024 MB); per-collection override since 6.0 via `configureCollectionBalancing`.

**What changed in 6.0–7.0 — and it changed a lot:**

- **6.0**: the balancer stopped balancing by *chunk count* and started balancing by *data size per shard*. This fixed the long-standing pathology where a shard with 500 tiny chunks looked "balanced" against a shard with 500 full ones.
- **6.1**: **automatic chunk splitting was removed.** ⚠️ If you learned sharding before 6.1, unlearn "chunks split when they exceed 128 MB". They do not. Splits now happen only as needed at migration time, and via manual `sh.splitAt()` / `sh.splitFind()`. Chunks are now a *migration unit*, not a storage unit.
- **7.0**: **AutoMerger** is on by default. The balancer periodically merges contiguous mergeable chunks owned by the same shard, undoing the historical chunk explosion. Controls: `sh.startAutoMerger()`, `sh.stopAutoMerger()`, and per-collection `configureCollectionBalancing: "rides.trips", enableAutoMerger: false`.
- **8.0**: unsharded collections are tracked in the routing catalog (so mongos routes to them directly rather than deferring to the primary shard), plus `moveCollection` / `unshardCollection`, plus an optional **config shard** (`transitionFromDedicatedConfigServer`) that lets small clusters put user data on the config servers.

🎯 Net effect: on 7.0/8.0 you should have *far fewer, larger* chunks than the folklore suggests, and chunk count is no longer a health metric worth alerting on. Data size skew is.

**Migration mechanics** — what actually happens during `moveChunk`, and why it hurts:

1. Config server (balancer, which since 3.6 runs on the config server *primary*, not mongos) picks donor, recipient, chunk; takes a distributed lock on the collection.
2. Recipient builds any missing indexes, then **clones** the chunk's documents in batches while the donor keeps serving reads and writes to that range.
3. Donor buffers all mutations to the range and ships them as `transferMods` until the recipient is nearly caught up.
4. **Critical section**: the donor blocks writes to that chunk range (reads continue), drains the last deltas, and commits the ownership change to the config servers. ⚠️ Typically tens to a few hundred milliseconds, but a slow config server primary or a network blip here shows up as a latency spike on exactly one key range — the classic "our p99 spikes every ~5 minutes and we can't reproduce it" ticket.
5. Donor schedules **range deletion** asynchronously (persisted in `config.rangeDeletions`, durable across restarts since 4.4). Until it runs, those documents are **orphans** on the donor. 📐 `orphanCleanupDelaySecs` defaults to **900 seconds**, so orphans intentionally linger 15 minutes to let in-flight cursors finish.

🔴 Migrations are read amplification, write amplification, and oplog amplification all at once: the recipient inserts every document and every index entry, and both sides replicate that to their secondaries. Migrating 1 TB of data across a cluster can generate several TB of oplog. Balance during off-peak.

```js
// Balancer window: only move data between 01:00 and 05:00 (cluster local time).
db.getSiblingDB("config").settings.updateOne(
  { _id: "balancer" },
  { $set: { activeWindow: { start: "01:00", stop: "05:00" } } },
  { upsert: true }
)
sh.startBalancer()
```

**Jumbo chunks.** A chunk that exceeds the max size and *cannot be split* — because every document in it shares one shard key value — is flagged `jumbo: true` and skipped by the balancer forever. Your `{merchantId: 1}` key plus one whale merchant equals a permanently unbalanced shard. Diagnosis and cures:

```js
// Find them
db.getSiblingDB("config").chunks.find({ jumbo: true }).count()

// If the chunk is actually splittable now (data changed), clear the flag:
sh.clearJumboFlag("rides.trips", { region: "eu-central", riderId: "r_88213" })

// Real cure: add a fine-grained suffix to the shard key (4.4+, metadata-only)
db.trips.createIndex({ region: 1, merchantId: 1, orderId: 1 })
db.adminCommand({
  refineCollectionShardKey: "rides.trips",
  key: { region: 1, merchantId: 1, orderId: 1 }
})
```

**Observing the balancer** — the commands to actually type:

```js
sh.status()                                   // chunk/zone summary per collection
sh.isBalancerRunning()                        // is a round in flight right now
db.adminCommand({ balancerStatus: 1 })        // { mode, inBalancerRound, numBalancerRounds }
sh.balancerCollectionStatus("rides.trips")    // { balancerCompliant: bool, firstComplianceViolation: ... }

// Size + orphan distribution per shard (6.0.3+), run on mongos against admin:
db.getSiblingDB("admin").aggregate([{ $shardedDataDistribution: {} }])

// Recent migration history — start/commit/abort with reasons:
db.getSiblingDB("config").changelog.find({ what: /moveChunk/ }).sort({ time: -1 }).limit(20)

// What a donor shard is doing right now (run on the shard, not mongos):
db.currentOp({ "command.moveChunk": { $exists: true } })
```

`firstComplianceViolation` is the field that tells you *why* a collection is imbalanced: `chunksImbalance`, `zoneViolation`, `draining`, or `defragmentingChunks`. 🎯 Learn to read it before you start theorizing.

### 6.5 Zone sharding

A **zone** is a named label attached to shards, plus one or more shard-key ranges assigned to that label. The balancer will only place a range's data on shards carrying its zone. Zone ranges must be expressed on a **prefix of the shard key**, which is exactly why `region` sits first in our compound key.

```js
sh.addShardToZone("shard-fra-1", "EU");  sh.addShardToZone("shard-fra-2", "EU")
sh.addShardToZone("shard-iad-1", "US");  sh.addShardToZone("shard-iad-2", "US")

sh.updateZoneKeyRange("rides.trips",
  { region: "eu-central", riderId: MinKey, startTime: MinKey },
  { region: "eu-west",    riderId: MaxKey, startTime: MaxKey },   // exclusive upper bound
  "EU")
sh.updateZoneKeyRange("rides.trips",
  { region: "us-east", riderId: MinKey, startTime: MinKey },
  { region: "us-west", riderId: MaxKey, startTime: MaxKey },
  "US")
```

The second use of zones is **tiered hardware**: label NVMe shards `hot` and cheap spinning/EBS-st1 shards `cold`, put `{archived: false}`-ish ranges on `hot` and the rest on `cold`. This requires the tiering dimension to be *in the shard key prefix*, which usually means designing for it up front.

⚠️ Two zone footguns. First, any key range not covered by a zone is placed anywhere — including on shards in the wrong jurisdiction — so for residency you must cover the entire key space. Second, zones constrain the balancer but do not *prevent writes*: a bug that writes `region: "us-east"` for a German rider puts that document in Virginia and no error is raised. Enforce the invariant with a schema validator or in the write path. 🎯 In Atlas, "Global Clusters" is zone sharding with a managed `location` field and automatic zone creation — same mechanics, less YAML, Atlas-only.

### 6.6 What behaves differently once you shard

This is the section that bites teams six months in.

**Unique indexes.** A unique index can only be enforced globally if it is **prefixed by the full shard key** (or is the shard key itself). Why: uniqueness is checked locally on each shard, and only a shard-key-prefixed index guarantees all candidate duplicates live on the same shard. So with shard key `{region: 1, riderId: 1, startTime: 1}` you *cannot* have a globally unique index on `{email: 1}`. ⚠️ Options: (a) put the unique field in the shard key, (b) enforce uniqueness with a separate small unsharded collection used as a "claims" table plus a transaction, or (c) accept per-shard uniqueness. `_id` is only guaranteed unique *per shard* unless `_id` is the shard key — MongoDB will not stop you from having the same `_id` on two shards if you insert it there.

**Single-document writes.** 📐 Before **7.0**, `updateOne`, `deleteOne`, and `findAndModify` on a sharded collection *had* to include the full shard key or `_id` in the filter, or the driver got `ShardKeyNotFound`. Starting in **7.0** they no longer do — mongos broadcasts, finds a matching document, and applies the write. Convenient, and a performance trap: an unqualified `updateOne` is now a silent cluster-wide broadcast. `updateMany`/`deleteMany` have always been allowed to broadcast (this is where the old "you need `multi: true`" advice came from).

**`$lookup`.** Since **5.1** the `from` collection may be sharded (before that, `from` had to be unsharded, which is why the "keep lookup targets unsharded" folklore exists). It still executes as a per-document sub-query executed on the merging node, so a `$lookup` into a sharded collection with a non-shard-key `localField` is N scatter-gathers. 🔴 A 10,000-document pipeline doing `$lookup` into an 8-shard collection is 80,000 remote round trips.

**`$out` vs `$merge`.** `$out` cannot write to a sharded collection, ever. `$merge` can, and is the correct choice for materialized views on a sharded cluster (see §6.9).

**Sort, skip, limit.** Each shard applies the sort locally (using an index if available) and returns `skip + limit` documents; mongos merges the sorted streams and *then* applies skip and limit. 🎯 `find().sort({startTime:-1}).skip(100000).limit(20)` on 8 shards makes every shard produce 100,020 documents and mongos merge 800,160 of them to return 20. Deep pagination on a sharded cluster is not slow, it is quadratic — use range pagination on the sort key.

**Counts.** `db.trips.count()` and `estimatedDocumentCount()` read per-shard metadata and **can include orphans**; they are fast and approximate. `countDocuments()` runs a real aggregation with shard filtering and is correct but scans. Use `countDocuments()` whenever the number is shown to a human or used in logic.

**Transactions.** Cross-shard transactions work since **4.2** via two-phase commit with a coordinator shard (state in `config.transaction_coordinators`). They are correct and they are expensive: extra round trips, a prepare phase that holds locks across the network, and 📐 a default `transactionLifetimeLimitSeconds` of **60**. ⚠️ A cross-shard transaction that touches a chunk being migrated will abort; retry logic is mandatory (see section 5 for the retry/`TransientTransactionError` contract). Design so that transactions are single-shard whenever possible — if your shard key is `{tenantId: 1, ...}` and transactions never cross tenants, you get distributed-cluster scale with single-shard transaction cost.

**Reading `explain()` on a sharded cluster.** Find queries gain a `shards` object keyed by shard name, each containing that shard's normal `winningPlan`. Look for `SHARDING_FILTER` above the `IXSCAN` (that is orphan filtering) and for `SINGLE_SHARD` vs `SHARD_MERGE` / `SHARD_MERGE_SORT` at the top:

```js
db.trips.find({ region: "eu-central", riderId: "r_88213" })
        .sort({ startTime: -1 }).explain("executionStats")
// executionStats.executionStages.stage: "SINGLE_SHARD"  → targeted, good
// ...                                    "SHARD_MERGE_SORT" → broadcast + merge sort, investigate
// shards["shard-fra-1"].executionStages.inputStage.stage: "SHARDING_FILTER"
```

Aggregations explain differently. The output has `splitPipeline` with `shardsPart` (stages pushed to every shard) and `mergerPart` (stages run once), plus `mergeType` — `"mongos"`, `"primaryShard"`, `"anyShard"`, or `"specificShard"`. 🎯 The single most valuable habit: check where `$group` and `$sort` landed. If `$sort` is in `mergerPart` and no index feeds it, you are doing a 100 MB-limited blocking sort in a router. Push `$match` as early as possible so the shard key predicate stays in `shardsPart` and the query gets targeted at all.

### 6.7 Changing your mind: refine, reshard, unshard

**`refineCollectionShardKey`** (4.4+) *appends* fields to an existing shard key. It cannot remove, reorder, or replace the prefix. It requires an index on the new full key. It is a **metadata-only operation** that completes in seconds. 🎯 The subtlety everyone misses: existing chunk boundaries are padded with `MinKey` on the new fields, so refining does **not** retroactively split anything. It only makes *future* splits finer. A jumbo chunk that already exists stays jumbo until it is split or the data churns.

**`reshardCollection`** (5.0+) genuinely rewrites the collection under a new shard key while it stays online. Mechanically it builds a new temporary sharded collection, clones all documents through a change-stream-like `$_internalReshardingOplogFetch` pipeline, applies concurrent writes, then commits an atomic catalog swap.

```js
db.adminCommand({
  reshardCollection: "rides.trips",
  key: { region: 1, riderId: 1, startTime: 1 },
  numInitialChunks: 512,
  zones: [ { zone: "EU", min: {region:"eu-central", riderId:MinKey, startTime:MinKey},
                          max: {region:"eu-west",   riderId:MaxKey, startTime:MaxKey} } ]
})
// Monitor:
db.getSiblingDB("admin").aggregate([{$currentOp:{allUsers:true, localOps:false}},
  {$match:{type:"op", "originatingCommand.reshardCollection":{$exists:true}}}])
// Look at: totalCopyTimeElapsedSecs, approxDocumentsToCopy, documentsCopied,
//          totalApplyTimeElapsedSecs, oplogEntriesApplied, remainingOperationTimeEstimatedSecs
```

📐 Costs to plan for: at least **1.2×** the collection's size in free storage on every shard; the copy phase runs at roughly your cluster's spare I/O bandwidth (a 5 TB collection on healthy hardware is typically **several hours to a day or two**); and the final commit blocks writes to the collection for a window MongoDB targets at about **two seconds**. ⚠️ Do not start a resharding operation on a cluster already running above ~50% CPU or I/O — the copy will never catch up to the write stream and you will abort having burned a day. MongoDB 8.0 made resharding substantially faster and added `forceRedistribution: true`, which lets you reshard to the *same* key purely to redistribute data (useful after adding shards to a badly pre-split collection).

The **old escape hatches**, still valid when resharding is not available or not affordable: dual-write to a new collection and backfill, then flip reads; or version the collection (`trips_v2`) and migrate tenants in waves. Both are more work but give you per-tenant rollback, which resharding does not.

**MongoDB 8.0** adds `unshardCollection` (collapse a sharded collection back onto one shard) and `moveCollection` (relocate an unsharded collection off an overloaded primary shard). The latter is quietly one of 8.0's best operational features: previously your only tool was `movePrimary`, which moved *every* unsharded collection in the database at once.

### 6.8 Capacity planning: a worked example with real arithmetic

Given: 6e9 documents × 800 B average BSON = **4.8 TB logical**. WiredTiger with snappy on this shape compresses ~3.2× → **1.5 TB of collection data on disk**. Four secondary indexes; measure, but assume ~55 B per entry after prefix compression → 6e9 × 55 B × 4 = **1.3 TB of index on disk**. Total ≈ **2.8 TB** per full copy.

Working set: 92% of reads hit the last 90 days = 12% of documents = 720M docs × 800 B = **576 GB of uncompressed document pages**, plus the hot portion of the two indexes those queries use (~35% of 650 GB) = **228 GB**. Working set ≈ **804 GB**.

Traffic: 40,000 reads/s, 12,000 writes/s.

**Shard count by RAM.** Target hardware: 128 GB RAM per node. 📐 WiredTiger cache defaults to `max(0.5 × (RAM − 1 GB), 256 MB)` ≈ **63 GB**, and you want the working set to fit in cache with headroom, so budget **55 GB of usable cache per shard**. 804 GB / 55 GB = **14.6 → 15 shards**. That is expensive; this is exactly the moment to go back and ask whether 90 days is really the working set, or whether 30 days (192 GB + 76 GB = 268 GB → 5 shards) plus an archive tier is the honest answer. 🔴 The difference between those two assumptions is 10 shards × 3 nodes = 30 machines. **Working-set estimation is worth more than every other decision in this section.**

Take the 30-day version: **5 shards by RAM**.

**Shard count by write throughput.** Benchmark one primary with the real document and the real four indexes. Assume it sustains 5,500 inserts/s at p99 < 15 ms (index maintenance dominates; each insert is 1 collection write + 4 index writes). 12,000 / 5,500 = 2.2 → **3 shards by writes**, and you should size for peak, not average: if peak is 2.5× average, that is 30,000/5,500 = **6 shards**.

**Shard count by storage.** 2.8 TB total ÷ a 1.5 TB-per-shard operational ceiling = **2 shards**. Never binding here.

**Take the max, add failure headroom:** max(5, 6, 2) = 6, +1 for the "a shard is down / draining" case → **7 shards**, 3 nodes each = 21 data-bearing nodes, plus 3 config servers, plus mongos.

**IOPS.** Reads: 40,000/s spread over 7 shards = 5,700/s per shard. At a 97% cache hit rate that is 171 misses/s per shard; WiredTiger reads a leaf page (~32 KB uncompressed, ~8–16 KB on disk) per miss → ~2.7 MB/s and ~200 read IOPS. Trivial. ⚠️ At a 90% hit rate the same workload needs 570 IOPS and ~9 MB/s — the *hit rate* is the whole ballgame, which is why the RAM calculation dominates. Writes: 1,700 inserts/s per shard × 5 B-tree updates, absorbed by the cache and flushed at 📐 the **60-second** checkpoint interval, so the disk sees bursty 1–3 GB checkpoint flushes plus continuous journal writes (fsync'd every 100 ms by default). Provision for the checkpoint burst: **3,000+ sustained write IOPS** per node, and never put the journal on a device that stalls.

**Chunk count.** 4.8 TB / 128 MB = ~37,500 chunks. 📐 Routing table refresh cost becomes noticeable in the **hundreds of thousands** of chunks; 37,500 is comfortable, and 7.0's AutoMerger keeps it from growing without bound.

### 6.9 Scaling patterns that are not sharding

**Read replicas + read preference.** A 3-node replica set can roughly double read capacity with `readPreference: "secondaryPreferred"`. ⚠️ You inherit replication lag — reads are eventually consistent, and read-your-own-writes breaks unless you pass the client session's operation time (see section 5 on causal consistency). 📐 `maxStalenessSeconds` has a hard minimum of **90**; it is a coarse safety valve, not a consistency mechanism. `hedge` on `nearest` reads (4.4+) reduced tail latency on sharded clusters but is **deprecated in 8.0** — do not build on it.

**Caching layers.** Redis in front of MongoDB is the highest-leverage scaling move for read-heavy, low-cardinality-hot-key workloads, and it is often the reason a team never needs to shard. The cost is a second source of truth and invalidation bugs.

**Archiving and tiering.** Move cold data out of the hot collection entirely. Self-hosted: a `trips_archive` collection on cheaper storage, or a separate cluster, fed by a scheduled `$merge` + delete. Atlas: **Online Archive** (Atlas-only) tiers documents to object storage by a date rule and keeps them queryable through a federated connection string. 🎯 Archiving attacks the *working set*, which is the actual constraint; sharding attacks it only by adding RAM at 3× the hardware.

**Time-series collections** (5.0+; shardable since 5.1). Bucketed storage compresses metric-shaped data 5–15× and shrinks index size proportionally. A 2 TB metrics collection can become 200 GB, turning a sharding problem into a non-problem. Constraints: no arbitrary updates/deletes before 5.0's later patches, and the shard key must be on `metaField` and/or `timeField`.

**Pre-aggregation.** If dashboards read raw events, stop. Roll up into hourly/daily documents with `$merge` on a schedule; the dashboard then reads 400 documents instead of 400 million.

**Read-optimized secondary collections maintained by change streams.** Keep the write-optimized canonical collection, and derive a query-shaped copy:

```js
const cs = db.trips.watch(
  [{ $match: { operationType: { $in: ["insert", "update", "replace"] } } }],
  { fullDocument: "updateLookup", resumeAfter: savedToken }
);
for await (const evt of cs) {
  await db.rider_trip_summary.updateOne(
    { _id: evt.fullDocument.riderId },
    { $inc: { tripCount: 1, totalFare: evt.fullDocument.fare },
      $max: { lastTripAt: evt.fullDocument.startTime } },
    { upsert: true }
  );
  await checkpoint(evt._id); // persist the resume token in the SAME transaction if you need exactly-once
}
```

⚠️ On a sharded cluster, change streams open on mongos and merge per-shard streams by cluster time — a single slow shard delays the whole stream, and the stream cannot advance past a shard that is unreachable. Persist resume tokens; a stream that falls off the oplog window cannot resume and you must re-derive.

### 6.10 Operating a sharded cluster

**Adding a shard** is easy and unhelpfully slow to pay off: `sh.addShard("shard-fra-3/host1:27017,host2:27017,host3:27017")` registers it instantly, but the balancer then has to *migrate* roughly `total_data / new_shard_count` bytes onto it, at off-peak-window speeds. 🔴 Plan for days, not hours, and add capacity before you need it.

**Removing a shard (draining):**

```js
db.adminCommand({ removeShard: "shard-fra-3" })
// Repeat the same command to poll. Watch:
//   state: "started" → "ongoing" (remaining.chunks, remaining.dbs) → "completed"
// If remaining.dbs > 0, this shard is primary for unsharded databases:
db.adminCommand({ movePrimary: "analytics", to: "shard-fra-1" })   // moves ALL unsharded colls
// 8.0: move one collection at a time instead
db.adminCommand({ moveCollection: "analytics.daily_rollup", toShard: "shard-fra-1" })
```

⚠️ `movePrimary` on a busy database is a blunt instrument: during the move, the affected unsharded collections are unavailable for writes, and on pre-8.0 versions mongos routing to that database must be refreshed. This is the step that turns a "routine" shard removal into an incident.

**Backups.** A sharded cluster has no single point in time unless you make one. `mongodump` is 📐 **not** a supported backup strategy for sharded clusters at 4.2+ (it cannot produce a consistent snapshot in the presence of distributed transactions). The correct approaches: (a) Atlas / Ops Manager / Cloud Manager coordinated snapshots, which fence the balancer and use oplog tailing to bring all shards to a common cluster time; (b) self-managed filesystem/volume snapshots taken **with the balancer stopped**, snapshotting every shard *and* the config servers, then replaying oplogs forward to a common timestamp. 🎯 Stopping the balancer before a snapshot is not optional — a chunk migration in flight across the snapshot boundary produces either duplicated or missing documents on restore.

**Monitoring per-shard skew.** Alert on the ratio of largest-to-smallest shard by `ownedSizeBytes` from `$shardedDataDistribution` (alert above ~1.3×), on `balancerCollectionStatus().balancerCompliant === false` persisting for hours, on jumbo chunk count > 0, and on per-shard write ops/s divergence (a hot shard shows up in ops/s long before it shows up in bytes).

**The failure modes you will actually meet:**

| Failure | Symptom | What still works | Fix |
|---|---|---|---|
| Config server primary down | No splits, no migrations, `sh.status()` slow; new mongos can't start | Reads and writes on shards using cached routing | Restore CSRS majority; it is a replica set, treat it as one |
| Entire CSRS down | Cluster degrades to read-only-ish; any metadata refresh fails | Existing mongos serve cached ranges briefly | This is a full outage — CSRS must be 3+ nodes across failure domains |
| Orphaned documents | `count()` > `countDocuments()`; disk larger than expected | Everything (queries are shard-filtered) | Wait for `config.rangeDeletions`; check `$shardedDataDistribution.numOrphanedDocs`; aggregations reading with `readConcern: "available"` will see them |
| Stale routing table | `StaleConfig` in logs, brief error spikes after migrations | Auto-retry handles it | `db.adminCommand({flushRouterConfig: 1})` on mongos if it persists |
| Jumbo chunk pileup | One shard grows without bound, `balancerCompliant: false` | Reads/writes, badly | `sh.clearJumboFlag()`, manual split, or `refineCollectionShardKey` |
| Hot shard (monotonic key) | One shard at 95% CPU, others at 10% | Nothing well | `reshardCollection` — there is no smaller fix |

🎯 The 3am triage order for "the sharded cluster is slow": (1) `sh.isBalancerRunning()` — is a migration in flight? (2) `$shardedDataDistribution` — is one shard carrying the data? (3) per-shard `db.serverStatus().opcounters` — is one shard carrying the *traffic*? (4) `explain` the top slow query and check `SINGLE_SHARD` vs `SHARD_MERGE`. Skew in bytes, skew in ops, and unexpected broadcasts account for the overwhelming majority of sharded-cluster incidents; almost none of them are the storage engine's fault (see section 7).


---

## 7. Storage Engine, Operations, Security & Production

### 7.1 WiredTiger: the machine under the query language

Everything you believe about MongoDB performance is downstream of one fact: WiredTiger keeps a B+tree per collection and per index, holds *uncompressed* pages in its own cache, and writes *compressed* blocks to disk. The query planner (section 3) decides which pages you need; WiredTiger decides whether touching them costs 100 nanoseconds or 500 microseconds. That 5000x gap is the whole game.

#### Document-level concurrency is MVCC, not locking

WiredTiger does not lock documents. Every transaction (and every single-document write is an implicit transaction) takes a **snapshot** — a point-in-time view defined by the set of transaction IDs committed at that instant. Readers never block writers and writers never block readers. Two writers that touch the *same document* collide at commit time: the second one gets `WT_ROLLBACK`, which MongoDB surfaces as a **write conflict**.

🎯 What happens next depends on context. For a **single-document write** (`updateOne`, `$inc`, `findAndModify`) `mongod` retries internally with backoff — your application never sees the error, it sees *latency*. Inside a **multi-document transaction** (section 5) the conflict aborts the whole transaction with a `TransientTransactionError`, which the driver's `withTransaction` callback retries — but only if you use `withTransaction` rather than hand-rolling `startTransaction`/`commitTransaction`.

So `db.campaignCounters.updateOne({_id: "black-friday-2026"}, {$inc: {impressions: 1}})` at 5000 req/s produces zero errors and terrible p99s. The fingerprint is `db.serverStatus().wiredTiger.transaction["update conflicts"]`. 📐 A healthy OLTP cluster shows update conflicts growing at well under **1 per 1000 writes**. If that counter climbs by thousands per second while `opcounters.update` is flat, you have a contended-document hotspot: shard the counter across N shadow documents (`_id: "black-friday-2026#7"`, random N in 0..63) and sum on read, or move it out of MongoDB.

⚠️ Write conflicts are also how long transactions kill you: a transaction open for 30 seconds keeps its snapshot alive, so WiredTiger cannot free any version of any document modified since that snapshot was taken. See §7.4.

#### The cache, and the one law

📐 Default WiredTiger cache size: **max(50% of (RAM − 1 GB), 256 MB)**. On a 64 GB host that is 31.5 GB. Since 3.6.13/4.0.9 `mongod` reads cgroup memory limits, so a container with `limits.memory: 8Gi` gets a 3.5 GB cache — *not* half the node's RAM. Override with `storage.wiredTiger.engineConfig.cacheSizeGB`. The remaining RAM is not wasted: the OS page cache holds **compressed** blocks, so a read that misses WT cache but hits page cache costs a decompression (~10–50 µs for snappy on a 32 KB page) instead of a disk seek.

🎯 **The core performance law: your working set must fit in the WiredTiger cache.** Working set = hot document pages + *all index pages you traverse*. Index pages matter more than documents, because every query touches index internal nodes. A 200 GB collection with a 4 GB index that serves point lookups on 2% of documents has a working set of roughly 4 GB + 4 GB = 8 GB and runs beautifully on a 16 GB box. A 20 GB collection scanned analytically end-to-end has a working set of 20 GB and dies on the same box.

**Worked example.** A `deviceTelemetry` collection: 480 M documents, 620 bytes average BSON, logical size 298 GB, `storageSize` 84 GB (snappy, 3.5:1), four indexes totalling 41 GB. Host: 64 GB RAM → 31.5 GB cache. Queries are `{deviceId, recordedAt: {$gte}}` range scans over the last 24 h. The compound `{deviceId:1, recordedAt:-1}` index is 22 GB but only its recent tail is hot — call it 3 GB; 24 h of documents is ~0.9 GB compressed, ~3.2 GB in cache. Working set ≈ 6.2 GB against 31.5 GB. Comfortable.

Now someone adds a dashboard that `$group`s over 90 days every 5 minutes. Working set becomes 84 GB+. `pages read into cache` goes from 200/s to 90 000/s, EBS reads saturate at the volume's IOPS ceiling, and p99 on the *unrelated* point queries goes from 2 ms to 400 ms. 🔴 One report destroyed the cluster, and nothing in the report's own latency told you it was the cause — you had to look at the cache.

#### Eviction and dirty thresholds

WiredTiger runs background eviction threads that push pages out to keep the cache below target. The knobs (all percentages of configured cache):

| Threshold | Default | Meaning |
|---|---|---|
| `eviction_target` | 80% | background eviction starts working to get back under this |
| `eviction_trigger` | 95% | **application threads** are conscripted into evicting |
| `eviction_dirty_target` | 5% | background eviction targets this much dirty data |
| `eviction_dirty_trigger` | 20% | **application threads** stall to write out dirty pages |
| `eviction_updates_target` / `_trigger` | 2.5% / 10% | same idea, for in-memory update chains |

📐 The number to memorize is **20% dirty**. Cross it and your writes stall — not queue, *stall*, inside the storage layer, invisible to `globalLock`.

🎯 The single best cache-pressure metric is `wiredTiger.cache["pages evicted by application threads"]`. It should be **0 or nearly flat** — any sustained growth means user-facing threads are doing eviction work instead of serving queries.

```javascript
const c = db.serverStatus().wiredTiger.cache;
({ used:  c["bytes currently in the cache"] / c["maximum bytes configured"],
   dirty: c["tracked dirty bytes in the cache"] / c["maximum bytes configured"],
   readIn: c["pages read into cache"],        // rate matters, not absolute
   appEvict: c["pages evicted by application threads"] })
```

⚠️ Do not "fix" cache pressure by raising `cacheSizeGB` to 80% of RAM. You starve the page cache and the OS, and on Linux you invite the OOM killer, which kills `mongod` mid-checkpoint. 50% is the default for a reason; 60% is the most I'd go on a dedicated box with heavily compressed data.

#### Checkpoints, the journal, and your actual durability window

📐 **Checkpoints run every 60 seconds** (`storage.syncPeriodSecs`). A checkpoint writes all dirty pages to new disk blocks and then atomically flips the metadata in `WiredTiger.turtle`. Because blocks go to new locations, a crash mid-checkpoint always leaves the previous checkpoint intact — WiredTiger recovery is "open the last checkpoint, replay journal forward". There is no `repairDatabase` ritual.

📐 The **journal (WAL) group-commits every 100 ms** (`journalCommitIntervalMs`, range 1–500), or immediately on any `j:true` operation, or when the current 100 MB journal file fills. Journal records are snappy-compressed. So with `w:1, j:false`, a hard power loss on the primary can lose up to **100 ms of acknowledged writes** on that node; with `w:"majority"` a majority of nodes must lose power simultaneously; with `j:true` you pay a journal round trip (~1–5 ms on NVMe, worse on network storage) per write.

⚠️ Journaling cannot be disabled on WiredTiger as of 6.1 — `--nojournal` was removed. If your runbooks mention it, they are pre-5.0 and everything else in them is suspect too.

📐 Watch `wiredTiger.transaction["transaction checkpoint most recent time (msecs)"]`. If a checkpoint takes longer than ~20 s on a 60 s cycle you are I/O bound on flush; sustained checkpoints near 60 s mean the next starts as the last ends and dirty bytes ratchet upward until you hit the 20% wall.

#### Compression: the highest-leverage config knob nobody turns

Collections default to **snappy**; indexes use **prefix compression** (not block compression). `zstd` has been available since 4.2 and is, for most workloads on modern CPUs, strictly better than the default.

| Compressor | Typical ratio on JSON-shaped docs | Write CPU | Read CPU | Use when |
|---|---|---|---|---|
| `snappy` (default) | 2.5–3.5× | low | very low | latency-critical OLTP, CPU-constrained |
| `zstd` (4.2+) | 4–6× | moderate | low | **most workloads**; storage-bound, log/event/telemetry data |
| `zlib` | 3.5–4.5× | high | moderate | legacy configs; no reason to choose it new |
| `none` | 1× | none | none | already-compressed blobs (JPEG, protobuf, gzip payloads) |

```javascript
// Per-collection, at creation time. You cannot change it in place —
// you must create a new collection and copy.
db.createCollection("eventLog", {
  storageEngine: { wiredTiger: { configString: "block_compressor=zstd" } }
})
// Cluster-wide default:
// storage.wiredTiger.collectionConfig.blockCompressor: zstd
```

🎯 Switching a 4 TB telemetry archive from snappy to zstd typically takes it to ~2.4 TB — roughly **$400/month** at Atlas provisioned-storage rates, plus a proportional cut in read IOPS because each 32 KB page carries more rows. 🔴 The cost is ~15–25% more CPU on the write path; measure before committing.

Index **prefix compression** deduplicates shared key prefixes within a page, which is why a compound index on `{tenantId:1, status:1, createdAt:-1}` is far smaller than a naive key-size estimate — a page full of the same `tenantId` stores it once. That is a real argument for putting low-cardinality fields *first* when the query pattern allows it (but see section 3 on ESR — selectivity ordering usually wins).

#### On-disk layout

```
/var/lib/mongodb/
  WiredTiger, WiredTiger.turtle, WiredTiger.wt   # engine metadata + checkpoint pointer
  _mdb_catalog.wt                                # ns -> ident mapping (which .wt file is which collection)
  sizeStorer.wt                                  # fast count/size estimates
  collection-7--2814...wt                        # one file per collection
  index-9--2814...wt                             # one file per index
  journal/WiredTigerLog.0000000042               # 100 MB preallocated WAL segments
  diagnostic.data/                               # FTDC — see below
```

Map a file back to a collection with `db.orders.stats().wiredTiger.uri`. `--directoryperdb` and `--wiredTigerDirectoryForIndexes` let you split indexes onto separate volumes — occasionally useful, usually premature.

📐 **`diagnostic.data/` is FTDC** (Full Time Diagnostic Data Capture): a ~10 s-resolution binary ring buffer of `serverStatus`, `replSetGetStatus`, and system metrics, about 100–200 MB retained. It is the single most valuable artifact when a cluster misbehaved 6 hours ago and nobody was watching. **Copy it before you restart a sick node.** Every MongoDB support case starts by asking for it.

⚠️ `drop()` frees the `.wt` file; `deleteMany({})` does **not** return space to the filesystem — WiredTiger keeps freed blocks for reuse inside the file. Reclaiming disk needs `compact` (per-collection, returns space to the OS on WT from 4.4+) or an initial sync from scratch. 🔴 A collection that grew to 900 GB and was then 90% purged still occupies 900 GB of your provisioned volume.

### 7.2 Performance methodology: measure, locate, fix, verify

Never tune from intuition. The loop is: reproduce → find the bottleneck with a specific metric → change exactly one thing → verify the same metric moved.

#### The database profiler

Per-database (not cluster-wide), writes to a capped `system.profile` collection.

| Level | Records | Cost | Use |
|---|---|---|---|
| 0 | nothing (slow-op log still fires) | none | default, production |
| 1 | operations slower than `slowms` | negligible | **production, always on** |
| 2 | every operation | 5–20% throughput hit + write amplification | short diagnostic windows only |

```javascript
// Production-safe: profile slow ops plus a 5% sample of everything.
db.setProfilingLevel(1, { slowms: 100, sampleRate: 0.05 })

// The queries that actually cost you, ranked by total time:
db.system.profile.aggregate([
  { $match: { ts: { $gt: new Date(Date.now() - 3600e3) }, op: { $in: ["query","command"] } } },
  { $group: { _id: { ns: "$ns", plan: "$planSummary", hash: "$queryHash" },
              n: { $sum: 1 }, totalMs: { $sum: "$millis" }, worst: { $max: "$millis" },
              keys: { $avg: "$keysExamined" }, docs: { $avg: "$docsExamined" },
              returned: { $avg: "$nreturned" } } },
  { $sort: { totalMs: -1 } }, { $limit: 20 }
])
```

🎯 Sort by **total time, not max time**. A 4000 ms query that runs twice an hour is a curiosity; a 22 ms query that runs 9000 times a minute is your outage. The ratio that matters in every profiler document is **`docsExamined / nReturned`**: 📐 target ≤ 1 for point lookups and ≤ 3 for ranges; 40 000 means the index narrowed nothing. `keysExamined / nReturned` says the same thing about the index itself — high keys with low docs means the index is being scanned but your predicate isn't a prefix match.

⚠️ `system.profile` is capped at **1 MB** by default — on a busy database that's about 90 seconds of history. Resize it deliberately:

```javascript
db.setProfilingLevel(0)
db.system.profile.drop()
db.createCollection("system.profile", { capped: true, size: 512 * 1024 * 1024 })
db.setProfilingLevel(1, { slowms: 100 })
```

The **slow query log** fires independently of the profiler at `slowms` and lands in `mongod.log` with component `COMMAND`. Since 4.2 it includes `queryHash` and `planCacheKey`, which is how you correlate "this shape got slow" with "the plan cache flipped plans" (section 3).

#### currentOp and killOp

```javascript
// Everything running longer than 3 seconds, excluding idle sessions and internal ops.
db.getSiblingDB("admin").aggregate([
  { $currentOp: { allUsers: true, idleSessions: false } },
  { $match: { secs_running: { $gte: 3 }, "command.$db": { $ne: "local" } } },
  { $project: { opid:1, secs_running:1, ns:1, planSummary:1, "command":1,
                waitingForLock:1, numYields:1, msg:1, client:1 } }
])

db.killOp(1247881)                 // replica set member
db.killOp("shard-02:1247881")      // through mongos: shard-qualified opid
```

⚠️ `killOp` is cooperative — the operation dies at its next yield point. A `$group` mid-spill takes seconds to die; a stuck index build will not die until it hits a checkpoint. And `killOp` on a *transaction's* operation does not abort the transaction: the session still holds its snapshot. Use `db.adminCommand({killSessions: [{id: <lsid>}]})` for that.

#### serverStatus: the fields that matter

```javascript
const s = db.serverStatus();
({ ops: s.opcounters,                 // insert/query/update/delete/getmore/command
   replOps: s.opcountersRepl,         // secondary apply rate
   conns: s.connections,              // current / available / totalCreated / active
   queueR: s.globalLock.currentQueue.readers, queueW: s.globalLock.currentQueue.writers,
   tickets: s.queues?.execution ?? s.wiredTiger?.concurrentTransactions,  // 7.0+ vs pre-7.0
   cacheDirty: s.wiredTiger.cache["tracked dirty bytes in the cache"],
   appEvict:   s.wiredTiger.cache["pages evicted by application threads"],
   scanned: s.metrics.queryExecutor.scanned,           // index keys
   scannedObj: s.metrics.queryExecutor.scannedObjects, // documents
   cursors: s.metrics.cursor.open.total, pageFaults: s.extra_info.page_faults })
```

📐 **Concurrency tickets.** Before 7.0, WiredTiger allowed a fixed **128 concurrent read** and **128 concurrent write** storage-engine transactions. Requests beyond that queue. In 7.0 MongoDB replaced the fixed pool with a dynamic controller that raises and lowers the ticket ceiling based on observed throughput, and moved the metric to `serverStatus().queues.execution`. The diagnostic is the same in both eras: **if `out` is pinned at `totalTickets` and `available` is 0, the storage engine is saturated** — no amount of application concurrency will help, and adding connections makes it worse.

🎯 `metrics.queryExecutor.scannedObjects` growing much faster than `metrics.document.returned` is the cluster-wide version of `docsExamined/nReturned`. It is the single best "somebody deployed a bad query" alarm, and it needs no per-query instrumentation.

#### mongostat, mongotop, Atlas

`mongostat --host rs0/mongo-a:27017 --rowcount 60 1` prints `insert query update delete getmore command dirty used flushes vsize res qrw arw net_in net_out conn`. `dirty` and `used` are the WT cache percentages — watch `dirty` approach 20. `qrw`/`arw` are queued/active readers-writers. `flushes` counts checkpoints; more than one per minute means something is forcing them. `mongotop 5` breaks wall-clock time down by namespace — the fastest way to answer "which collection is eating the box".

**Atlas Performance Advisor** analyzes recent slow queries and suggests indexes with an impact estimate; it is genuinely good and genuinely conservative (it will not suggest dropping anything). **Atlas Query Profiler** is a hosted view of the same slow-query stream with a scatter plot by latency — the shape of that plot (a solid band vs. sparse spikes) tells you instantly whether you have a systemic regression or a tail problem. Both are Atlas-only; self-hosted, `system.profile` plus the aggregation above is the equivalent.

#### Triage table: symptom → cause → the command that confirms it

| Symptom | Likely cause | Command that confirms |
|---|---|---|
| p99 up, CPU flat, disk reads up | working set no longer fits cache | `serverStatus().wiredTiger.cache["pages evicted by application threads"]` climbing; `iostat -x 1` read IOPS at ceiling |
| One query slow, others fine | missing/wrong index | `db.coll.find(...).explain("executionStats")` → `COLLSCAN` or `docsExamined ≫ nReturned` |
| All writes slow, reads fine | too many indexes, or dirty-cache stall | `db.coll.stats().nindexes`; `mongostat` `dirty` ≥ 15% |
| Latency spikes every ~60 s | checkpoint I/O stall | `wiredTiger.transaction["transaction checkpoint most recent time (msecs)"]` |
| Errors: "connection pool cleared" / timeouts | pool exhaustion or connection storm | `serverStatus().connections`; driver `connectionCheckOutFailed` events |
| Throughput plateaus, adding load adds only latency | ticket saturation | `queues.execution.write.available == 0` |
| Secondary lag climbing, primary fine | secondary I/O bound or index build | `rs.printSecondaryReplicationInfo()`, then `currentOp` on the secondary |
| Sudden `WriteConflict` storm | hot document or long transaction | `wiredTiger.transaction["update conflicts"]`; `$currentOp` with `transaction.parameters` |
| Disk growing, doc count flat | oplog resize, unreclaimed deletes, or orphaned chunks | `db.stats()` vs `dbStats.storageSize`; `db.getSiblingDB("local").oplog.rs.stats().maxSize` |
| Queries fine, `getmore` slow | client not consuming; cursor batching | `serverStatus().metrics.cursor.open.total`, driver batchSize |

### 7.3 Sizing, OS, and deployment

**Order of investment: RAM, then IOPS, then CPU.** MongoDB is rarely CPU-bound until you fix the other two. Estimate the working set (§7.1), target WT cache ≥ working set × 1.3, and therefore RAM ≈ (working set × 1.3) / 0.5 + 2 GB. Provision disk at **3–4× `storageSize`** to survive index builds, compaction, and oplog growth — 📐 alert at **75% full**, page at 85%, because below ~20% free both `compact` and initial sync stop being options. Measure IOPS with `iostat` and provision 2× peak; on AWS `gp3` with explicitly provisioned IOPS beats `gp2` at every size, and `io2` above ~16k IOPS on one volume. ⚠️ Never NFS, never EFS, never any shared/network filesystem on the data path. CPU: start at 1 core per ~2 000 simple ops/s, and add generously if you run zstd, TLS with high connection churn, or heavy aggregation.

**OS tuning that actually matters** (Linux):

```bash
# XFS. Not ext4 — WiredTiger has documented performance issues on ext4.
mkfs.xfs /dev/nvme1n1 && mount -o noatime /dev/nvme1n1 /var/lib/mongodb

# Transparent Huge Pages OFF — mongod warns loudly at startup if they're on.
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag

blockdev --setra 32 /dev/nvme1n1     # readahead 8–32 sectors; WT does its own
sysctl -w vm.swappiness=1            # swap allowed as a safety valve, never preferred
sysctl -w net.ipv4.tcp_keepalive_time=120   # default 7200s outlives every cloud LB
# ulimits: nofile 64000, nproc 64000, memlock unlimited
numactl --interleave=all /usr/bin/mongod -f /etc/mongod.conf
```

📐 `tcp_keepalive_time = 120` is the one people forget. Cloud load balancers and NAT gateways silently drop idle TCP flows at 350 s (AWS NLB) or 240 s; with the Linux default of 7200 s the driver never learns the socket is dead and you get mystery 30 s hangs.

**Kubernetes.** Use the **MongoDB Enterprise Kubernetes Operator** or **Community Operator** — not a hand-rolled StatefulSet. What the operator buys you: correct ordered rolling restarts, replica set reconfiguration on pod IP change, TLS cert rotation, and automated version upgrades. What you must still get right: a `StorageClass` with `volumeBindingMode: WaitForFirstConsumer`, anti-affinity so members land in different AZs, `requests == limits` for memory (⚠️ a burstable memory limit means WT sizes its cache from a number the kubelet may later take away → OOMKill mid-checkpoint), and a `terminationGracePeriodSeconds` of at least 60 so a checkpoint can finish.

**Atlas tiers and cost drivers.** Instance hours (tier × hours × nodes) dominate. Then, in rough order: storage GB-month, provisioned IOPS, backup (snapshot storage + PITR oplog retention), **data transfer**, and **Search/Vector Search nodes** which are billed as separate instances since dedicated search nodes shipped. 🔴 The two surprise line items are cross-region/internet egress (keep app and cluster in the same region and use PrivateLink, which is cheaper than public egress) and continuous backup with a long PITR window on a write-heavy cluster — you are paying to store your own oplog. Autoscaling scales compute up fast and down slowly (by design, 24 h+ between downscales) and can scale storage up but **never down**; a runaway ingest that inflates storage locks in that cost permanently.

### 7.4 The named failure modes and their fingerprints

**Working set exceeds RAM.** Fingerprint: `docsExamined` normal but latency up; `pages read into cache` rate 10–100×; disk read IOPS at the volume ceiling; `pages evicted by application threads` climbing. Fix: reduce the working set (better index so you touch fewer pages, projection so you fetch fewer, archive cold data) before you buy RAM. 🎯 A covered query (section 3) touches *zero* document pages — the cheapest working-set reduction available.

**Missing index.** Fingerprint: `COLLSCAN` in `planSummary`, `docsExamined == collection count`. Confirm with `explain("executionStats")`. Self-hosted, you can even force the issue: `db.adminCommand({setParameter:1, notablescan:1})` makes unindexed queries *error* — outstanding in staging, 🔴 never in production.

**Too many indexes.** Every index multiplies write cost and consumes cache. Fingerprint: write latency scales with `nindexes`, cache used high with low document hit rate. Find unused ones with `db.orders.aggregate([{ $indexStats: {} }])` and drop anything with `accesses.ops == 0`. ⚠️ Those counters reset on restart and are per-member, so check every node and wait at least a full business cycle — a month-end report may be an index's only user.

**Connection storm / pool exhaustion.** 📐 The math you must do: `maxPoolSize × appInstances + adminHeadroom ≤ serverConnectionLimit`. Driver default `maxPoolSize` is **100**. Forty pods × 100 = 4000 connections against an Atlas M30 (≈3000 limit) = refused connections and a cascading restart loop. Set `maxPoolSize` explicitly — 10–20 per instance is right for most services, because a pod that can't keep 20 connections busy will not benefit from 100.

📐 Long-standing Atlas per-cluster connection limits, worth memorizing: **M10 ≈ 1 500, M20/M30 ≈ 3 000, M40 ≈ 6 000, M50 ≈ 16 000, M60 ≈ 32 000, M80+ ≈ 96 000**. These are tier policy, not a protocol limit — verify against current docs before sizing. Self-hosted, `net.maxIncomingConnections` defaults to 65 536 but the real ceiling is your `ulimit -n`. ⚠️ Each connection costs ~1 MB of stack plus kernel buffers — 10 000 connections is ~10 GB of RAM you did not budget for.

**Long-running transactions pinning cache.** A transaction holds its snapshot; WiredTiger cannot evict any version newer than the oldest active snapshot. Fingerprint: cache used pinned near 95% with dirty bytes high and no obvious workload change. 📐 `transactionLifetimeLimitSeconds` defaults to **60 s** and aborts runaways — do not raise it to "fix" a slow transaction. Find them: `$currentOp` with `{ "transaction.parameters.txnNumber": {$exists: true} }`, sort by `transaction.timeOpenMicros`.

**Unbounded array growth.** A document that grows one `$push` at a time crosses page boundaries, forces rewrites of an ever-larger BSON blob, and eventually hits the 📐 **16 MB document limit** with a hard `BSONObjectTooLarge`. Fingerprint: rising write latency on one collection, `avgObjSize` climbing in `db.coll.stats()`. Use `$push` with `$slice` to cap, or the outlier/bucket pattern (section 2).

**TTL falling behind.** The TTL monitor wakes every 📐 **60 seconds** (`ttlMonitorSleepSecs`) and deletes expired documents in batches, on the **primary only** (secondaries get the deletes via oplog). If the deletion rate is below the insert rate, the collection grows forever despite the index. Check `db.serverStatus().metrics.ttl`, which reports `deletedDocuments` and `passes`. 🎯 If `passes` is incrementing but `deletedDocuments` is far below your expiry rate, TTL is the bottleneck. The real fix for high-volume expiry is not TTL at all — it is **time-partitioned collections you drop wholesale** (dropping a collection is O(1); deleting 200 M documents is not), or a time-series collection with `expireAfterSeconds`, which expires whole buckets.

**Replication lag, jumbo chunks, hot shards** are covered in sections 5 and 6; the operational fingerprints are `rs.printSecondaryReplicationInfo()` for lag and `sh.status()` plus the balancer's `config.changelog` for chunk problems.

**In-memory sort exceeding 100 MB.** 📐 `internalQueryMaxBlockingSortMemoryUsageBytes` = **104 857 600**. Pre-6.0, a `find().sort()` that exceeded it returned `Sort exceeded memory limit of 104857600 bytes` and aggregation needed `allowDiskUse: true`. Since **6.0**, `allowDiskUseByDefault` is **true**, so both aggregation and `find` blocking sorts spill to disk instead of failing. ⚠️ This is not a fix, it is a muffler: a spilling sort writes to `_tmp/` and runs 10–100× slower. The error stopped happening; the latency did not. Grep for `usedDisk: true` in the profiler.

**Cursor leaks.** 📐 Idle cursors are reaped after **10 minutes** (`cursorTimeoutMillis` = 600000). Code that opens a cursor, iterates 20 documents, and returns without closing leaks server-side state for 10 minutes each time. Fingerprint: `serverStatus().metrics.cursor.open.total` growing monotonically. ⚠️ `noCursorTimeout: true` disables the reaper entirely — every use of it is a leak waiting to happen and must be paired with an explicit `close()` in a `finally`.

### 7.5 Security

#### Authentication

| Mechanism | Availability | Use for |
|---|---|---|
| SCRAM-SHA-256 | all editions, default since 4.0 | application users, humans without SSO |
| SCRAM-SHA-1 | all, legacy | only for drivers older than 3.6 — remove it |
| x.509 | all editions | service-to-service with a PKI; **required style for member auth at scale** |
| LDAP (SASL PLAIN / proxy) | Enterprise, Atlas | central corporate identity |
| Kerberos (GSSAPI) | Enterprise | Windows/AD estates |
| AWS IAM (`MONGODB-AWS`) | Atlas (driver support 4.4+) | 🎯 apps on EC2/EKS/Lambda — **no password ever exists** |
| OIDC (`MONGODB-OIDC`) | 7.0 Enterprise, Atlas | workforce SSO and modern workload identity federation |

⚠️ Auth is not on by default in a bare `mongod`: you need `security.authorization: enabled` plus internal auth (`security.keyFile` or member x.509) — and note that setting a keyfile *implicitly* enables authorization. 🎯 On Atlas, prefer AWS IAM or OIDC over SCRAM for applications; a rotated password is an outage waiting to happen, an IAM role is not.

#### Authorization: RBAC

Roles grant **actions** on **resources**. A resource is `{db, collection}`, `{db:"", collection:"x"}` (that collection in every db), `{cluster:true}`, or `anyResource`. Users live in `admin.system.users` and authenticate against a specific database.

| Built-in role | Scope | Grants |
|---|---|---|
| `read` | db | find, listIndexes, listCollections |
| `readWrite` | db | `read` + insert/update/remove/createCollection/createIndex |
| `dbAdmin` | db | index management, stats, validate, profiling — **no data reads on user collections** |
| `userAdmin` | db | create users/roles — 🎯 effectively root, because it can grant itself anything |
| `dbOwner` | db | `readWrite` + `dbAdmin` + `userAdmin` |
| `clusterMonitor` | cluster | serverStatus, replSetGetStatus, top, $currentOp read-only |
| `clusterManager` | cluster | replica set + sharding config changes |
| `hostManager` | cluster | shutdown, killOp, logRotate |
| `clusterAdmin` | cluster | the three above + dropDatabase |
| `backup` / `restore` | cluster | what mongodump / mongorestore need |
| `readAnyDatabase` etc. | all dbs | the `*AnyDatabase` family, admin db only |
| `root` | everything | break glass only |

**Least-privilege recipes:**

```javascript
const admin = db.getSiblingDB("admin");

// 1. Application user — one database, no DDL, no index creation in prod.
admin.createRole({ role: "appRuntime", roles: [], privileges: [{
  resource: { db: "commerce", collection: "" },
  actions: ["find","insert","update","remove","listCollections","listIndexes"] }] })
admin.createUser({ user: "svc-checkout", pwd: passwordPrompt(),
  roles: [{ role: "appRuntime", db: "admin" }] })

// 2. Analyst — read-only, so $out / $merge into prod is impossible.
admin.createUser({ user: "analyst-priya", pwd: passwordPrompt(),
  roles: [{ role: "read", db: "commerce" }, { role: "read", db: "reporting" }] })

// 3. Backup user — no data mutation, no user administration.
admin.createUser({ user: "svc-backup", pwd: passwordPrompt(),
  roles: [{ role: "backup", db: "admin" }, { role: "clusterMonitor", db: "admin" }] })
```

🎯 The classic interview trap: `dbAdmin` sounds powerful but cannot read your documents; `userAdmin` sounds narrow but is a privilege-escalation primitive, so grant `userAdminAnyDatabase` only through break-glass. ⚠️ And note `readWrite` includes `createIndex` — meaning your app user can start an index build on a 400 GB collection at 2 p.m. Split runtime and migration credentials.

#### TLS, network isolation, auditing, encryption at rest

```yaml
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/ssl/mongod.pem
    CAFile: /etc/ssl/ca.pem
    allowConnectionsWithoutCertificates: false
  bindIp: 10.0.4.11,127.0.0.1     # never 0.0.0.0
security:
  clusterAuthMode: x509
```

To enable TLS on a live cluster with zero downtime, roll through the modes in order — `disabled` → `allowTLS` → `preferTLS` → `requireTLS`, one full rolling restart per step. Same for `clusterAuthMode`: `keyFile` → `sendKeyFile` → `sendX509` → `x509`. 📐 `bindIp` has defaulted to `127.0.0.1` since **3.6**, the change that ended the era of internet-exposed MongoDB; if you set `bindIpAll` you have re-created the problem.

Network layers, in order of preference on Atlas: **PrivateLink** (traffic never leaves the AWS/Azure/GCP backbone, no CIDR overlap issues, no route table changes) > **VPC peering** (cheap, but requires non-overlapping CIDRs and doesn't work transitively) > **IP access list** (necessary always, sufficient never).

**Auditing** is Enterprise/Atlas only. `--auditDestination file --auditFormat JSON --auditFilter '{ atype: { $in: ["authenticate","createUser","dropCollection","dropDatabase"] } }'`. ⚠️ Auditing every `authenticate` on a cluster with connection churn produces gigabytes per hour — filter first, then measure.

**Encryption at rest** is Enterprise (WiredTiger encrypted storage engine, AES-256, keys from KMIP or a local keyfile) or Atlas (volumes encrypted by default; customer-managed keys via AWS KMS / Azure Key Vault / GCP KMS). 🎯 Understand what it buys you: protection against a stolen disk, and a compliance checkbox. It protects you from **nothing** an authenticated attacker can do, because `mongod` decrypts transparently.

#### CSFLE and Queryable Encryption

**Client-Side Field Level Encryption** (4.2+) encrypts field values *in the driver*, before they reach the wire. The server stores ciphertext and cannot decrypt it. Key hierarchy: a **CMK** in a KMS (AWS/Azure/GCP/KMIP/local) wraps **DEKs** stored in a **key vault collection** (typically `encryption.__keyVault`) which lives in MongoDB itself.

**Explicit** encryption — you call `clientEncryption.encrypt()` per field — works in Community. **Automatic** encryption, driven by a client-side JSON schema, ⚠️ requires Enterprise or Atlas, via the `crypt_shared` library (preferred, 6.0+) or the legacy `mongocryptd` sidecar.

📐 The tradeoff you must be able to state: **deterministic** encryption (`AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic`) produces the same ciphertext for the same plaintext, so equality queries and equality-index lookups work — at the cost of leaking value frequency (an encrypted `country` field with 4 distinct ciphertexts is trivially unmasked). **Randomized** encryption leaks nothing but is unqueryable: you cannot filter, sort, or index on it.

```javascript
const DET = "AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic";
const RND = "AEAD_AES_256_CBC_HMAC_SHA_512-Random";
const client = new MongoClient(uri, { autoEncryption: {
  keyVaultNamespace: "encryption.__keyVault",
  kmsProviders: { aws: { accessKeyId: "...", secretAccessKey: "..." } },
  schemaMap: { "clinic.patients": { bsonType: "object", properties: {
    nationalId: { encrypt: { bsonType: "string", algorithm: DET, keyId: [dekId] } },
    diagnosis:  { encrypt: { bsonType: "string", algorithm: RND, keyId: [dekId] } } } } },
  extraOptions: { cryptSharedLibPath: "/usr/lib/mongo_crypt_v1.so" }
}});
```

**Queryable Encryption** (public preview 6.0, **GA in 7.0**) is the successor: fully randomized encryption that is still queryable, using server-side encrypted metadata structures. 7.0 GA supports **equality**; **range** queries went GA in **8.0**. It creates side collections named `enxcol_.<collection>.esc` and `enxcol_.<collection>.ecoc` (6.0's third `ecc` collection was removed in 7.0). 🔴 Budget for it: encrypted fields are substantially larger on disk, writes are more expensive because metadata collections are updated too, and a compaction step (`compactStructuredEncryptionData`) is needed as the ECOC grows. ⚠️ You cannot use `$lookup`, aggregation expressions, or text search on QE fields.

#### Pre-go-live security checklist

- [ ] `security.authorization: enabled`, and internal auth (keyfile or x.509) configured
- [ ] No user has `root` / `*AnyDatabase` except a break-glass account with an audited password
- [ ] `bindIp` restricted; nothing listens on a public interface; IP access list is a deny-by-default list
- [ ] `requireTLS`, valid CA chain, certificate expiry monitored with ≥30 days of alerting lead time
- [ ] Credentials from a secret manager, injected at runtime, never in an image or a repo
- [ ] Distinct credentials per service, per environment; runtime creds cannot create indexes or drop collections
- [ ] Auditing enabled for auth, user management, and DDL (if Enterprise/Atlas)
- [ ] Encryption at rest on; CMK rotation procedure written and rehearsed
- [ ] PII fields identified and covered by CSFLE or Queryable Encryption
- [ ] Backups exist, are encrypted, live in a **different account/subscription**, and a restore has actually been performed this quarter

### 7.6 Backup, recovery, and the ransomware story

| Method | Consistency | Restore speed | Scale ceiling | PITR |
|---|---|---|---|---|
| `mongodump` / `mongorestore` | per-collection; `--oplog` gives a consistent RS-wide point | slow (re-inserts + rebuilds indexes) | ~100–200 GB | replica set only |
| Filesystem / EBS / LVM snapshot | consistent if journal is on the same volume | fast (attach the volume) | TBs | with oplog replay |
| Percona Backup for MongoDB | consistent, sharded-cluster aware | good | TBs | yes, via oplog slicing |
| Atlas Cloud Backup | consistent snapshots + continuous oplog | fast, in-place restore | any | yes, 🎯 down to the second |

⚠️ `mongodump` is a **logical** backup: it reads every document through the query path, so it competes with your workload for cache, and `mongorestore` rebuilds every index from scratch. 📐 Rough numbers: restoring 500 GB via `mongorestore` takes **6–20 hours**; restoring the same data from a volume snapshot takes **minutes**. If your RTO is under an hour and your data is over ~200 GB, `mongodump` is not your DR strategy — it is your "copy one collection to staging" tool.

```bash
mongodump --uri "mongodb+srv://..." --oplog --gzip --archive=/backup/2026-07-27.gz
# Restore, replaying the oplog to an instant (seconds-since-epoch : ordinal).
mongorestore --gzip --archive=/backup/2026-07-27.gz --oplogReplay --oplogLimit "1785312000:1"
```

⚠️ `--oplog` is meaningless against a sharded cluster — there is no single oplog and no cross-shard consistent point. Use PBM or Atlas for sharded backups. Also: `mongodump` against a `mongos` produces a per-shard-inconsistent dump.

**Filesystem snapshots** are consistent for WiredTiger *provided the journal is on the same volume as the data*. If you split them, you must `db.fsyncLock()` before snapshotting and `db.fsyncUnlock()` after — and 🔴 `fsyncLock` blocks all writes, so run it against a hidden secondary, never the primary.

**Atlas continuous backup** gives point-in-time restore with a configurable window (7 days by default on cloud backup). 🎯 The interview answer for "how do you recover from `deleteMany({})` run against prod at 14:32:07": Atlas PITR restore to 14:32:06 into a **new cluster**, verify, then cut over — never restore in place over the cluster that still has 99% good data.

**RTO/RPO thinking.** RPO is bounded by your backup cadence and, for PITR, by oplog coverage. RTO is bounded by restore mechanics, and is what people always underestimate. 📐 Write both numbers down, then run a **restore drill quarterly** and record the real elapsed time. A backup you have never restored is a hypothesis.

**Ransomware / hard delete.** The threat model is an attacker with valid credentials, so encryption at rest is irrelevant. Three things help: backups in a **separate cloud account** with an independent IAM trust boundary, object-lock immutability, and a retention policy the production identity cannot shorten; a **delayed replica set member** (`secondaryDelaySecs`, renamed from `slaveDelay` in 5.0) — hidden, priority 0, delayed 3600 s, a live mountable copy of the database as of an hour ago, which has saved more people from bad migrations than from attackers; and alerting on mass-delete signatures (`opcounters.delete` spiking, `dropDatabase`/`dropCollection` in the audit log).

```javascript
cfg = rs.conf();
cfg.members[3] = { _id: 3, host: "mongo-d:27017", priority: 0, hidden: true, secondaryDelaySecs: 3600 };
rs.reconfig(cfg)
```

### 7.7 Upgrades and maintenance

**featureCompatibilityVersion (FCV)** is the mechanism that makes upgrades reversible. Binaries at version N with FCV N−1 refuse to persist any on-disk format or feature that N−1 cannot read, so you can roll the binaries back. You set FCV forward *only after* every node runs the new binary and you are confident.

```javascript
db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 })
db.adminCommand({ setFeatureCompatibilityVersion: "8.0", confirm: true })  // confirm required since 7.0
```

📐 **You cannot skip major versions.** 6.0 → 8.0 requires going through 7.0. And you must be at FCV N−1 before installing binary N.

**Replica set rolling upgrade:** upgrade secondaries one at a time (stop, swap binary, start, wait for `SECONDARY` and lag ≈ 0) → `rs.stepDown(120)` on the primary and wait for an election → upgrade the old primary → soak for hours or days → `setFeatureCompatibilityVersion`.

**Sharded cluster upgrade:** `sh.stopBalancer()` (⚠️ and *verify* with `sh.getBalancerState()` **and** `sh.isBalancerRunning()`) → upgrade the **config server replica set** → upgrade **each shard** replica set → upgrade **all `mongos`** → `sh.startBalancer()` → `setFeatureCompatibilityVersion`.

🎯 The rule to remember: **upgrade from the bottom of the stack up (config → shards → mongos); downgrade from the top down (setFCV → mongos → shards → config).** A newer `mongos` talking to older shards is the failure case you are avoiding.

⚠️ Downgrade is blocked if you used a feature the older FCV cannot represent — a new index type, a new collection option, certain time-series changes. `setFeatureCompatibilityVersion` to the lower value will *fail with a specific message* naming the offending object; that failure is a feature, not a bug.

**Index builds.** Since **4.2** there is only one index build algorithm (the hybrid build); the `background: true` option is accepted and ignored. Since **4.4**, builds are coordinated across the replica set with a `commitQuorum` (default `"votingMembers"`), meaning the primary waits for the quorum before committing — so an index does not become available on the primary while a lagging secondary is still building. 4.4 also made builds **resumable** across a clean restart.

🎯 For very large collections on a busy cluster, the **rolling index build** is still the right play: take one secondary out of the replica set (restart it standalone on a different port), build the index, restart it as a member, let it catch up, repeat; do the primary last after a stepdown. Zero impact on the serving nodes. Atlas does this for you when you build via the UI/API on a sufficiently large cluster.

⚠️ Do not build indexes during a version upgrade window. An in-progress build blocks FCV changes and complicates rollback.

**Safe schema migration playbook** (MongoDB has no `ALTER TABLE`, so you own the sequencing): (1) deploy code that **writes both** shapes and **reads old with a fallback to new** — behaviorally a no-op; (2) backfill in `_id`-bounded batches, throttled, with `maxTimeMS`, off-peak, tracking progress in a control collection so it is resumable; (3) deploy code that reads the new shape; (4) instrument the fallback path with a counter and wait until it is zero for a full business cycle; (5) drop the old field and the dual-write. Steps 1 and 5 are separate deploys days apart. Skipping step 4 is how people discover the monthly batch job.

### 7.8 Driver and application practice

🎯 **One `MongoClient` per process, created at startup, never per request.** The client owns a connection pool, a topology monitor, and a server-selection loop. Creating one per request means a fresh TCP + TLS handshake + `hello` round trip per request, and the pool never warms.

```javascript
const client = new MongoClient(process.env.MONGODB_URI, {
  maxPoolSize: 20,          // NOT the default 100 — see the pool math in §7.4
  minPoolSize: 5,           // pre-warm; avoids handshake latency on the first burst
  maxIdleTimeMS: 60_000,
  serverSelectionTimeoutMS: 5_000,  // default 30 000 — far too long for a web request
  connectTimeoutMS: 10_000,
  timeoutMS: 8_000,         // CSOT: one deadline over selection + socket + server time
  retryWrites: true, retryReads: true,   // both default true
  compressors: ["zstd", "snappy"],
  appName: "checkout-api"   // 🎯 surfaces in currentOp and the slow log — always set it
});
await client.connect();     // fail fast at boot, not on the first request
```

📐 **`appName` is free and invaluable.** When `$currentOp` shows a runaway aggregation, `client.appName` tells you which of your 30 services to page.

**Timeouts.** The modern answer is `timeoutMS` (client-side operation timeout, CSOT): one deadline covering server selection, connection checkout, socket I/O, and server-side execution, propagated to the server as `maxTimeMS`. Where CSOT is unavailable, set the individual knobs and pass `maxTimeMS` per query — `orders.find({tenantId, status: "PENDING"}).maxTimeMS(3000)`.

⚠️ Without `maxTimeMS`, killing the client does **not** kill the query. The socket closes, the driver moves on, and `mongod` happily finishes a 40-second `COLLSCAN` for a user who left. Under a retry loop this is how one bad query becomes a hundred concurrent bad queries.

**Which errors to retry.** Retryable writes (default since drivers for 3.6/server 4.2) automatically retry **once** on a transient network error or a primary stepdown — but only for single-document, non-`multi` writes, and only against a replica set or sharded cluster. `updateMany` and `deleteMany` are **not** retryable.

| Error | Retry? | Note |
|---|---|---|
| `MongoNetworkError`, `NotWritablePrimary` (10107), `PrimarySteppedDown` (189) | yes | driver usually handles it |
| `WriteConflict` (112) | yes, with jitter | in a transaction, use `withTransaction` |
| `TransientTransactionError` label | yes, whole txn | `withTransaction` does this |
| `UnknownTransactionCommitResult` label | yes, commit only | commit is idempotent by txnNumber |
| Duplicate key (11000) | **no** | it means your write already succeeded, or your key is wrong |
| `ExceededTimeLimit` (50) | no, fix the query | |
| Document validation failure (121) | no | |

**Idempotency.** Assume every write may be applied twice. Derive `_id` from a business key (`_id: "order:" + externalOrderId`) so a duplicate insert fails with 11000 instead of creating a second order, and use `updateOne(..., { upsert: true })` with `$setOnInsert` for create-or-noop.

**Testing.** `mongodb-memory-server` (Node) downloads a real `mongod` and runs it on an ephemeral port — real query semantics, fast, but single-node. **Transactions and change streams require a replica set**, so start it with `replSet` and `initiate()`, or use **Testcontainers** with the official `mongo` image. ⚠️ Never test against an in-process fake (`mongo-mock` and friends): they implement query semantics approximately, and "approximately" is where your bugs live.

**ODM tradeoffs (Node):**

| | Mongoose | Native driver | Prisma (Mongo) |
|---|---|---|---|
| Schema/validation | rich, app-side | none (use `$jsonSchema` server-side) | generated types, strict |
| Query surface | subset; escape hatch via `.collection` | 100% | notable gaps (no full aggregation) |
| Overhead | hydration into documents: 2–5× CPU/alloc per doc | ~none | moderate |
| Aggregation | passthrough, loses typing | native | limited — you drop to `$runCommandRaw` |
| Migrations | none built in | none | `db push`, no real migrations on Mongo |
| Verdict | 🎯 great for CRUD-heavy apps with a stable schema | 🎯 correct for high-throughput and aggregation-heavy services | good DX if your access patterns are simple |

If you use Mongoose: `.lean()` on every read path that does not need document methods — it returns plain objects and skips hydration, typically a **2–5× CPU reduction** on large result sets. Set `strict: "throw"` so a typo in a field name errors rather than silently dropping the value. And understand `populate()`: it is a **client-side join**, issuing one extra query per populated *path* (batched with `$in`), not per document — but it becomes a genuine N+1 the moment you populate inside a loop, populate a virtual per document, or nest populates. It also cannot filter or sort the parent by a child field, because the parent query has already run. ⚠️ If you find yourself populating three levels deep, your schema is relational and section 2 has the answer.

Python: **PyMongo** for sync, **Motor** for asyncio (Motor is in maintenance mode now that PyMongo ships a native async API, from 4.13+), **Beanie** as a Pydantic-backed ODM over Motor.

```python
from pymongo import MongoClient
client = MongoClient(uri, maxPoolSize=20, serverSelectionTimeoutMS=5000, appname="pricing-worker")
cur = client.commerce.orders.find({"tenantId": tid}, {"total": 1}).max_time_ms(3000)
```
⚠️ PyMongo's `MongoClient` is **fork-unsafe**. Under `gunicorn` with `preload_app`, create the client in a `post_fork` hook, not at import time.

**Observability.** Every driver emits **command monitoring** events (`commandStarted`/`Succeeded`/`Failed`) and **SDAM** events (topology and server heartbeat changes). Wire them to your tracer:

```javascript
client.on("commandSucceeded", e =>
  metrics.histogram("mongo.cmd.ms", e.duration, { cmd: e.commandName, db: e.databaseName }));
client.on("connectionCheckOutFailed", e =>   // 🎯 the pool-exhaustion alarm
  metrics.increment("mongo.pool.checkout_failed", { reason: e.reason }));
```

The OpenTelemetry MongoDB instrumentations hook exactly these events. 🎯 `connectionCheckOutFailed` and pool `waitQueue` duration are the two client-side metrics that tell you about a server problem *before* the server metrics do, because the queue builds in your process first.

### 7.9 Production readiness checklist

- [ ] Replica set with ≥3 data-bearing members across ≥3 availability zones (section 5)
- [ ] `w: "majority"` for anything you cannot lose; read concern chosen deliberately per query
- [ ] Profiler at level 1 with a sane `slowms`; slow log shipped to your log platform with `queryHash` parsed out
- [ ] Alerts on: replication lag, cache dirty %, `pages evicted by application threads`, ticket availability, connections vs. tier limit, disk ≥75%, oplog window < 24 h, `scannedObjects/returned` ratio
- [ ] Oplog sized for ≥24 h of peak write volume (`rs.printReplicationInfo()`)
- [ ] `maxPoolSize × instances` verified against the server connection limit, with headroom for ops tooling
- [ ] `maxTimeMS`/`timeoutMS` on every application query; `appName` set on every client
- [ ] Index review done: no unused indexes (`$indexStats`), no redundant prefixes, no `COLLSCAN` in the top-20 by total time
- [ ] Schema validation (`$jsonSchema`) on critical collections, `validationAction: "error"`
- [ ] Backups automated, encrypted, cross-account, **and restored in a drill within the last 90 days**
- [ ] FCV matches the running binary version, and the upgrade runbook is written
- [ ] Security checklist from §7.5 complete
- [ ] Load test at 3× expected peak, with a realistic working-set size — not an empty database

### 7.10 On-call runbook

**"Queries suddenly slow."**
1. `db.serverStatus().wiredTiger.cache["pages evicted by application threads"]` — nonzero and climbing → cache pressure.
2. `db.getSiblingDB("admin").aggregate([{$currentOp:{allUsers:true}}, {$match:{secs_running:{$gte:3}}}])` — is one op eating the box?
3. `db.system.profile` aggregation from §7.2 for the last 15 minutes, sorted by `totalMs`.
4. `db.serverStatus().queues.execution` (7.0+) — tickets exhausted → storage saturated, not a query problem.
5. Diff the top query shapes' `planSummary` against yesterday: a plan flip (section 3) looks exactly like a slow query but is fixed by `planCacheClear` or a hint, not an index.

**"Primary stepped down."**
1. `rs.status()` — who is primary now, what are `optimeDate` and `lastHeartbeatMessage` per member?
2. Grep `mongod.log` on the old primary for `"Starting an election"` / `"transition to SECONDARY"` and the reason.
3. `rs.printSecondaryReplicationInfo()` — did a secondary fall behind and force it, or did the primary lose heartbeats?
4. Check the host: OOM in `dmesg`, disk full, network partition, or a `k8s` eviction.
5. Confirm the app recovered: retryable writes should have absorbed it; if you see sustained `NotWritablePrimary`, someone is caching a stale topology (usually a client created before the URI listed all members).

**"Disk filling."**
1. `db.stats()` and `db.getSiblingDB("local").oplog.rs.stats()` — is it data, or did the oplog auto-grow?
2. `du -sh /var/lib/mongodb/*` and `ls -la .../diagnostic.data` — check `journal/` and `_tmp/` (a spilling sort or index build).
3. `db.currentOp()` for an in-progress index build (it needs scratch space roughly the size of the index).
4. Any collection with a huge `storageSize` but small `size`? That is unreclaimed deleted space → `compact` on a secondary, or resync.
5. 🔴 Expand the volume **first**, diagnose second. A full disk takes the node down hard, and on a replica set a full disk on the primary means an election plus a node that may not restart cleanly.

**"Replication lag climbing."**
1. `rs.printSecondaryReplicationInfo()` — which member, how far behind, and is it growing linearly?
2. On the lagging secondary: `db.currentOp()` for a foreground index build or a long-running read holding things up.
3. `db.serverStatus().metrics.repl.apply.batches` and `.ops` on the secondary vs. `opcounters` on the primary — is it apply-bound?
4. `iostat -x 1` on the secondary — an undersized disk on one member is the single most common cause.
5. Check for a large `deleteMany`/`updateMany` on the primary: it produces one oplog entry per document, and secondaries must apply them all. 📐 A 50 M-document delete generates 50 M oplog entries and will blow through both your oplog window and your lag SLO.

**"Connections maxed."**
1. `db.serverStatus().connections` — `current` vs `available`, and `totalCreated` (a huge `totalCreated` means churn, i.e. someone is creating clients per request).
2. `db.getSiblingDB("admin").aggregate([{$currentOp:{allUsers:true, idleConnections:true}}, {$group:{_id:"$appName", n:{$sum:1}}}])` — which service is holding them.
3. Redo the pool math: `maxPoolSize × replicas` for every deployment against this cluster.
4. Client side: `connectionCheckOutFailed` events and pool wait-queue time — if the pool is exhausted but the server is idle, the queries are slow, not the pool.
5. Emergency lever: `db.adminCommand({ dropConnections: 1, hostAndPort: ["10.0.4.99:51234"] })` to shed a single misbehaving client, or scale the offending deployment down. ⚠️ Restarting `mongod` to "clear connections" causes an election and a thundering herd of reconnects that will exhaust the limit again in seconds.


---

