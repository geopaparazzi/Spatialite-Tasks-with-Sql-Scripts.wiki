Determine if LINESTRINGs cross each other
* with the goal to split the LINESTRINGs at the crossing / Intersection POINT

[--> 'List of Sql-Commands'] (Home#commands) 

---
Original Documentation [[`Spatialite-Functions SQL functions that test spatial relationships]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-latest.html#p12]] 
   * ST_Intersects( geom1 Geometry , geom2 Geometry ) : Integer

Original Documentation [[`Spatialite-Functions SQL functions that implement spatial operators]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-latest.html#p14]] 
   * ST_Intersection( geom1 Geometry , geom2 Geometry ) : Geometry

<a name="point"/>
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
* if a `GEOMETRYCOLLECTION` is received, where a single POINT has been found
   * then [['ST_CollectionExtract'|ST_CollectionExtract]] can be used


---
<a name="linestring"/>
In this second sample, it is important that a ***LINESTRING*** is received.
* if a `MULTILINESTRING` is returned
   * then there may be `holes` between the two geometries

```sql
SELECT
 (SELECT soldner_polygon FROM berlin_geometries WHERE id_geometry=608) AS first_geometry,
 (SELECT soldner_polygon FROM berlin_geometries WHERE id_geometry=615) AS second_geometry,
 ST_LineMerge
 ( -- attempt to create 1 LINESTRING
  ST_Intersection
  ( -- from the common portion of both POLYGONs
   (SELECT soldner_polygon FROM berlin_geometries WHERE id_geometry=608),
   (SELECT soldner_polygon FROM berlin_geometries WHERE id_geometry=615)
  )
 )
 AS geometry_intersection,
 ST_GeometryType
 (
  ST_LineMerge
  ( -- attempt to create 1 LINESTRING
   ST_Intersection
   ( -- from the common portion of both POLYGONs
    (SELECT soldner_polygon FROM berlin_geometries WHERE id_geometry=608),
    (SELECT soldner_polygon FROM berlin_geometries WHERE id_geometry=615)
   )
  )
 )
 AS geometry_type,
 ST_NumGeometries
 (
  ST_LineMerge
  ( -- attempt to create 1 LINESTRING
   ST_Intersection
   ( -- from the common portion of both POLYGONs
    (SELECT soldner_polygon FROM berlin_geometries WHERE id_geometry=608),
    (SELECT soldner_polygon FROM berlin_geometries WHERE id_geometry=615)
   )
  )
 )
 AS geometry_count;
```
* one sample I have found using this is:
   * the above command returned a **MULTILINESTRING** with 3 LINESTRINGs
      * there was 1 hole, even if VERY small

```
// 608	 Biesdorf (Gebietsreform - 1938-04-01)  
36767.2092860448 22049.49130925448,
// 615 Hellersdorf (Gründung von Groß Berlin - 1920-10-01) 
//          [4478 instead of 448]
36767.20928604478 22049.49130925448, 
// !! an extremely small hole, but still a hole !!
```

---
2014-05-08: Mark Johnson, Berlin Germany

---