
Original Documentation [[`spatialite 4.1.0 SQL functions that implement spatial operators
[GEOS advanced features]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p14b]] 
   * ST_CollectionExtract( geom Geometry , type Integer ) : Geometry

```sql
SELECT 
ST_Intersects
(
 -- first LINESTRING
 (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (680)),
 -- second LINESTRING
 (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (106))
 -- returns FALSE (0) or TRUE (1)
) AS is_intersects,
ST_CollectionExtract
(
 ST_Intersection
 (
   -- first LINESTRING
  (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (680)),
  -- second LINESTRING
  (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (106))
  -- returns the geometry (if any)
 ),
 -- 1 = POINT, 2=LINESTRING, 3=POLYGON
 1
) AS geometry_intersection,
ST_GeometryType
(
 ST_CollectionExtract
 (
  ST_Intersection
  (
    -- first LINESTRING
   (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (680)),
   -- second LINESTRING
   (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (106))
   -- returns the geometry (if any)
  ),
  -- 1 = POINT, 2=LINESTRING, 3=POLYGON
  1
 )
) AS geometry_type;
```

---
2014-04-14: Mark Johnson, Berlin Germany

---