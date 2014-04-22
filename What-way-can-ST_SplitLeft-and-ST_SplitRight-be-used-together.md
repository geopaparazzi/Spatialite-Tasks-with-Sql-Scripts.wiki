How ST_SplitLeft and ST_SplitRight can be used together to resolve missing segments

---

Original Documentation [[`spatialite 4.1.0 SQL functions that implement spatial operators
[LWGEOM features]]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p14d]] 
   * ST_Split( geom Geometry , blade Geometry ) : Geometry
      * will not be handled
         * for I do not understand the pratical use 
   * ST_SplitLeft( geom Geometry , blade Geometry ) : Geometry
   * ST_SplitRight( geom Geometry , blade Geometry ) : Geometry

---


```sql
SELECT
 CASE 
  WHEN 
   (ST_Equals
    (
     (
      ST_SplitLeft
      (
       (SELECT ST_LinesFromRings(soldner_ring) FROM berlin_geometries WHERE id_geometry=334),
       (
        MakeLine
        (
         -- select a POINT from the first LINESTRING to connect to
         (SELECT ST_StartPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334),
         -- select a POINT to the second LINESTRING to connect to
         (SELECT ST_EndPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334)
        )
       )
      )
     ),
     (SELECT soldner_segments FROM berlin_geometries_segments WHERE id_geometry=334)
    ) = 1
   ) 
   THEN 
    ST_SplitRight
    (
     (SELECT ST_LinesFromRings(soldner_ring) FROM berlin_geometries WHERE id_geometry=334),
     (
      MakeLine
      (
       -- select a POINT from the first LINESTRING to connect to
       (SELECT ST_StartPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334),
       -- select a POINT to the second LINESTRING to connect to
       (SELECT ST_EndPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334)
      )
     )
    )
   ELSE 
    ST_SplitLeft
    (
     (SELECT ST_LinesFromRings(soldner_ring) FROM berlin_geometries WHERE id_geometry=334),
     (
      MakeLine
      (
       -- select a POINT from the first LINESTRING to connect to
       (SELECT ST_StartPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334),
       -- select a POINT to the second LINESTRING to connect to
       (SELECT ST_EndPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334)
      )
     )
    )
  END
 AS result;
```

---

2014-04-22: Mark Johnson, Berlin Germany

---