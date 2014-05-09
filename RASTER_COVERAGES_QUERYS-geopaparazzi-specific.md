This is a collection of `geopaparazzi` specific sql-querys used to determine
* if this a valid spatial rasterlite2 database

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Themes'] (Home#themes) 

[--> 'List of Database-Designing'] (Database-Designing-Index#themes) 

[--> 'List of Geopaparazzi Specific Themes'] (Home#geopaparazzi-specific) 

---

There a 3 categories:

* return only `valid` results
   * if ***invalid*** an empty result will be returned
* return only `invalid` results
   * if ***valid*** an empty result will be returned
* return `minimal` results
   * if ***valid*** or ***invalid*** the same results will be returned

---
---

<a name="valid-rasterlite2_42"/>
* for spatialite 4.2 with a `valid raster_coverages` table
<a name="RASTER_COVERAGES_QUERY_EXTENT_VALID_V42"/>
   * **RASTER_COVERAGES_QUERY_EXTENT_VALID_V42**
      * this query will only return ***valid*** records
         * **Note**: `spatial_index_enabled` **must** be `1`
            * `geopaparazzi` **cannot** display a geometry **without** a `SpatialIndex`



```sql
SELECT 
 sample_type,pixel_type,num_bands,quality,
 tile_height,vert_resolution
FROM raster_coverages;
```
```sql
SELECT DISTINCT
 coverage_name||';'||REPLACE(title,';','-')||';'||
 'RasterLite2'||';'||compression||';'||horz_resolution AS vector_key,
 pixel_type||';'||
 tile_width||';'||srid||';'||
 REPLACE(abstract,';','-')||';' AS vector_data,
 vector_layers_statistics.row_count||';'||
 extent_minx||','||extent_miny||','||
 extent_maxx||','||extent_maxy||';'|| 
 strftime('%Y-%m-%dT%H:%M:%fZ','now') AS vector_extent 
FROM  
 raster_coverages 
WHERE 
 (statistics  IS NOT NULL) AND 
 (extent_minx IS NOT NULL) AND 
 (extent_miny IS NOT NULL) AND 
 (extent_maxx IS NOT NULL) AND 
 (extent_maxy IS NOT NULL) 
ORDER BY  
 coverage_name, 
 title ASC;
```

---

2014-05-08: Mark Johnson, Berlin Germany

---