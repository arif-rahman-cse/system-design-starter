# PostgreSQL Internals

## 1. Storage Architecture

### Pages (Blocks)

PostgreSQL stores data in **8 KB pages** (configurable at compile time). Every file — tables, indexes, visibility maps — is divided into these fixed-size pages.

A page has this layout:

```
┌──────────────────────────────────────┐
│  PageHeader (24 bytes)               │  ← LSN, checksum, flags, free space ptrs
├──────────────────────────────────────┤
│  ItemId Array (4 bytes × n)          │  ← Line pointers: (offset, length, flags)
├──────────────────────────────────────┤
│  Free Space                          │
├──────────────────────────────────────┤
│  Tuples (heap tuples, grow upward)   │
└──────────────────────────────────────┘
```

- **ItemId** (line pointer): offset + length + flags for each tuple
- **PageHeader** fields: `pd_lsn` (last WAL record), `pd_lower` (end of item array), `pd_upper` (start of tuple data), `pd_special` (for indexes)

### Heap Files

Each table has:

- **Main fork** (`base/<db_oid>/<rel_oid>`): actual row data
- **Free Space Map (FSM)**: tracks free space per page for INSERT
- **Visibility Map (VM)**: 2 bits per page — all-visible, all-frozen — avoids scanning dead tuples during VACUUM

Files grow in **1 GB segments** (`_1`, `_2`, etc.).

---

## 2. Tuple (Row) Format

Every row is a **HeapTuple**:

```
┌───────────────────────────────────────────────────────────┐
│  t_xmin    (4)  │  t_xmax    (4)  │  t_cid / t_xvac  (4) │
│  t_ctid    (6)  │  t_infomask2(2) │  t_infomask      (2)  │
│  t_hoff    (1)  │  [null bitmap]  │  [OID if any]         │
├───────────────────────────────────────────────────────────┤
│  Column Data (with alignment padding)                      │
└───────────────────────────────────────────────────────────┘
```

| Field | Meaning |
|---|---|
| `t_xmin` | XID of the transaction that inserted this tuple |
| `t_xmax` | XID of the transaction that deleted/updated this tuple (0 = live) |
| `t_ctid` | (page, offset) pointer — points to newer version if updated |
| `t_infomask` | flags: XMIN_COMMITTED, XMAX_INVALID, HAS_NULL, etc. |
| `t_hoff` | offset to actual data (accounts for null bitmap) |

**UPDATE** in Postgres = INSERT a new tuple version + mark old tuple's `t_xmax`. This is the heart of MVCC.

---

## 3. MVCC (Multi-Version Concurrency Control)

### Snapshot Isolation

When a transaction starts, it takes a **snapshot**:

```
Snapshot = {
  xmin:   lowest active XID (tuples from before this are visible)
  xmax:   next XID to be assigned (tuples ≥ this are invisible)
  xip[]:  list of currently active XIDs (their tuples are invisible)
}
```

A tuple version is **visible** to a snapshot if:

1. `t_xmin` committed AND `t_xmin < snapshot.xmax` AND `t_xmin` not in `xip[]`
2. `t_xmax` is 0, or `t_xmax` not committed, or `t_xmax` is the reader's own XID

This is evaluated per tuple without any locking — **readers never block writers**.

### Transaction Isolation Levels

| Level | Implemented via |
|---|---|
| READ COMMITTED | Fresh snapshot per statement |
| REPEATABLE READ | Single snapshot for entire transaction |
| SERIALIZABLE | SSI (Serializable Snapshot Isolation) using predicate locks |

PostgreSQL does **not** implement READ UNCOMMITTED (it falls back to READ COMMITTED).

### XID Wraparound

XIDs are 32-bit integers — they **wrap around** every ~2.1 billion transactions. PostgreSQL uses modular arithmetic: any XID more than 2^31 transactions in the past is treated as "in the future."

VACUUM freezes old tuples by replacing their `t_xmin` with a special `FrozenTransactionId` (2), making them permanently visible. `autovacuum_freeze_max_age` (default 200M) controls when this is forced.

---

## 4. WAL (Write-Ahead Log)

### Purpose

Before any change is written to a data page, a **WAL record** describing that change is written to the WAL log. This guarantees durability without `fsync`-ing every data page on every write.

### WAL Record Structure

```
XLogRecord {
  xl_tot_len    total length
  xl_xid        transaction ID
  xl_prev       pointer to previous record (for backward scan)
  xl_info       flags + rmgr info
  xl_rmid       resource manager (Heap, Btree, XLOG, etc.)
  [block refs]  which pages this record affects
  [data]        the actual change
}
```

### LSN (Log Sequence Number)

A monotonically increasing `uint64` byte offset into the WAL stream. Every page header stores the LSN of the last WAL record that modified it. Recovery replays WAL records only if their LSN > the page's stored LSN.

### Checkpoints

