How ST_SplitLeft and ST_SplitRight can be used together to resolve missing segments

[--> 'List of Sql-Commands'] (Home#commands) 

---

Original Documentation [[`RasterLite2 SQL functions - reference list)`|https://www.gaia-gis.it/fossil/librasterlite2/wiki?name=sql_reference_list]] 
   * RL2_GetMapImage ( coverageName String , boundingBox BLOB-Geometry , width Integer , height Integer ) : BLOB

...

   * RL2_GetMapImage ( coverageName String , boundingBox BLOB-Geometry , width Integer , height Integer , styleName String , mimeType String , bgColor String , transparent Integer , quality Integer , reaspect Integer ) : BLOB

---

* Retrieve a portion of the Raster-Image
  * as `TILE`

```sql
-- tile_osm : 18/140813/85975, tile_tms : 18/140813/176168
SELECT 'Brandenburger Tor Zoom 18',
 RL2_GetMapImage("berlin_stadtteilgrenzen.1880",
  ST_Transform
  (
   GeomFromEWKT
   ('SRID=4326;POLYGON((13.377227783 52.516220864,
13.377227783 52.517056554,
13.378601074 52.517056554,
13.378601074 52.516220864,
13.377227783 52.516220864))'
   )
  ,3068
  )
  ,256,256,'default','image/jpeg'
 );
--OR simplified as
SELECT 
 'Brandenburger Tor Zoom 18',
 RL2_GetMapImage
 (
  "berlin_stadtteilgrenzen.1880",
  ST_Transform
  (
   BuildMBR
   (
    13.377227783,52.516220864,13.378601074,52.517056554,4326
   ),
   3068
  ),
  256,256,'default','image/jpeg','#ffffff',0,80,1
 );

```
     * ![18_140813_85975.osm](images/RasterLite2/20140511.18_140813_85975.osm.jpg)
        * this was chosen as a sample due to the complexity of the geometry
           * this is an Ortsteil with
              * 4 Enklave  (InteriorRings) inside the 3rd Polygon
              * 5 Exklaven (Polygons) outside of the 3rd Polygon
  * as `LINESTRING` (the geometry to split)
     * ![ST_LineSplit_split_linestring](images/20140422.ST_LineSplit_split_linestring.png)
        * this will be used when using the ST_LineSplit functions
           * that needs a `LINESTRING` or `MULTILINESTRING` I believe
              * the documentation is not very clear on this
           * this is the **first** parameter
  * as `LINESTRING` (the geometry to use as the cutting LINESTRING)
     * this was created using [['ST_Intersection'|ST_Intersects,ST_Intersection]]
        * taken from the Polygons of the neighbouring Ortsteile
           * what we need is the portion of the `City Limits` 
             * and thus has **no** neighbouring Ortsteile to use [['ST_Intersection'|ST_Intersects,ST_Intersection]] with
     * ![ST_LineSplit_compair](images/20140422.ST_LineSplit_compair.png)
        * the Start and EndPoint of this geometry will be taken
           * and with `MakeLine` a **LINESTRING** will be created and used as the `blade` 
              * which is the needed as the **second** parameter
        * this geometry will be same as the result of
           * `ST_SplitLeft` or
           * `ST_SplitRight` 
              * which in this case it is

```sql
SELECT
 CASE 
  WHEN 
   (ST_Equals
    ( -- check if the portions that we have are the SAME as the Left half
     ( -- split the given POLYGON, as LINESTRING) into a Left half
      ST_SplitLeft
      ( -- the geometry to split
       (
        SELECT ST_LinesFromRings(soldner_ring) 
        FROM berlin_geometries WHERE id_geometry=334
       ),
       ( -- create a LINESTRING from 2 POINTs
        MakeLine
        (-- select the StartPoint from the LINESTRING that we have
         (
          SELECT ST_StartPoint(soldner_linestring)
          FROM berlin_geometries_segments WHERE id_geometry=334
         ),
         -- select the EndPoint from the LINESTRING that we have
         (
          SELECT ST_EndPoint(soldner_linestring)
          FROM berlin_geometries_segments WHERE id_geometry=334
         )
        )
       )
      )
     ),
     -- the portion of the segments that we have
     (
      SELECT soldner_linestring 
      FROM berlin_geometries_segments WHERE id_geometry=334
     )
    ) = 1
    -- 0 = it is NOT the same - 1 = it is the same
   ) 
   THEN 
    -- split the given POLYGON, as LINESTRING into a Right half, 
    ---that is what we want - that which is missing
    ST_SplitRight
    ( -- the geometry to split
     (
      SELECT ST_LinesFromRings(soldner_ring) 
      FROM berlin_geometries WHERE id_geometry=334
     ),
     ( -- create a LINESTRING from 2 POINTs
      MakeLine
      (-- select the StartPoint from the LINESTRING that we have
       (
        SELECT ST_StartPoint(soldner_linestring)
        FROM berlin_geometries_segments WHERE id_geometry=334
       ),
       -- select the EndPoint from the LINESTRING that we have
       (
        SELECT ST_EndPoint(soldner_linestring)
        FROM berlin_geometries_segments WHERE id_geometry=334
       )
      )
     )
    )
   ELSE 
    -- split the given POLYGON, as LINESTRING into a Left half, 
    ---that is what we want - that which is missing
    ST_SplitLeft
    ( -- the geometry to split
     (
      SELECT ST_LinesFromRings(soldner_ring) 
      FROM berlin_geometries WHERE id_geometry=334
     ),
     ( -- create a LINESTRING from 2 POINTs
      MakeLine
      (-- select the StartPoint from the LINESTRING that we have
       (
        SELECT ST_StartPoint(soldner_linestring)
        FROM berlin_geometries_segments WHERE id_geometry=334
       ),
       -- select the EndPoint from the LINESTRING that we have
       (
        SELECT ST_EndPoint(soldner_linestring)
        FROM berlin_geometries_segments WHERE id_geometry=334
       )
      )
     )
    )
  END
 -- the portion that we do NOT will be returned
 AS result;
```

  * the returned result as `MULTILINESTRING` (the result of `ST_SplitLeft` in this case)
     * ![ST_LineSplit_result](images/20140422.ST_LineSplit_result.png)
        * 4 Enklave  are now extra, **closed**, `LINESTRING`s 
        * 5 Exklaven are also **closed**, `LINESTRING`s 
        * 1 `LINESTRING` of the former `POLYGON` 
     * the 10 `LINESTRING`s plus the original cutting `LINESTRING`
        * could be used to **rebuild** the original `MULTIPOLYGON`
           * one `LINESTRING` seems to be double **or** not `Merge`d properly 
     
---

2014-05-11: Mark Johnson, Berlin Germany

---