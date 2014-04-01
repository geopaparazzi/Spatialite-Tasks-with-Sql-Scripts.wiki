Setting a specific POINT in a LINESTRING

Original Documentation [[`spatialite 4.1.0 SQL functions on type LineString]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p7]] 
   * ST_SetPoint( line LineString , position Integer , point Point ) : Linestring

```sql
SELECT name,ST_SetPoint
(
 soldner_segment,
 0,
 (SELECT ST_EndPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 730)
)
FROM berlin_ortsteil_segments
WHERE id_segment = 731;
```

```sql
```


---
2014-04-01: Mark Johnson, Berlin Germany

---