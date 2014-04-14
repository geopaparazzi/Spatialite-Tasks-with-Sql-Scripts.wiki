Original Documentation [[`spatialite 4.1.0 SQL functions that implement spatial operators (GEOS advanced features)`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p14b]] 
   * ST_CollectionExtract( geom Geometry , type Integer ) : Geometry

* While using  [['ST_Intersection'|ST_Intersects,ST_Intersection]] I received a `GEOMETRYCOLLECTION`
   * it had 1 POINT and LINESTRINGs
      * the red LINESTRING crosses the blue LINESTRING and merges later into the blue LINESTRING
         * Goal: is to cut the red LINESTRING where it crosses the blue LINESTRING, removing the rest

 ![multiple results from ST_Intersection](images/20140414.ST_Intersection.02.png)

So we will adapt the sql to use ST_CollectionExtract to extract from the `GEOMETRYCOLLECTION` the needed `POINT`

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

This returned something like this:

```
1 BLOB sz=69 GEOMETRY MULTIPOINT
```
The POINT will then look something like this:

```
SRID=3068;MULTIPOINT(31728.54049562893 20279.87778570565)
```

---
2014-04-14: Mark Johnson, Berlin Germany

---