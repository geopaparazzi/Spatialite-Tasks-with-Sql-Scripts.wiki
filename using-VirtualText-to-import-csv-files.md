[<-- 'List of Sql-Commands'] (Home#commands) 

---
Original Documentation [[`Performing SQL queries directly on CSV or TXT-tab files`|http://www.gaia-gis.it/spatialite-2.3.1/spatialite-tutorial-2.3.1.html#t7]] 
   * USING VirtualText(text_file_pathname, charset_encoding, first_line_contains_column_names [, decimal_separator , text_separator, field_separator ] )
      * `text_file_pathname`
         * in a sql-script, when called in the same directory as the source file
            * no path is needed
            * **however** when reading the table with `spatialite_gui`
               * the application will fail, this giving the full path is wise
      * `charset_encoding`
         * `CP1252` [default]
         * `UTF-8` 
      * `first_line_contains_column_names`
         * `0` no, first line will be treated as data
         * `1` yes [default]
      * `decimal_separator` **optional**
         * `POINT` [default]
         * `COMMA` 
      * `text_separator` **optional**
         * `DOUBLEQUOTE` [default]
         * `SINGLEQUOTE`
         * `NONE`
      * `field_separator` **optional**
         * `TAB` [default]
         * `','`,`';'`,`'#'` or any other character not used in the csv file

--
**Note**
* when the command has been completed
   * no data has been stored in the database
   * the data **has** been read in
      * so if any changes have been made in the original file
         * `spatialite_gui` must be restarted to view the changes
* you are not allowed to perform any `DELETE`, `INSERT` or `UPDATE` commands
* I always set the last field as a `csv_check`
   * with the following (unix) command
      * you can easily check if the data is complete:
         * `cat plz_amt_import.csv | cut -d'#' -f8`
            * assuming you have **8**  fields `-f8` will list the last field
               * which in my case has **csv_check** 

---
**Sample Data** `plz_amt_import.csv`
```sql
valid_since#valid_until#source_date#id_plz#id_street#plz_text#plz_addr#id_street_nr#ewkt#csv_check
"1862-05-15"#"1899-12-31"#"1873-03-25"#0#41644#"SW 1"#"Krausenstraße 42"#0#"SRID=3068;POINT(24657.15999999999 20324.84999999999)"#"csv_check"
"1862-05-15"#"1899-12-31"#"1873-03-25"#0#42069#"C 2"#"Neue Schönhauser Straße 2"#277652#"SRID=3068;POINT(25059.001 21988.31899999999)"#"csv_check"
"1862-05-15"#"1899-12-31"#"1873-03-25"#0#42143#"N 3"#"Oranienburger Straße 35"#0#"SRID=3068;POINT(24197.81999999999 22034.15)"#"csv_check"
"1862-05-15"#"1899-12-31"#"1873-03-25"#0#16233#"N 4"#"Stettiner-Eisenbahnhof, Invalidenstraße 26"#0#"SRID=3068;POINT(23787.11999999999 22751.9)"#"csv_check"
"1862-05-15"#"1899-12-31"#"1873-03-25"#0#16233#"NW 5"#"Hamburger-Eisenbahnhof, Invalidenstraße 50-51"#0#"SRID=3068;POINT(22815 22373.49999999999)"#"csv_check"
"1862-05-15"#"1899-12-31"#"1873-03-25"#0#44804#"NW 6"#"Louisenstraße 22"#0#"SRID=3068;POINT(23322.10077914505 21574.09856592983)"#"csv_check"
"1862-05-15"#"1899-12-31"#"1873-03-25"#0#5881#"NW 7"#"Dorotheenstraße 71"#804203#"SRID=3068;POINT(23746.17599999999 21284.92099999999)"#"csv_check"
```

* field: `id_street_nr`
   * when `empty`
      * field will be ignored
   * when `0`
      * field: `ewkt`
         * will be used to set the `POINT`
   * otherwise the value will be used as the `id` that contains a POINT

---
`import_postaemter_csv.sql`

```sql
SELECT DateTime('now'),'-I-> ignore: *** charset ERROR *** cannot convert from ''UTF8;'' to ''UTF-8''';
SELECT DateTime('now'),'rebuilding a berlin_admin_street.db [begin] -with "BEGIN" and "COMMIT"';
SELECT DateTime('now'),'sample(without'';''): .read ../source_sql/import_postaemter_csv.sql UTF8';
SELECT DateTime('now'),'CREATEing VIRTUAL TABLE csv_import';
-- cat plz_amt_import.csv | cut -d'#' -f8
-- spatialite test_csv.db < import_postaemter_csv.sql;
-- [ CP1252 | UTF-8 ]
-- [ POINT | COMMA ]
-- [ SINGLEQUOTE | DOUBLEQUOTE | NONE]
CREATE VIRTUAL TABLE csv_import USING VirtualText("/media/gb_1500/maps/geo_tiff/berlin_maps_db//build_berlin_data/create_db/plz_amt_import.csv",UTF-8,1,POINT, DOUBLEQUOTE,'#');
---
CREATE TABLE berlin_postaemter_source
(
 id_admin INTEGER PRIMARY KEY,
 date_source DATE DEFAULT '0001-01-01',
 text TEXT,
 notes TEXT DEFAULT '',
 valid_since DATE DEFAULT '1851-05-01',
 valid_until DATE DEFAULT '3000-01-01'
);
---
INSERT INTO berlin_postaemter_source
(
 date_source,text,valid_since,valid_until
)
SELECT
'1873-03-25'AS date_source,
'Post-Karte von Berlin 1874 – Straube Verlag' AS text,
'1873-03-25'AS valid_since,
'1899-12-31'AS valid_until;
---
INSERT INTO berlin_postaemter_source
(
 date_source,text,valid_since,valid_until,notes
)
SELECT
'1908-03-01'AS date_source,
'Berliner Lokal-Anzeiger' AS text,
'1900-01-01'AS valid_since,
'1936-06-30'AS valid_until,
'Karte 1907 http://www.blocksignal.de/krt/f.php?k=bl07';
-- Stadtplan für Berlin und seine Vororte von 1907, 1:27300 - Alfred Mende
-- http://collections.lib.uwm.edu/cdm/ref/collection/agdm/id/1304
-- Grosser Verkehrs-Plan, Berlin und seine Vororte / entworfen und gezeichnet von Alfred Mende in Berlin, Geogr.-Lithogr.-Institut
---
INSERT INTO berlin_postaemter_source
(
 date_source,text,valid_since,valid_until
)
SELECT
'1936-07-01'AS date_source,
'Strassenverzeichnis von Berlin, 07.1936, Reichspostdirektion Berlin' AS text,
'1936-07-01'AS valid_since,
'1948-03-31'AS valid_until;
--
--
INSERT INTO berlin_postaemter_source
(
 date_source,text,valid_since,valid_until,notes
)
SELECT
'1948-04-01'AS date_source,
'Amtliches Verzeichnis der Straßen von Groß-Ber­lin, Stand 1. April 1948, her­aus­ge­ge­ben von der Abt. Sta­ti­stik des Ma­gi­strats von Groß-Ber­lin' AS text,
'1948-04-01'AS valid_since,
'1957-05-31'AS valid_until, 
'keine Postämteradressen';
--
INSERT INTO berlin_postaemter_source
(
 date_source,text,valid_since,valid_until,notes
)
SELECT
'1957-06-01'AS date_source,
'Amtliches Verzeichnis der Straßen von Groß-Ber­lin, Stand 1. Juni 1957, her­aus­ge­ge­ben von der Abt. Sta­ti­stik des Ma­gi­strats von Groß-Ber­lin' AS text,
'1957-06-01'AS valid_since,
'1957-12-31'AS valid_until,
'http://www.blocksignal.de/indexg.php?w=pan, bestellt 2014-06-25' AS notes;
--
INSERT INTO berlin_postaemter_source
(
 date_source,text,valid_since,valid_until,notes
)
SELECT
'1958-01-01'AS date_source,
'Kaupert - Strassenführer von Berlin' AS text,
'1958-01-01'AS valid_since,
'1963-12-31'AS valid_until,
'Postämter Berlin (West)';
---
SELECT DateTime('now'),'CREATEing TABLE berlin_postaemter';
CREATE TABLE berlin_postaemter
(
 id_admin INTEGER PRIMARY KEY,
 date_source DATE DEFAULT '0001-01-01',
 id_plz INTEGER DEFAULT 0,
 plz_text TEXT,
 id_street INTEGER DEFAULT 0,
 address TEXT DEFAULT '',
 valid_since DATE DEFAULT '1851-05-01',
 valid_until DATE DEFAULT '3000-01-01',
 notes TEXT DEFAULT '',
 id_street_nr INTEGER DEFAULT 0,
 ewkt TEXT DEFAULT ''
);
SELECT AddGeometryColumn('berlin_postaemter','soldner_center',3068,'POINT','XY');
SELECT CreateSpatialIndex('berlin_postaemter','soldner_center');
---
-- valid_sine#valid_until#source_date#id_plz#id_street#plz_text#plz_addr#id_street_nr#ewkt#csv_check
---
SELECT DateTime('now'),'INSERTing data from csv_import to berlin_postaemter';
INSERT INTO berlin_postaemter
(
 id_admin,id_plz,plz_text,id_street,
 address,id_street_nr,
 date_source,notes,valid_since,valid_until
)
SELECT
 ROWID,id_plz,plz_text,id_street,
 plz_addr,id_street_nr,
 source_date,ewkt,valid_since,valid_until
FROM csv_import;
---
SELECT DateTime('now'),'DROPing VIRTUAL TABLE csv_import';
DROP TABLE csv_import;
---
UPDATE berlin_postaemter SET notes='' WHERE notes IS NULL;
---
SELECT DateTime('now'),'CREATEing geometry from EWKT (if exists)';
UPDATE berlin_postaemter SET
 soldner_center=
 GeomFromEWKT
 ( -- create geometry from ewkt
  notes
 )
WHERE (notes <> '');
---
SELECT DateTime('now'),'ATTACH DATABASE: berlin_admin_street.db';
ATTACH DATABASE "../source_db/berlin_admin_street.db" AS db_import;
---
SELECT DateTime('now'),'CREATEing geometry from an existing geometry (if exists)';
UPDATE berlin_postaemter SET
 soldner_center=
  ( -- create geometry from an existing geometry
   SELECT soldner_center 
   FROM db_import.HK_berlin_3068 
   WHERE (db_import.HK_berlin_3068.id_strasse_nr=berlin_postaemter.id_street_nr)
  )
WHERE ((id_street_nr <> 0) AND (notes = ''));
---
SELECT DateTime('now'),'DETACH DATABASE: berlin_admin_street.db';
DETACH DATABASE db_import;
---
-- remove ewkt when valid
UPDATE berlin_postaemter SET notes='' WHERE soldner_center IS NOT NULL;
---
SELECT DateTime('now'),'CREATEing EWK for soldner_center postaemter';
---
UPDATE berlin_postaemter SET ewkt=AsEWKT(soldner_center) WHERE soldner_center IS NOT NULL;
---
SELECT DateTime('now'),'CREATEing Spatial-VIEW (writable) postaemter';
---
CREATE VIEW postaemter AS
 SELECT 
  id_admin,plz_text,address,notes,valid_since,valid_until,date_source,soldner_center,id_plz,id_street,id_street_nr,ewkt
 FROM berlin_postaemter
 WHERE
 (
  (soldner_center IS NOT NULL)
 ) 
 ORDER BY date_source,plz_text;
---
INSERT INTO views_geometry_columns
 (view_name,view_geometry,view_rowid,f_table_name,f_geometry_column,read_only)
 VALUES ('postaemter','soldner_center','id_admin','berlin_postaemter','soldner_center',1);
---
---
SELECT DateTime('now'),'CREATEing Triggers for postaemter';
CREATE TRIGGER vw_ins_postaemter
 INSTEAD OF INSERT ON postaemter
BEGIN
 INSERT OR REPLACE INTO berlin_postaemter
  (id_admin,id_plz,id_street,plz_text,address,notes,valid_since,valid_until,date_source,id_street_nr,soldner_center)
 VALUES(NEW.id_admin,NEW.id_plz,NEW.id_street,NEW.plz_text,NEW.notes,
  NEW.valid_since,NEW.valid_until,NEW.date_source,NEW.id_street_nr,NEW.soldner_center);
END;
---
-- UPDATE postaemter SET notes='blombo' WHERE id_admin=0;
-- UPDATE postaemter SET soldner_center=GeomFromEWKT('SRID=3068;POINT(23787.13 22751.95)') WHERE id_admin=3;
CREATE TRIGGER vw_upd_postaemter
 INSTEAD OF UPDATE OF 
  id_plz,id_street,plz_text,address,notes,valid_since,valid_until,date_source,id_street_nr,soldner_center
 ON postaemter
BEGIN
 UPDATE berlin_postaemter
 SET 
  -- do not UPDATE the primary Key, creates a new record  
  id_plz = NEW.id_plz, 
  id_street = NEW.id_street,
  plz_text = NEW.plz_text, 
  address = NEW.address, 
  notes = NEW.notes,
  valid_since = NEW.valid_since, 
  valid_until = NEW.valid_until, 
  date_source = NEW.date_source,
  id_street_nr = NEW.id_street_nr,
  soldner_center = NEW.soldner_center
 WHERE id_admin = OLD.id_admin;
END;
---
CREATE TRIGGER vw_del_postaemter
 INSTEAD OF DELETE ON 
 postaemter
BEGIN
 DELETE FROM berlin_postaemter WHERE ROWID = OLD.ROWID;
END;
---
SELECT DateTime('now'),'Updating Statistics';
SELECT UpdateLayerStatistics('berlin_postaemter','soldner_center');
SELECT UpdateLayerStatistics('postaemter','soldner_center');
---
SELECT DateTime('now'),'import_postaemter_csv.sql [finished]';
---
-- sql to create plz_amt_import.csv from the database
/*
valid_since#valid_until#source_date#id_plz#id_street#plz_text#plz_addr#id_street_nr#ewkt#csv_check
SELECT '"'||valid_since||'"#"'||valid_until||'"#"'||date_source||'"#'||id_plz||'#'||id_street||'#"'||plz_text||'"#"'||address||'"#'||id_street_nr||'#"'||ewkt||'"#"csv_check"' FROM berlin_postaemter;
*/
---
```

---
2014-06-25: Mark Johnson, Berlin Germany

---