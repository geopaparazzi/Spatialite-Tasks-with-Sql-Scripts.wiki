This is a collection of `geopaparazzi` specific sql-querys used to determine
* if this database has valid geopackage based on Revion 9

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

<a name="valid-geopackage_R9"/>
* for spatialite 4.2 with a valid `geopackage_contents` table
<a name="GEOPACKAGE_QUERY_EXTENT_VALID_R9"/>
   * **GEOPACKAGE_QUERY_EXTENT_VALID_R9**
      * this query will only return ***valid*** records

```sql
SELECT DISTINCT
 table_name||';'||REPLACE(identifier,';','-')||';'||
 CASE 
  WHEN data_type = 'features' THEN 'shape' 
  WHEN data_type = 'tiles' THEN 'tile_data' 
  WHEN data_type = 'featuresWithRasters' THEN 'location' 
  END||';'|| 
 CASE 
  WHEN data_type = 'features' THEN 'GeoPackage_features' 
  WHEN data_type = 'tiles' THEN 'GeoPackage_tiles' 
  WHEN data_type = 'featuresWithRasters' THEN 'GeoPackage_featuresWithRasters' 
  END||';'|| 
 'ROWID'||';'||
 CASE 
  WHEN data_type = 'features' THEN '-1' 
  WHEN data_type = 'tiles' THEN '-1' 
  WHEN data_type = 'featuresWithRasters' THEN 'picture' 
  END||' AS vector_key,'
 '-1'||';'||
 '-1'||';'||
 CASE 
  WHEN srid = '1' THEN '4326' 
  WHEN srid = '2' THEN '3857' 
  ELSE srid
  END||';'|| 
 srid||';'||
 REPLACE(identifier,';','-')||';' AS vector_data,
 CASE 
  WHEN last_change IS NULL 
   THEN 'last_change' 
   ELSE last_change
  END||';'|| 
 CASE 
  WHEN max_x IS NULL 
   THEN 'max_x' 
   ELSE max_x
  END||','|| 
 CASE 
  WHEN min_y IS NULL 
   THEN 'min_y' 
   ELSE min_y 
  END||','|| 
 CASE 
  WHEN min_x IS NULL 
   THEN 'min_x' 
   ELSE min_x
  END||','|| 
 CASE 
  WHEN max_y IS NULL 
   THEN 'max_y' 
   ELSE max_y 
  END||';'|| 
  last_change AS vector_extent 
 AS vector_extent 
FROM 
 raster_coverages 
WHERE 
 (last_change IS NULL) OR 
 (min_x IS NULL) OR 
 (min_y IS NULL) OR 
 (max_x IS NULL) OR
 (max_y IS NULL)  
ORDER BY 
 table_name ASC, 
 identifier ASC;
```

<a name="vector_key_data_extent"/>
**Note:** 
* all queries shown here return this format
* each field uses `;` as a delimiter
* this is the same format as used for [--> 'Geometry Layers-Querys'] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific)
   * the `parsing logic` will be the same, even if many of the fields are only informational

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

<a name="GEOPACKAGE_QUERY_EXTENT_INVALID_R9"/>
* This query will attempt to analyze what error has occurred 
   * **GEOPACKAGE_QUERY_EXTENT_INVALID_R9**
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
 table_name||';'||REPLACE(identifier,';','-')||';'||
 CASE 
  WHEN data_type = 'features' THEN 'shape' 
  WHEN data_type = 'tiles' THEN 'tile_data' 
  WHEN data_type = 'featuresWithRasters' THEN 'location' 
  END||';'|| 
 CASE 
  WHEN data_type = 'features' THEN 'GeoPackage_features' 
  WHEN data_type = 'tiles' THEN 'GeoPackage_tiles' 
  WHEN data_type = 'featuresWithRasters' THEN 'GeoPackage_featuresWithRasters' 
  END||';'|| 
 'ROWID'||';'||
 CASE 
  WHEN data_type = 'features' THEN '-1' 
  WHEN data_type = 'tiles' THEN '-1' 
  WHEN data_type = 'featuresWithRasters' THEN 'picture' 
  END||' AS vector_key,'
 '-1'||';'||
 '-1'||';'||
 CASE 
  WHEN srid = '1' THEN '4326' 
  WHEN srid = '2' THEN '3857' 
  ELSE srid
  END||';'|| 
 srid||';'||
 REPLACE(identifier,';','-')||';' AS vector_data,
 CASE 
  WHEN last_change IS NULL 
   THEN 'last_change' 
   ELSE last_change
  END||';'|| 
 CASE 
  WHEN max_x IS NULL 
   THEN 'max_x' 
   ELSE max_x
  END||','|| 
 CASE 
  WHEN min_y IS NULL 
   THEN 'min_y' 
   ELSE min_y 
  END||','|| 
 CASE 
  WHEN min_x IS NULL 
   THEN 'min_x' 
   ELSE min_x
  END||','|| 
 CASE 
  WHEN max_y IS NULL 
   THEN 'max_y' 
   ELSE max_y 
  END||';'|| 
  last_change AS vector_extent 
 AS vector_extent 
FROM 
 raster_coverages 
WHERE 
 (last_change IS NULL) OR 
 (min_x IS NULL) OR 
 (min_y IS NULL) OR 
 (max_x IS NULL) OR
 (max_y IS NULL)  
ORDER BY 
 table_name ASC, 
 identifier ASC;
```

--

<a name="GEOPACKAGE_QUERY_EXTENT_LIST_R9"/>
* This query will attempt to return information that should never fail:
   * **GEOPACKAGE_QUERY_EXTENT_LIST_R9**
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