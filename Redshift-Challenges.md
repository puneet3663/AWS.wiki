performance: 
---
Poor distribution key or sort key choices<br>


High Disk Space Usage (DiskFull Errors): 
---

Too many unsorted or deleted rows. 
---
Large temporary tables consuming disk.


lock: 
---
serialization<br>

Connection Issues & Timeouts: 
---

Poor Workload Management (WLM) configuration, high load<br>
---

Skewed Data Distribution <BR>
---

Duplicate Data Issues<BR>
---

Insufficient WLM Configuration <BR>
---



While Redshift does not use traditional indexing, it achieves high performance through sort keys, distribution styles, zone maps, and columnar storage.<br>
Use SVV_TABLE_INFO to check for high unsorted and deleted rows. <br>Run VACUUM & ANALYZE regularly:
<br>

ANALYZE my_table;<br>
Run STV_LOCKS and STV_BLOCKED_REQUESTS to find blocking queries.<br>
Use LOCK TABLE before updating critical tables