Periodically PostgreSQL flushes all dirty shared buffers to disk and writes a checkpoint record. This bounds how far back WAL replay must go on crash recovery. Controlled by `checkpoint_timeout` and `max_wal_size`.

### WAL and Replication

WAL is the replication unit. A standby connects, streams WAL bytes, and replays them — this is **streaming replication**. Logical replication decodes WAL records into higher-level row changes.

---

## 5. Buffer Manager (Shared Buffers)

### Structure

`shared_buffers` (default 128 MB, recommended 25% of RAM) is a **fixed-size array of 8 KB frames** in shared memory.

Each frame has a **BufferDescriptor**:

```
BufferDesc {
  tag:          (relfilenode, forknum, blocknum)  ← which page
  state:        ref count, usage count, dirty flag, io_in_progress
  content_lock: LWLock for reading/writing page content
  io_lock:      LWLock for I/O operations
}
```

### Clock-Sweep Eviction

PostgreSQL uses a **clock sweep** (approximation of LRU):

- Each buffer has a `usage_count` (0–5)
- Clock hand sweeps; if `usage_count > 0`, decrement and skip; if 0, evict
- On access, `usage_count` is incremented

### Buffer Lookup

A **hash table** maps `(relfilenode, fork, blocknum) → buffer slot`. Protected by **BufMappingLock** (partitioned into 128 partitions to reduce contention).

---

## 6. Lock Manager

### Table-Level Lock Modes

PostgreSQL has **8 table-level lock modes** from weakest to strongest:

| Lock Mode | Acquired by |
|---|---|
| ACCESS SHARE | SELECT |
| ROW SHARE | SELECT FOR UPDATE/SHARE |
| ROW EXCLUSIVE | INSERT, UPDATE, DELETE |
| SHARE UPDATE EXCLUSIVE | VACUUM, CREATE INDEX CONCURRENTLY |
| SHARE | CREATE INDEX |
| SHARE ROW EXCLUSIVE | — |
| EXCLUSIVE | — |
| ACCESS EXCLUSIVE | DROP, TRUNCATE, LOCK TABLE |

### Row-Level Locks

Stored **in the tuple itself** via `t_infomask` bits (`XMAX_EXCL_LOCK`, `XMAX_KEYSHR_LOCK`). No central lock table entry unless there's contention — then a **heavy-weight lock** is taken.

### Deadlock Detection

A background cycle detector runs every `deadlock_timeout` (default 1s). It builds a **wait-for graph** and aborts one transaction to break the cycle.

---

## 7. Query Execution Pipeline

```
SQL Text
   │
   ▼
Parser          → Parse tree (raw AST)
   │
   ▼
Analyzer        → Query tree (semantic analysis, OID resolution)
   │
   ▼
Rewriter        → Rule system, view expansion
   │
   ▼
Planner/Optimizer → Plan tree (cheapest cost path)
   │
   ▼
Executor        → Result rows
```

### Planner / Cost Model

The planner is **cost-based**, using statistics from `pg_statistic` (populated by ANALYZE):

- Row count estimates from histogram bounds, MCV (most common values), null fraction
- **Selectivity** estimation per predicate
- Cost units: `seq_page_cost` (default 1.0), `random_page_cost` (default 4.0), `cpu_tuple_cost`, `cpu_operator_cost`

Plan nodes form a tree:

- **Scan nodes**: SeqScan, IndexScan, IndexOnlyScan, BitmapHeapScan
- **Join nodes**: NestedLoop, HashJoin, MergeJoin
- **Aggregation**: Agg (hash or sorted), WindowAgg
- **Other**: Sort, Limit, LockRows

### Executor Model: Volcano / Iterator

Each plan node implements `Init / ExecProcNode (GetNext) / End`. The executor **pulls** rows top-down — `LIMIT` stops early by simply not calling `GetNext` again. Parallelism adds `Gather` / `GatherMerge` nodes that collect from parallel workers.

---

## 8. Indexes

### B-Tree (default)

- Balanced tree of pages; leaf pages linked in a doubly-linked list for range scans
- All operations O(log N)
- Supports: `=`, `<`, `>`, `BETWEEN`, `LIKE 'prefix%'`, `ORDER BY`, `NULLS FIRST/LAST`
- Pages: meta page → root → internal → leaf

### GiST (Generalized Search Tree)

Framework for extensible indexes. Each operator class defines how to split pages and test predicates. Used for: PostGIS geometry, full-text `tsvector`, range types.

### GIN (Generalized Inverted Index)

Stores `(key → list of heap pointers)`. Ideal for full-text search and `@>` containment on arrays/JSONB. Slow inserts (pending list batched via `gin_pending_list_limit`), very fast lookup.

### BRIN (Block Range Index)

Stores min/max (or other summaries) per range of pages. Tiny size (~handful of pages), useful on naturally ordered data (timestamps, sequential IDs). Very coarse — many false positives require heap recheck.

### Hash

O(1) equality lookups. WAL-safe since Postgres 10. No range support, rarely wins over B-tree in practice.

---

