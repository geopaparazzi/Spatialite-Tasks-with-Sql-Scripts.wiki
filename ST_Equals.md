Compare Geometries

Original Documentation [[`spatialite 4.1.0 SQL functions that test spatial relationships`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p12]] 
   * ST_Equals( geom1 Geometry , geom2 Geometry ) : Integer 

```sql
SELECT 
AsEWKT((SELECT ST_StartPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 373)) AS point_one,
AsEWKT((SELECT ST_EndPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 84)) AS point_two,
ST_Equals
( 
 (SELECT ST_StartPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 373),
 (SELECT ST_EndPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 84)
) AS result;
```
returns **TRUE** (1)
```
SRID=3068;POINT(35426.75747266755 14052.76416914919) SRID=3068;POINT(35426.75747266755 14052.76416914919) 1

```
---
2014-04-03: Mark Johnson, Berlin Germany

---