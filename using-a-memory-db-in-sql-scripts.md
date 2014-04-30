The goal of this script is a new or existing database:

* from one or more tables, also from different, `development` databases, into 
   * a `production` database

**Usage**:
* `spatialite berlin_geometries.db < ../source_sql/import.insert_berlin_geometries.sql`
   * if berlin_geometries.db does not exist
      * it will be created
   * the new table will be created in a `memory` database
      * and filled from different sources
   * the final table will be filled
      * with the result sorted as needed

```sql
SELECT DateTime('now'),'import.insert_berlin_geometries.sql [begin] -with "BEGIN" and "COMMIT"';
SELECT DateTime('now'),'sample(without'';''): when reading this sql-script from another sql-script:';
SELECT DateTime('now'),'.read ../source_sql/import.insert_berlin_geometries.sql UTF8';
SELECT DateTime('now'),'-I-> ignore: *** charset ERROR *** cannot convert from ''UTF8;'' to ''UTF-8''';
---
BEGIN;
SELECT DateTime('now'),'CREATEing berlin_geometries TABLE';
DROP TABLE IF EXISTS berlin_geometries;
CREATE TABLE berlin_geometries
(
 id_geometry INTEGER PRIMARY KEY,
 id_admin INTEGER DEFAULT 0,
 name TEXT,
 admin_level TEXT  DEFAULT '10',
-- 3=postleitzahl,4=stadt,9=bezirk/landgemeinden,10=ortsteil/stadtteil/gutsbezirke,11=streets,12=house
 valid_since DATE DEFAULT '0001-01-01',
 valid_until DATE DEFAULT '3000-01-01',
 meters_area DOUBLE  DEFAULT 0,
 -- Area of ExteriorRing
 meters_length DOUBLE  DEFAULT 0,
 -- length of ExteriorRing
 changed_type TEXT  DEFAULT '3',
 -- 1=name,2=belongs,3=borders,4=house_numbers
 id_belongs_to INTEGER DEFAULT 0,
 belongs_to TEXT  DEFAULT ''
);
SELECT AddGeometryColumn('berlin_geometries','soldner_linestring',3068,'MULTILINESTRING','XY');
SELECT CreateSpatialIndex('berlin_geometries','soldner_linestring');
SELECT AddGeometryColumn('berlin_geometries','soldner_polygon',3068,'MULTIPOLYGON','XY');
SELECT CreateSpatialIndex('berlin_geometries','soldner_polygon');
SELECT AddGeometryColumn('berlin_geometries','soldner_ring',3068,'MULTIPOLYGON','XY');
SELECT CreateSpatialIndex('berlin_geometries','soldner_ring');
SELECT AddGeometryColumn('berlin_geometries','soldner_center',3068,'POINT','XY');
SELECT CreateSpatialIndex('berlin_geometries','soldner_center');
COMMIT;
---
SELECT DateTime('now'),'ATTACH DATABASE '':memory:'' AS db_memory';
ATTACH DATABASE ':memory:' AS db_memory;
-- do not use a 'COMMIT;' while ':memory:' is active - will cause a 'no such table' error
--- also sql-syntax errors will be reported as a 'no such table' error
SELECT DateTime('now'),'creating berlin_geometries in memory';
SELECT DateTime('now'),'ATTACH DATABASE: berlin_admin_plz.db';
ATTACH DATABASE "../source_db/berlin_admin_plz.db" AS db_import;
---
CREATE TABLE db_memory.berlin_geometries AS
SELECT
 id_geometry,id_admin,name,admin_level,
 valid_since,valid_until,
 meters_area,meters_length,
 changed_type,id_belongs_to,belongs_to,
 soldner_linestring,soldner_polygon,soldner_ring,soldner_center
FROM db_import.berlin_plz_geometries
WHERE soldner_linestring IS NOT NULL
ORDER BY id_admin,valid_since,valid_until,Cast(changed_type AS INT);
---
SELECT DateTime('now'),'count after insert db_memory.plz: ',
 (SELECT count(id_geometry) FROM db_memory.berlin_geometries);
---
SELECT DateTime('now'),'DETACH DATABASE: berlin_admin_plz.db';
DETACH DATABASE db_import;
ATTACH DATABASE "../source_db/berlin_segments.db" AS db_import;
SELECT DateTime('now'),'ATTACH DATABASE: berlin_segments.db';
---
INSERT INTO db_memory.berlin_geometries
SELECT
 id_geometry,id_admin,name,admin_level,
 valid_since,valid_until,
 meters_area,meters_length,
 changed_type,id_belongs_to,belongs_to,
 soldner_linestring,soldner_polygon,soldner_ring,soldner_center
FROM db_import.berlin_geometries
WHERE soldner_linestring IS NOT NULL
ORDER BY id_admin,valid_since,valid_until,Cast(changed_type AS INT);
---
SELECT DateTime('now'),'count after insert db_memory.ortsteile: ',
 (SELECT count(id_geometry) FROM db_memory.berlin_geometries);
---
SELECT DateTime('now'),'DETACH DATABASE: berlin_segments.db';
DETACH DATABASE db_import;
--
SELECT DateTime('now'),'INSERTing berlin_geometries from memory';
SELECT DateTime('now'),'count before inserting from db_memory: ',
 (SELECT count(id_geometry) FROM db_memory.berlin_geometries);
---
BEGIN;
INSERT INTO berlin_geometries
(
 id_admin,name,admin_level,
 valid_since,valid_until,
 meters_area,meters_length,
 changed_type,id_belongs_to,belongs_to,
 soldner_linestring,soldner_polygon,soldner_ring,soldner_center
)
SELECT
 id_admin,name,admin_level,
 valid_since,valid_until,
 meters_area,meters_length,
 changed_type,id_belongs_to,belongs_to,
 soldner_linestring,soldner_polygon,soldner_ring,soldner_center
FROM db_memory.berlin_geometries
WHERE soldner_linestring IS NOT NULL
ORDER BY id_admin,valid_since,valid_until,Cast(changed_type AS INT);
---
SELECT DateTime('now'),'Updating Statistics';
SELECT UpdateLayerStatistics();
---
COMMIT;
---
SELECT DateTime('now'),'import.insert_berlin_geometries.sql [finished]';
---
```

---
**`no such table`** errors while using a `:memory:` database
* this error occurred under 2 different situations
   * `faulty` sql
      * instead of the vague sql-error report
         * a `no such table` error came
   * a `SELECT * FROM db_memory.berlin_geometries`  after a `COMMIT;` 
      * a `no such table` error came

---

**Windows Users**
* to my knowledge, `sql-scripts` **must** be in the `unix` text-file format to run correctly
   * the difference is mainly the `EOL` character
      * `Mac OS X`
         * uses `\r` (0x0D - Decimal 13)
            * also known as CR = Carriage Return
      * `unix/Linux`
         * uses `\n` (0x0A - Decimal 10)
            * also called LF = Line Feed
      * `dos/Windows`
         * uses `\r\n` (0x0D,0x0A - Decimal 13,10)
            * also called CRLF
* if when **executing**
   * errors about the world in general come out
      * this is mostly the cause of the problem

**Editors** that can `read/write` all 3 formats
* [['notepad++'|http://notepad-plus-plus.org/]] (Windows only)
   * is a good, **free**, editor
      * that can
         * `read` and `save` 
            * all 3 formats
* for `unix` users
    * `gedit`
       * can save a non-unix text-file into the other formats
          * use the `save as` function

---
2014-04-30: Mark Johnson, Berlin Germany

---