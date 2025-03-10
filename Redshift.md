
<img width="477" alt="image" src="https://github.com/user-attachments/assets/4fc7b273-9136-4c63-9185-b32db522de6c" />


<img width="163" alt="image" src="https://github.com/user-attachments/assets/14129814-a4b6-469c-a38a-686784c2eb62" />
<img width="210" alt="image" src="https://github.com/user-attachments/assets/c7551af1-13d5-4bac-9fd7-5cee44db6849" />

<img width="188" alt="image" src="https://github.com/user-attachments/assets/88673230-5f04-4b8f-b97c-99734c4564cb" />

<img width="161" alt="image" src="https://github.com/user-attachments/assets/1746a052-f5ec-4f21-bd6a-0670f05a959f" />



<img width="214" alt="image" src="https://github.com/user-attachments/assets/b6c7aae0-f970-44cd-b9bf-9984f8fcdfa1" />

<img width="541" alt="image" src="https://github.com/user-attachments/assets/22bf23ff-c1e7-4872-89dc-308e1b219e56" />

<img width="517" alt="image" src="https://github.com/user-attachments/assets/b7ac5869-b2b2-42c2-996c-8e26636f0c18" />

<img width="455" alt="image" src="https://github.com/user-attachments/assets/effb11b7-e54f-4c87-9903-5cb21de70d0f" />

<img width="506" alt="image" src="https://github.com/user-attachments/assets/7fdef201-c6e3-4bc0-9ecd-7edeef0029b6" />

<img width="367" alt="image" src="https://github.com/user-attachments/assets/8d66e321-5ded-4b79-9fb3-425e1347aedc" />


**important internal tables:-**
---
STV_LOCKS<br>
stv_recents<br>
STV_BLOCKED_REQUESTS<BR>
STL_LOAD_ERRORS<BR>
STL_WLM_QUERY_STATE<BR>

<img width="566" alt="image" src="https://github.com/user-attachments/assets/082902d2-877d-4042-9e47-23f872866fda" />

<img width="593" alt="image" src="https://github.com/user-attachments/assets/20c69309-8dae-4c0b-8196-e613e4fbb8c8" />

<img width="568" alt="image" src="https://github.com/user-attachments/assets/bedecac8-e719-4bb3-957a-404144434215" />

<img width="557" alt="image" src="https://github.com/user-attachments/assets/69828a2c-709d-474a-a6e5-334283ce8de8" />

<img width="542" alt="image" src="https://github.com/user-attachments/assets/cefb13f7-a3ca-4c9f-ab8d-65db7c51bb92" />


**SQL Queries**
---
SELECT * FROM STV_BLOCKED_REQUESTS;<BR>
SELECT * FROM STV_LOCKS;<BR>
SELECT userid, query, starttime, endtime, total_exec_time 
FROM STL_QUERY 
ORDER BY endtime DESC 
LIMIT 10;<BR>
SELECT userid, query, total_exec_time, database
FROM STL_QUERY
ORDER BY total_exec_time DESC
LIMIT 10;<BR>
SELECT service_class, num_queued_queries, queue_start_time 
FROM STL_WLM_QUERY_STATE 
ORDER BY queue_start_time DESC;<BR>
SELECT * FROM STL_WLM_QUERY_STATE ORDER BY queue_start_time DESC;<BR>

**sortkey**
---
In Amazon Redshift, you cannot directly modify the sort key of an existing table. Instead, you need to create a new table with the desired sort key and then copy the data from the old table to the new one

if you want to use the original table name only then do the following


ALTER TABLE old_table RENAME TO old_table_backup;


ALTER TABLE new_table RENAME TO old_table;

**Serialization Error**
---
A serialization error in Amazon Redshift typically occurs due to transaction conflicts, where multiple transactions try to update the same data simultaneously. This is common in high-concurrency workloads.

**Solution:-**

Use BEGIN; LOCK TABLE my_table IN EXCLUSIVE MODE;

Long-Running Transactions Holding Locks
A long-running transaction can hold locks on a table, causing other transactions to fail with serialization errors.
Solution:

Run SELECT * FROM STV_LOCKS; to check for locks.

**Abort long-running transactions using**

SELECT pg_terminate_backend(pid)
FROM stv_recents
WHERE pid = <process_id>;

If two transactions are waiting on each other to release locks, Redshift may raise a serialization error.

SELECT * FROM STV_BLOCKED_REQUESTS;
---
Retries in case of serialization error
If your ETL jobs fail due to serialization errors, consider implementing retries

<img width="380" alt="image" src="https://github.com/user-attachments/assets/c5940402-eb56-498d-9c39-e07061fd5d8b" />



---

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

**Data Distribution Methods**

**1. EVEN Distribution**
* Data is distributed evenly across all slices in a round-robin fashion.
* No consideration for column values.
* Best for tables that don’t participate in joins or aggregations frequently.

✅ When to Use:

Small lookup tables.
Tables with unpredictable query patterns.

**2. KEY Distribution**
Rows are distributed based on the values in a specific distribution key (DISTKEY) column.
Rows with the same DISTKEY value are stored on the same slice.
Helps optimize joins and aggregations by co-locating related data.
✅ When to Use:

When joining large tables on the same DISTKEY.
When aggregating data on a specific key.
🔴 Caution:

Poor choice of DISTKEY (e.g., highly skewed values) can lead to uneven data distribution and performance issues.

**3. ALL Distribution**
The entire table is copied to every node.
Eliminates data movement across nodes for joins but increases storage and write costs.
✅ When to Use:

Small dimension tables frequently joined with large fact tables.
Lookup/reference tables.
🔴 Caution:

Not suitable for very large tables, as it increases storage and maintenance overhead.

<img width="596" alt="image" src="https://github.com/user-attachments/assets/e139e223-d126-4296-b7fc-81d590f2c4e4" />

<img width="527" alt="image" src="https://github.com/user-attachments/assets/52118990-2e11-4516-9efb-0f0b99abf24f" />

<img width="442" alt="image" src="https://github.com/user-attachments/assets/c14ea033-70b5-4552-8aeb-fc9a6be121d8" />

What are sort keys in Redshift, and how do they impact query performance?
---
Sort keys determine the order in which data is stored within a table. There are two types:

**Compound sort keys:** Order data by the first key, then by the second, and so on.

Interleaved sort keys: Spread the sorting evenly across all keys. Proper use of sort keys can reduce query times by improving the efficiency of data scans.

Redshift compression types:-
---
Redshift uses compression to reduce storage costs and improve I/O performance. Different encoding types include:
LZO: General-purpose compression.
RUNLENGTH: Best for columns with repeated values.
BYTEDICT: Best for columns with a small number of unique values.
DELTA: Best for columns with increasing or decreasing values.

What is the purpose of VACUUM in Redshift, and when should it be used?
---
The VACUUM command reclaims storage space and re-sorts rows in a table to maintain query performance. It is particularly useful after large DELETE or UPDATE operations.

 What is the ANALYZE command in Redshift, and why is it important?
---
The ANALYZE command updates table statistics used by the query optimizer to generate efficient query plans. Regularly running ANALYZE ensures the optimizer has accurate information.

partition example
---
<img width="578" alt="image" src="https://github.com/user-attachments/assets/5c257f7e-c033-4406-a814-fb003b54ea8d" />

<img width="515" alt="image" src="https://github.com/user-attachments/assets/5d79658e-18da-412d-8038-afa3acaab852" />


