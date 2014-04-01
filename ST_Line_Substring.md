create a LINESTRING from a portion of another LINESTRING

Original Documentation [[`spatialite 4.1.0 SQL functions that implement spatial operators
[GEOS advanced features]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p14b]] 
   * ST_Line_Substring( line Curve , start_fraction Double precision , end_fraction Double precision ) : Curve

* Create a new LINESTRING from a portion of another LINESTRING **64**
* Replace the original LINESTRING **64** with what is left of the LINESTRING
   * Scenario: 
      * we have a LINESTRING that was a valid border until 1920-09-31
      * after 1920-10-01 this was split into 2 sub-districts
         * the border itself did NOT change
      * we what to use these LINESTRING for both periods
      * it is always a good idea to view the result before an Update is done!
         * if something is incorrect, the UPDATED Geometry could be **destroyed** !

```sql
SELECT name,SanitizeGeometry
(
 ST_Line_Substring
 (
  -- Parm 1: the LINESTRING to use
  (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment = 64),
  -- Parm 2: the start position of the LINESTRING to use as a cutting POINT (0.0 to 1.0)
  --- starting at position of POINT **14** of LINESTRING **64*
  ST_Line_Locate_Point
  (
   -- Parm 1: the line to use
   (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment = 64),
   -- Parm 2: the POINT to search for [will return a value between 0.0 and 1.0]
   (SELECT ST_PointN(soldner_segment,14)  FROM berlin_ortsteil_segments WHERE id_segment = 64)
  ),
  -- Parm 3: the end position of the LINESTRING to use as a cutting POINT (0.0 to 1.0)
  --- end at position of the last POINT of LINESTRING **64*
  1.0
 )
)
FROM berlin_ortsteil_segments WHERE id_segment = 64;
```

We will create the new LINESTRING (Gesundbrunnen) from a POINT in the middle of the LINESTRING to the end

```sql
INSERT INTO berlin_ortsteil_segments 
(
 soldner_segment,
 name,
 comment,
 belongs_to_01,
 belongs_to_02,
 valid_since,
 valid_until
)
VALUES
(
 SanitizeGeometry
 (
  ST_Line_Substring
  (
   -- Parm 1: the LINESTRING to use
   (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment = 64),
   -- Parm 2: the start position of the LINESTRING to use as a cutting POINT (0.0 to 1.0)
   --- starting at position of POINT **14** of LINESTRING **64*
   ST_Line_Locate_Point
   (
    -- Parm 1: the line to use
    (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment = 64),
    -- Parm 2: the POINT to search for [will return a value between 0.0 and 1.0]
    (SELECT ST_PointN(soldner_segment,14)  FROM berlin_ortsteil_segments WHERE id_segment = 64)
   ),
   -- Parm 3: the end position of the LINESTRING to use as a cutting POINT (0.0 to 1.0)
   --- end at position of the last POINT of LINESTRING **64*
   1.0
  )
 ),
 'Wedding-Gesundbrunnen (Gesundbrunnen),Reinickendorf 1920',
 'until 1920-09-30 common border, split 1920-10-01 (eastern portion)',
 '1902010118,1911000106',
 '1902042001,1911001201',
 '1861-01-01',
 '1938-03-31'
);
```