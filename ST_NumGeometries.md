Returns the count of possible Geometries inside the Geometry

[--> 'List of Sql-Commands'] (Home#commands) 

---

Original Documentation [[`Spatialite-Functions SQL functions on type GeomCollection`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-latest.html#p10]] 
   * ST_GeometryN( geom GeomCollection , n Integer ) : Geometry
      * return `n` Geometry
         * 1-based (i.e. for the first : `1` must be used)
   * ST_NumGeometries( geom GeomCollection ) : Integer
      * return of geometries found

---
**Note**: 
* Despite the title, `ST_NumGeometries` also works with a 
   * `POINT` and `MULTIPOINT` 
   * `LINESTRING` and `MULTILINESTRING` 
   * `POLYGON` and `MULTIPOLYGON` 
      * possibly for others

---


```sql
SELECT ST_NumGeometries(soldner_segment) FROM temp_geometries WHERE ROWID=439;
-- store amount in field linestring_count
UPDATE temp_segments SET linestring_count=ST_NumGeometries(soldner_segment);
--- Nollendorfstraße 32 with 1 Point, returns 1
SELECT street_nummer,ST_NumGeometries(soldner_center) FROM berlin_strassen_nr_geometry WHERE id_strasse_nr=187106;
--- Nollendorfstraße with 43 Points, returns 43 and the first point
SELECT name,ST_NumGeometries(soldner_points),ST_GeometryN(soldner_points,1) FROM berlin_strassen_geometry WHERE id_strasse=3258;
--- Hakenfelde (Gründung von Groß Berlin - 1920-10-01) with 6 Polygons, returns 6
SELECT name,ST_NumGeometries(soldner_polygon) FROM berlin_geometries_segments WHERE ROWID=334;
--- Hakenfelde (Gebietsaustausch - 1988-07-01) with 1 Polygon, returns 1
SELECT name,ST_NumGeometries(soldner_polygon) FROM berlin_geometries_segments WHERE ROWID=337;
```

---

2014-04-23: Mark Johnson, Berlin Germany

---