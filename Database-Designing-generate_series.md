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
Sample 02 (Generate an id from another id-base):

**What we have**:

We have created (in QGIS) a set of historical street geometries (Green lines).

The house number '1' (Red/Yellow Stars) of each street belongs to a specific (historical) city district
* `belongs_to_01`: which is a number of the city district

 ![Berlin map of 1826 with streets as of 1789](images/1826.Berlin_Streets_1786.png)

**Goal**:

We want to generate a street-number based on the city district number
* the oldest street coming first

When there is a common date
* `extinct` streets will come first and then sorted by name

---

**Step 01**:
* create a temporary table with **unique** names, sorted by date (valid_since, valid_until, name)
   * `GROUP BY` will insure that **name** is unique
   * `belongs_to_02` is a placeholder for the street-number
   * 289 rows from 302

```sql
CREATE TABLE segment_id AS
SELECT id_segment,name, notes, text, belongs_to_01, 0 AS belongs_to_02, valid_since, valid_until
FROM berlin_segments_create
GROUP BY name
ORDER BY belongs_to_01, valid_since, valid_until,name;
```

---

**Step 02**:

Create a temporary work-table in memory using `spatialite_gui`

```sql
ATTACH DATABASE ':memory:' AS db_memory;
PRAGMA db_memory.recursive_triggers = on;

DROP TABLE IF EXISTS db_memory.target;
CREATE TABLE db_memory.target 
(
 id_segment INTEGER  PRIMARY KEY, 
 name TEXT,
 belongs_to_01 INTEGER NOT NULL,
 belongs_to_02 INTEGER NOT NULL
);
```
Create an **INSERT** `trigger` that will run **after** an INSERT has been done.

```sql
DROP TRIGGER IF EXISTS t_generate_series;
CREATE TEMP TRIGGER t_generate_series
 AFTER INSERT ON db_memory.target
 WHEN
  --- runs only when an INSERT is done with the value '0'
  NEW.belongs_to_02 = 0
  BEGIN
   UPDATE target SET 
    belongs_to_02 = 
    (
     --- make room for values 1-999 per district
     (NEW.belongs_to_01*1000)+
     ( --- count the amount that have been INSERTed already
      SELECT count(belongs_to_01) 
      FROM target 
      WHERE target.belongs_to_01=NEW.belongs_to_01
     )
    ) WHERE id_segment = NEW.id_segment;
  END;
```
**Note**:
* this must be done **AFTER** a record has been INSERTed!
   * changing the given value (NEW.belongs_to_02) during a INSERT is **not** possible
      * `BEFORE INSERT ON db_memory.target` **cannot** be used

---
**Step 03**:
Fill the temporary work-table

```sql
INSERT INTO db_memory.target 
SELECT id_segment,name, belongs_to_01,0 FROM segment_id;
SELECT * FROM db_memory.target ORDER BY belongs_to_01,belongs_to_02; 
```
The trigger will run after each INSERT (i.e 289 times).

---
**Step 04**:
Update the source-table
* the may be more than 1 record for each **name**, with different valid_since/valid_until values

```sql
UPDATE segment_id SET belongs_to_02 = (SELECT belongs_to_02 FROM db_memory.target WHERE target.name=segment_id.name);
```
---
**Step 05**:

Cleanup/Remove the memory table/trigger

```sql
DETACH DATABASE db_memory;
```
---

**Result**:
```sql
# 10060 = 'Bezirk 6 - Rathhaus, Alt-Berlin'
SELECT id_segment, name,belongs_to_01 belongs_to_02, valid_since, valid_until 
FROM segment_id 
WHERE belongs_to_01=10060;

182 Nagelgasse  (1400)      10060  10060001 1400-01-01 3000-01-01
29  Eiergasse   (1500-1945) 10060  10060002 1500-01-01 1945-05-08
106 Reezengasse (1600-1862) 10060  10060003 1600-01-01 1862-03-10
```
---

2015-05-02: Mark Johnson, Berlin Germany

---