Creating LINESTRING segments from existing POLYGONS

---


```sql
DROP TABLE IF EXISTS temp_geometries;
CREATE TABLE temp_geometries AS
SELECT
 (
  SELECT admin.name 
  FROM berlin_admin AS admin 
  WHERE 
   (admin.changed_type = 2) AND 
   (polygon.id_admin=admin.id_admin) AND
   (polygon.valid_since BETWEEN admin.valid_since AND admin.valid_until)
 )||','||
 (
  SELECT admin.name 
  FROM berlin_admin AS admin 
  WHERE 
   (admin.changed_type = 2) AND 
   (segments.id_admin=admin.id_admin) AND
   (segments.valid_since BETWEEN segments.valid_since AND admin.valid_until)
  )||' - '||
 polygon.valid_since AS name,'' AS comment,
 polygon.id_admin AS belongs_to_01,segments.id_admin AS belongs_to_02, 
 polygon.valid_since,
 polygon.valid_until,
 ST_LineMerge
 (
  ST_Intersection
  (
   (polygon.soldner_polygon),
   (segments.soldner_polygon)
  )
 )
 AS soldner_segment,
 ST_GeometryType
 (
  ST_LineMerge
  (
   ST_Intersection
   (
    (polygon.soldner_polygon),
    (segments.soldner_polygon)
   )
  )
 )
 AS geometry_type
FROM 
 berlin_geometries AS polygon
 INNER JOIN 
 berlin_geometries AS segments 
WHERE 
(
 (polygon.id_geometry <> segments.id_geometry) AND 
 (segments.admin_level = 10) AND 
 (segments.id_admin NOT IN (1911000001,1911000004,1911000005,1911000006,1911000007)) AND
 (segments.soldner_polygon NOT NULL) AND
 (polygon.valid_since BETWEEN segments.valid_since AND segments.valid_until) AND
 ST_Intersects
 (
  (polygon.soldner_polygon),
  (segments.soldner_polygon)
 ) AND
 (
  ST_GeometryType
  (
   ST_Intersection
   (
    (polygon.soldner_polygon),
    (segments.soldner_polygon)
   )
  ) <> 'POINT'
 )
) AND
(
 (polygon.admin_level = 10) AND 
 (polygon.id_admin NOT IN (1911000001,1911000004,1911000005,1911000006,1911000007)) AND
 (polygon.soldner_polygon NOT NULL));
```
---

2014-04-22: Mark Johnson, Berlin Germany

---