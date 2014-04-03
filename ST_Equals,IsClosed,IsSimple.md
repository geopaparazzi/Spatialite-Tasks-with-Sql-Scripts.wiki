Compare Geometries

Original Documentation [[`spatialite 4.1.0 SQL functions on type Curve [Linestring or Ring]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p12]] 
   * ST_Equals( geom1 Geometry , geom2 Geometry ) : Integer 

Original Documentation [[`spatialite 4.1.0 SQL functions that test spatial relationships`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p6]] 
   * ST_IsClosed( c Curve ) : Integer 

Original Documentation [[`spatialite 4.1.0 SQL functions on type Geometry`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p4]] 
   * ST_IsSimple( geom Geometry ) : Integer

---
Scenario: 
* we have a collection of LINESTRING that should create a valid POLYGON.
   * this however fails


```sql
SELECT 
ST_IsSimple((SELECT ST_LineMerge(soldner_segments) FROM berlin_geometries WHERE id_geometry IN (335))) AS is_simple,
ST_IsClosed((SELECT ST_LineMerge(soldner_segments) FROM berlin_geometries WHERE id_geometry IN (335))) AS is_closed,
AsEWKT((SELECT ST_StartPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 373)) AS point_one,
AsEWKT((SELECT ST_EndPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 84)) AS point_two,
ST_Equals
( 
 (SELECT ST_StartPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 373),
 (SELECT ST_EndPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 84)
) AS is_equal;
```

* `is_simple` returns **FALSE** (0)
* `is_closed` returns **TRUE** (1)

* `is_equal` returns **TRUE** (1)
```
0 1 SRID=3068;POINT(35426.75747266755 14052.76416914919) SRID=3068;POINT(35426.75747266755 14052.76416914919) 1

```
---
2014-04-03: Mark Johnson, Berlin Germany

---