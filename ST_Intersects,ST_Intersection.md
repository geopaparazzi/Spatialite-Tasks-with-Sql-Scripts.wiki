Determine if LINESTRINGs cross each other
* with the goal to split the LINESTRINGs at the crossing / Intersection POINT

Original Documentation [[`spatialite 4.1.0 SQL functions that test spatial relationships]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p12]] 
   * ST_Intersects( geom1 Geometry , geom2 Geometry ) : Integer

Original Documentation [[`spatialite 4.1.0 SQL functions that implement spatial operators]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p14]] 
   * ST_Intersection( geom1 Geometry , geom2 Geometry ) : Geometry

```sql
SELECT 
ST_Intersects
(
 -- first LINESTRING
 (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (132)),
 -- second LINESTRING
 (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (652))
 -- returns FALSE (0) or TRUE (1)
) AS is_intersects,
ST_Intersection
(
  -- first LINESTRING
 (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (132)),
 -- second LINESTRING
 (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (652))
 -- returns the geometry (if any)
) AS geometry_intersection,
ST_GeometryType
(
 ST_Intersection
 (
  -- first LINESTRING
  (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (132)),
  -- second LINESTRING
  (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (652))
 )
 -- returns the geometry Type (if any) - should be POINT
) AS geometry_type;
```

This will return something like this:

```
1 BLOB sz=60 GEOMETRY POINT
```
The POINT will then look something like this:

```
SRID=3068;POINT(31738.21701518122 27871.02492615875)
```

---

It is important that a ***POINT*** is received.
* I just received a `GEOMETRYCOLLECTION`
   * it had 1 POINT and LINESTRINGs
      * the red LINESTRING crosses the blue LINESTRING and merges later into the blue LINESTRING
         * Goal: is to cut the red LINESTRING where it crosses the blue LINESTRING, removing the rest

 ![multiple results from ST_Intersection](images/20140414.ST_Intersection.02.png)

---
2014-04-14: Mark Johnson, Berlin Germany

---