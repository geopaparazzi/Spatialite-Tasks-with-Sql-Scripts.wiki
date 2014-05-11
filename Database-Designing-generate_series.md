An attempt to **emulate** PostgreSQL's `generate_series` with Sqlite

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Database Designing'] (Database-Designing-Index#themes) 

---
* based on a message from Doug Currie, last answer from 2011-09-10
   * [sqlite-loop-statements] (http://stackoverflow.com/questions/7370761/sqlite-loop-statements)

---

```sql
SELECT DateTime('now'),'ATTACH DATABASE '':memory:'' AS db_memory';
ATTACH DATABASE ':memory:' AS db_memory;
PRAGMA db_memory.recursive_triggers = on;
DROP TABLE IF EXISTS db_memory.generate_series;
CREATE TABLE db_memory.generate_series 
(
 startrange INTEGER NOT NULL, 
 endrange INTEGER NOT NULL
);
INSERT INTO db_memory.generate_series VALUES(1,10);
SELECT * FROM db_memory.generate_series;
```
Shows:
```
startrange     endrange
1              10
```

```sql

DROP TABLE IF EXISTS db_memory.target;
CREATE TABLE db_memory.target 
(
 num_geometries INTEGER NOT NULL
);
DROP TRIGGER IF EXISTS t_generate_series;
CREATE TEMP TRIGGER t_generate_series
 BEFORE INSERT ON db_memory.target
 WHEN
  NEW.num_geometries > 
   (SELECT generate_series.startrange FROM db_memory.generate_series)
  BEGIN
   INSERT INTO target VALUES(NEW.num_geometries-1);
  END;
INSERT INTO db_memory.target 
 VALUES((SELECT generate_series.endrange FROM db_memory.generate_series));
SELECT * FROM db_memory.target;
```

Shows:
```
num_geometries     
1 
2
...
9
10
```

---

2014-05-08: Mark Johnson, Berlin Germany

---