**Table Locks:** Redshift uses table-level locks for write operations. If multiple users try to insert at the same time, some queries may be blocked until the lock is released.

**Deadlocks:** If multiple transactions are inserting data and depend on other transactions, deadlocks can occur.

**WLM Queueing:** If too many concurrent queries are running, Redshift’s Workload Management (WLM) queues can become overloaded, leading to query queuing and delays

**Increased Table Vacuuming Needs:** Multiple inserts can result in fragmented data, requiring frequent VACUUM operations to reclaim space.

**Primary Key Violations:** If multiple processes insert rows with the same primary key, data inconsistencies can arise.

---

**Best Practices to Handle Concurrent Inserts in Redshift**

1) Use COPY Command Instead of INSERT: Load data in bulk from S3 using COPY instead of using multiple INSERT statements
2) Use staging tables or temporary tables before merging into the main table.
3) Ensure data is evenly distributed across nodes to avoid hotspots
4) Best data distribution technique

---

Data Distribution Methods

1. EVEN Distribution
* Data is distributed evenly across all slices in a round-robin fashion.
* No consideration for column values.
* Best for tables that don’t participate in joins or aggregations frequently.

✅ When to Use:

Small lookup tables.
Tables with unpredictable query patterns.

