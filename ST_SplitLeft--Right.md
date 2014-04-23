How ST_SplitLeft and ST_SplitRight can be used together to resolve missing segments

---

Original Documentation [[`spatialite 4.1.0 SQL functions that implement spatial operators (LWGEOM features)`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p14d]] 
   * ST_Split( geom Geometry , blade Geometry ) : Geometry
      * will not be handled
         * for I do not understand the practical use 
   * ST_SplitLeft( geom Geometry , blade Geometry ) : Geometry
   * ST_SplitRight( geom Geometry , blade Geometry ) : Geometry

---

* Source geometry
  * as `POLYGON`
     * ![ST_LineSplit_split_polygon](images/20140422.ST_LineSplit_split_polygon.png)
  * as `LINESTRING`
     * ![ST_LineSplit_split_linestring](images/20140422.ST_LineSplit_split_linestring.png)

```sql
SELECT
 CASE 
  WHEN 
   (ST_Equals
    ( -- check if the portions that we have are the SAME as the Left half
     ( -- split the given POLYGON, as LINESTRING) into a Left half
      ST_SplitLeft
      ( -- the geometry to split
       (SELECT ST_LinesFromRings(soldner_ring) FROM berlin_geometries WHERE id_geometry=334),
       ( -- create a LINESTRING from 2 POINTs
        MakeLine
        (-- select the StartPoint from the LINESTRING that we have
         (SELECT ST_StartPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334),
         -- select the EndPoint from the LINESTRING that we have
         (SELECT ST_EndPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334)
        )
       )
      )
     ),
     -- the portion of the segments that we have
     (SELECT soldner_segments FROM berlin_geometries_segments WHERE id_geometry=334)
    ) = 1
    -- 0 = it is NOT the same - 1 = it is the same
   ) 
   THEN 
    -- split the given POLYGON, as LINESTRING into a Right half, that is what we want - that which is missing
    ST_SplitRight
    ( -- the geometry to split
     (SELECT ST_LinesFromRings(soldner_ring) FROM berlin_geometries WHERE id_geometry=334),
     ( -- create a LINESTRING from 2 POINTs
      MakeLine
      (-- select the StartPoint from the LINESTRING that we have
       (SELECT ST_StartPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334),
       -- select the EndPoint from the LINESTRING that we have
       (SELECT ST_EndPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334)
      )
     )
    )
   ELSE 
    -- split the given POLYGON, as LINESTRING into a Left half, that is what we want - that which is missing
    ST_SplitLeft
    ( -- the geometry to split
     (SELECT ST_LinesFromRings(soldner_ring) FROM berlin_geometries WHERE id_geometry=334),
     ( -- create a LINESTRING from 2 POINTs
      MakeLine
      (-- select the StartPoint from the LINESTRING that we have
       (SELECT ST_StartPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334),
       -- select the EndPoint from the LINESTRING that we have
       (SELECT ST_EndPoint(soldner_segments) FROM berlin_geometries_segments WHERE id_geometry=334)
      )
     )
    )
  END
 -- the portion that we do NOT will be returned
 AS result;
```

---

2014-04-22: Mark Johnson, Berlin Germany

---