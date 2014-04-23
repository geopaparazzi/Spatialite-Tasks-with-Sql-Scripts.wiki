How ST_SplitLeft and ST_SplitRight can be used together to resolve missing segments

---

Original Documentation [[`spatialite 4.1.0 SQL functions on type GeomCollection`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p10]] 
   * ST_GeometryN( geom GeomCollection , n Integer ) : Geometry
   * ST_NumGeometries( geom GeomCollection ) : Integer

---
**Note**: 
* Despite the title, `ST_NumGeometries` also works with a 
   * `LINESTRING` and `MULTILINESTRING` 
   * `POLYGON` and `MULTIPOLYGON` 
      * possibly for others

---


```sql
SELECT ST_NumGeometries(soldner_segment) FROM temp_geometries WHERE ROWID=439;
-- store amount in field linestring_count
UPDATE temp_segments SET linestring_count=ST_NumGeometries(soldner_segment);
--- Hakenfelde (Gründung von Groß Berlin - 1920-10-01) with 6 Polygons, returns 6
SELECT name,ST_NumGeometries(soldner_polygon) FROM berlin_geometries_segments WHERE ROWID=334;
--- Hakenfelde (Gebietsaustausch - 1988-07-01) with 1 Polygon, returns 1
SELECT name,ST_NumGeometries(soldner_polygon) FROM berlin_geometries_segments WHERE ROWID=337;
```

---

2014-04-23: Mark Johnson, Berlin Germany

---