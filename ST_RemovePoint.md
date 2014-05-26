remove a POINT somewhere in a LINESTRING

Original Documentation [[`Spatialite-Functions LINESTRING`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-latest.html#p7]] 
   * ST_RemovePoint( line LineString , position Integer ) : Linestring

Notes:
   * `position Integer` 
      * **0** : Remove a POINT at the `beginning` of the LINESTRING (before the `first` POINT)
      * **1** : Remove a POINT `between` the first and second POINT of the LINESTRING
      * ...

* Display the result 
   * removing the last POINT  of LINESTRING **153** (this LINESTRING has 41 POINTs)
      * it is always a good idea to view the result before an Update is done!
         * if something is incorrect, the UPDATED Geometry could be **destroyed** !
```sql
SELECT name,SanitizeGeometry
(
 ST_RemovePoint
 (
  -- Parm 1: the LINESTRING to use (this LINESTRING has 41 POINTs)
  (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment = 153),
   -- Parm 2: Position to remove the POINT (0 based)
  -- 0= remove the first POINT ;  otherwise a 0 based Position
  40
 )
)
FROM berlin_ortsteil_segments WHERE id_segment = 153;
```
This should show a LINESTRING with 40 POINTs.

* Update the Record 
   * removing the `last` POINT of LINESTRING **153** (this LINESTRING has 41 POINTs)
```sql
UPDATE berlin_ortsteil_segments
SET
 soldner_segment = SanitizeGeometry
 (
  ST_RemovePoint
  (
    -- Parm 1: the LINESTRING to use (this LINESTRING has 41 POINTs)
   (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment = 153),
   -- Parm 2: Position to remove the POINT (0 based)
   -- 0= remove the first POINT ;  otherwise a 0 based Position
   40
  )
 )
WHERE id_segment = 153;
```

---
2014-04-15: Mark Johnson, Berlin Germany

---