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

<a name="generate_id_from_another_id"/>
Sample 02:

**What we have**:

We have created (in QGIS) a set of historical street geometries (Green line).

The house number '1' (Red/Yellow Star) of each street belongs to a specific (historical) city districts
* `belongs_to_01`: which is a number

 ![Berlin map of 1826 with streets as of 1789](images/1826.Berlin_Streets_1786.png)

**Goal**:

We want to generate a street-number based on the city district number.
* the oldest street coming first

**Step 01**:
* create a temporary table with **unique** names, sorted by date (valid_since, valid_until, name)
   * `GROUP BY` will insure that **name** is unique
   * `belongs_to_02` is a placeholder for the street-number

```sql
CREATE TABLE segment_id AS
SELECT id_segment,name, notes, text, belongs_to_01, 0 AS belongs_to_02, valid_since, valid_until
FROM berlin_segments_create
GROUP BY name
ORDER BY belongs_to_01, valid_since, valid_until,name;
```

---

2015-05-02: Mark Johnson, Berlin Germany

---