## 9. VACUUM & Autovacuum

### Why VACUUM?

Dead tuples (from UPDATE/DELETE) are not removed in-place — they stay on pages until VACUUM reclaims them. Without VACUUM:

1. **Table bloat** — pages fill with dead tuples, slowing seq scans
2. **XID wraparound** — transaction IDs exhaust and old data becomes inaccessible

### What VACUUM Does

1. Scans table pages, marks dead tuple slots as reusable in the FSM
2. Updates the Visibility Map (sets all-visible bit when all tuples on a page are visible to all transactions)
3. Freezes old tuples (replaces XID with FrozenXID) to prevent wraparound
4. Updates `pg_class.relpages` / `reltuples`

### VACUUM FULL

Rewrites the entire table into a new file — reclaims space back to OS. Requires `ACCESS EXCLUSIVE` lock. Prefer `pg_repack` for online repack.

### Autovacuum

Background daemon that triggers VACUUM/ANALYZE automatically based on:

```
threshold = autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × reltuples
```

Default: `50 + 0.2 × rows`. Can be tuned per-table:

```sql
ALTER TABLE orders SET (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_analyze_scale_factor = 0.005
);
```

---

## 10. Write Path (End-to-End)

```
Client INSERT
    │
    ▼
1.  Parse / Plan / Execute (in backend process)
    │
    ▼
2.  Find a free slot in shared_buffers
    (or load page from disk via buffer manager)
    │
    ▼
3.  Acquire row-level lock (in tuple xmax field)
    │
    ▼
4.  Write WAL record to WAL buffer (shared memory)
    │
    ▼
5.  Modify the page in shared_buffers (mark dirty)
    │
    ▼
6.  At COMMIT: flush WAL buffer to disk (fsync / sync_commit)
    │
    ▼
7.  Return success to client
    │
    ▼
8.  Later: bgwriter/checkpointer flushes dirty data pages to disk
```

> **Key insight**: Step 6 (WAL flush) is what makes a commit durable, not flushing the data pages. Data pages are written lazily.

---

## 11. Process Architecture

PostgreSQL is **multi-process**, not multi-threaded:

```
postmaster (PID 1 of cluster)
  ├── background writer      ← flushes dirty pages to disk
  ├── checkpointer           ← writes checkpoints
  ├── walwriter              ← flushes WAL buffers
  ├── autovacuum launcher    ← spawns autovacuum workers
  ├── stats collector        ← aggregates pg_stat_* views
  ├── logical replication launcher
  └── backend (per connection)   ← one OS process per client
```

Each backend process has its own **local memory**:

| Parameter | Scope |
|---|---|
| `work_mem` | Per sort/hash operation (one complex query can use multiples) |
| `maintenance_work_mem` | VACUUM, CREATE INDEX, etc. |
| `temp_buffers` | Temporary tables |

---

## 12. Key `pg_catalog` Views for Internals Exploration

| View / Extension | What It Exposes |
|---|---|
| `pg_stat_user_tables` | seq/index scans, live/dead tuples, last vacuum/analyze |
| `pg_stat_user_indexes` | index scans, tuples read/fetched |
| `pg_statio_user_tables` | heap/index blocks hit vs. read (cache hit ratio) |
| `pg_locks` | current lock waits |
| `pg_stat_activity` | running queries, wait events |
| `pg_stat_bgwriter` | checkpoint stats, buffer evictions |
| `pg_class` | `relpages`, `reltuples` — planner statistics |
| `pageinspect` | raw page/tuple contents |
| `pg_buffercache` | what's currently in shared_buffers |

### Useful Diagnostic Queries

```sql
-- Cache hit ratio (aim for > 99%)
SELECT
  sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) AS cache_hit_ratio
FROM pg_statio_user_tables;

-- Tables with most dead tuples (candidates for VACUUM)
SELECT relname, n_dead_tup, n_live_tup,
       round(n_dead_tup::numeric / nullif(n_live_tup, 0) * 100, 2) AS dead_pct,
       last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;

-- Currently waiting locks
SELECT pid, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';

-- Bloat estimate per table
SELECT relname, relpages,
       pg_size_pretty(pg_relation_size(oid)) AS size
FROM pg_class
WHERE relkind = 'r'
ORDER BY relpages DESC
LIMIT 10;
```

---

## 13. Summary: How the Layers Fit Together

```
Client Query
     │
     ▼
 Backend Process
     │  (parse → analyze → rewrite → plan → execute)
     │
     ▼
 Buffer Manager  ←──── Disk (heap files, FSM, VM)
     │
     ├── Lock Manager   (table + row level)
     ├── WAL            (durability before data pages hit disk)
     └── MVCC           (tuple visibility per snapshot)
          │
          ▼
     Autovacuum  ←── dead tuple cleanup, freeze, statistics
```

Every read hits the buffer manager first (shared_buffers), then disk. Every write goes through WAL before touching the buffer. MVCC means old tuple versions coexist until VACUUM cleans them up.
