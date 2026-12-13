# Database (SQLite, `data/ips.db`)

SQLite is built into Python (`sqlite3`), needs no server, and handles hundreds of inserts per second.
WAL mode is on. Each thread must open its own `Database()`.

| Table | Holds |
|---|---|
| `sessions` | one row per recording run (name, source, start time) |
| `readings` | every raw message (`payload` = the JSON), linked to a session -> replayable |
| `fingerprint_points` | surveyed spots: `label`, `x`, `y`, `floor` |
| `fingerprint_features` | per spot, per signal key: mean / std RSSI / n samples |
| `estimates` | positions produced by the engine while recording |
| `evaluation_results` | per ground-truth point and method: estimate and error in metres |

Handy queries (`sqlite3 data/ips.db`):
```sql
SELECT label,x,y,n_samples FROM fingerprint_points;
SELECT method, AVG(error_m), COUNT(*) FROM evaluation_results GROUP BY method;
SELECT id,name,source,datetime(started_at,'unixepoch') FROM sessions;
```
Re-surveying a label replaces it. Delete everything: `python scripts/run_survey.py --clear`.
Multi-floor later: fingerprints already carry `floor`; add floor detection, no schema change needed.
