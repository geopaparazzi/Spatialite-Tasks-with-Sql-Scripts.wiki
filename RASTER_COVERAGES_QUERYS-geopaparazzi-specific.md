This is a collection of `geopaparazzi` specific sql-querys used to determine
* if this database has valid rasterlite2 raster-layers

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Themes'] (Home#themes) 

[--> 'List of Database-Designing'] (Database-Designing-Index#themes) 

[--> 'List of Geopaparazzi Specific Themes'] (Home#geopaparazzi-specific) 

[--> 'List of Geometry Layers-Querys'] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific) 


---

There are 3 categories:

* return only `valid` results
   * if ***invalid*** an empty result will be returned
* return only `invalid` results
   * if ***valid*** an empty result will be returned
* return `minimal` results
   * if ***valid*** or ***invalid*** the same results will be returned

---

<a name="valid-rasterlite2_42"/>
* for spatialite 4.2 with a `valid raster_coverages` table
<a name="RASTER_COVERAGES_QUERY_EXTENT_VALID_V42"/>
   * **RASTER_COVERAGES_QUERY_EXTENT_VALID_V42**
      * this query will only return ***valid*** records
         * **Note**: `spatial_index_enabled` **must** be `1`
            * `geopaparazzi` **cannot** display a geometry **without** a `SpatialIndex`

```sql
SELECT DISTINCT
 coverage_name||';'||REPLACE(title,';','-')||';'||
 'RasterLite2'||';'||compression||';'||horz_resolution AS vector_key,
 pixel_type||';'||
 tile_width||';'||srid||';'||
 REPLACE(abstract,';','-')||';' AS vector_data,
 num_bands||';'||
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
 coverage_name ASC, 
 title ASC;
```

<a name="vector_key_data_extent"/>
**Note:** 
* all queries shown here return this format
* each field uses `;` as a delimiter
* this is the same format as used for [--> 'Geometry Layers-Querys'] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific)
   * even if many of the fields are for information only

This will return 3 fields:
* `vector_key`
   * `berlin_postgrenzen.1890;Berlin Straube Postgrenzen;RasterLite2;LOSSY_WEBP;1.13008623862252`
      * `coverage_name` 
      * `title` 
         * any `;` will be replaced with `-`
      * `table-type` : only `RasterLite2`
      * `compression` : as information only - not needed for geopaparazzi
      * `horz_resolution` : as information only - not needed for geopaparazzi
* `vector_data`
   * `RGB;512;3068;1890 - 1:17777;;`
      * `pixel_type` : not needed for geopaparazzi
      * `coordinate dimension` : 2 = XY
      *  `srid` : the srid of the Raster (here `Soldner Berlin`)
      * `abstract` 
         * any `;` will be replaced with `-`
* `vector_extent`
   * `3;17903.0354299312,17211.5335278146,29889.8601630003,26582.2086184726;2014-05-09T03:28:27.067Z`
      *  `num_bands` : not needed for geopaparazzi
      *  `bounds` : separated with a  `,`
         * `x_min` 
         * `y_min` 
         * `x_max` 
         * `y_max` 
      *  `date-time stamp` : not used by geopaparazzi

<a name="RASTER_COVERAGES_QUERY_EXTENT_INVALID_V42"/>
* This query will attempt to analyze what error has occurred 
   * **RASTER_COVERAGES_QUERY_EXTENT_INVALID_V42**
      * this query will only return ***invalid*** records
         * this can happen under the following conditions

```sql
SELECT RL2_CreateCoverage('raster_coverages_query_extent_invalid',
        'UINT8','RGB',3,'WEBP',80,512,512,3068,1.130086238622524);
```

* but no: `SELECT RL2_LoadRaster(...)` was executed
   * `no imagie, no validitie ...`

--
This will return the same 3 fields above:
* only those fields have no ***valid*** value
   * will return the `field-name` 
      * in this way we can attempt why it is invalid
      * thus need not be loaded into geopaparazzi

```sql
SELECT DISTINCT
 coverage_name||';'||REPLACE(title,';','-')||';'||
 'RasterLite2'||';'||compression||';'||horz_resolution AS vector_key,
 pixel_type||';'||
 tile_width||';'||srid||';'||
 REPLACE(abstract,';','-')||';' AS vector_data,
 CASE 
  WHEN statistics IS NULL 
   THEN 'statistics' 
   ELSE pixel_type
  END||';'|| 
 CASE 
  WHEN extent_minx IS NULL 
   THEN 'extent_minx' 
   ELSE extent_minx
  END||','|| 
 CASE 
  WHEN extent_miny IS NULL 
   THEN 'extent_miny' 
   ELSE extent_miny
  END||','|| 
 CASE 
  WHEN extent_maxx IS NULL 
   THEN 'extent_maxx' 
   ELSE extent_maxx 
  END||','|| 
 CASE 
  WHEN extent_maxy IS NULL 
   THEN 'extent_maxy' 
   ELSE extent_maxy 
  END||';'|| 
  strftime('%Y-%m-%dT%H:%M:%fZ','now') AS vector_extent 
 AS vector_extent 
FROM 
 raster_coverages 
WHERE 
 (statistics IS NULL) OR 
 (extent_minx IS NULL) OR 
 (extent_miny IS NULL) OR 
 (extent_maxx IS NULL) OR
 (extent_maxy IS NULL)  
ORDER BY 
 coverage_name ASC, 
 title ASC;
```

--

<a name="RASTER_COVERAGES_QUERY_EXTENT_LIST_V42"/>
* This query will attempt to return information that should never fail:
   * **RASTER_COVERAGES_QUERY_EXTENT_LIST_V42**
      * this query will retrieve minimal information on a ***valid*** or ***invalid*** database

```sql
SELECT DISTINCT
 coverage_name||';'||REPLACE(title,';','-')||';'||
 'RasterLite2'||';'||compression||';'||horz_resolution AS vector_key,
 pixel_type||';'||
 tile_width||';'||srid||';'||
 REPLACE(abstract,';','-')||';' AS vector_data
FROM  
 raster_coverages 
ORDER BY  
 coverage_name ASC, 
 title ASC;
```

This will return the first 2 fields above:
* this query may not be needed since
   * **RASTER_COVERAGES_QUERY_EXTENT_INVALID_V42**
      * will now be used

---

2014-05-09: Mark Johnson, Berlin Germany

---