This is a collection of `geopaparazzi` specific sql-querys used to determine
* if this database has valid geopackage based on Revision 10

**Note:**
* there is only a `minimal` support of GeoPackage files
   * due to the lack of extensive samples - or - otherwise the usage of this format
* this has been tested with the only GeoPackage files R10 that I have seen
  * `20140101.world_Haiti.gpkg`    [the only sample with ***tiles*** and geometries]
  * `haiti-vectors-split.gpkg`     [only geometries]
  * `geonames_belgium.gpkg`        [only geometries]
  * `simple_sewer_features.gpkg`   [only geometries]

* `gdal-command` to import a `shape` to a GeoPackage R10
   * April 2014 GDAL/OGR 1.11.0 release
```sql
ogr2ogr -s_srs EPSG:3068 -t_srs EPSG:3068 -f GPKG 
 Berlin_Postleitzahlen.gpkg 
 postleitzahlen_shape/20121010.Postleitzahlen/Plz201208.shp
```

--

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Themes'] (Home#themes) 

[--> 'List of Database-Designing'] (Database-Designing-Index#themes) 

[--> 'List of Geopaparazzi Specific Themes'] (Home#geopaparazzi-specific) 

[--> 'List of Geometry Layers-Querys'] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific) 

[--> 'List of RasterLite2 Layers-Querys'] (RASTER_COVERAGES_QUERYS-geopaparazzi-specific)

---

There are 3 categories:

* return only `valid` results
   * if ***invalid*** an empty result will be returned
* return only `invalid` results
   * if ***valid*** an empty result will be returned
* return `minimal` results
   * if ***valid*** or ***invalid*** the same results will be returned

---

<a name="valid-geopackage_R10"/>
* for GeoPackage R9 with a valid `geopackage_contents` table
<a name="GEOPACKAGE_QUERY_EXTENT_VALID_R10"/>
   * **GEOPACKAGE_QUERY_EXTENT_VALID_R10**
      * this query will only return ***valid*** records

```sql
SELECT DISTINCT
 table_name||';'||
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
 CASE 
  WHEN data_type = 'features' THEN 'ROWID' 
  WHEN data_type = 'tiles' THEN 
  (
   SELECT min(zoom_level) FROM gpkg_tile_matrix 
   WHERE table_name = ''||table_name||''
  ) 
  WHEN data_type = 'featuresWithRasters' THEN 'ROWID' 
  END||';'||
 CASE 
  WHEN data_type = 'features' THEN '-1' 
  WHEN data_type = 'tiles' THEN 
  (
   SELECT max(zoom_level) FROM gpkg_tile_matrix 
   WHERE table_name = ''||table_name||''
  )
  WHEN data_type = 'featuresWithRasters' THEN 'picture' 
  END AS vector_key,
 CASE 
  WHEN data_type = 'features' THEN 'ROWID' 
  WHEN data_type = 'tiles' THEN 
  (
   SELECT min(zoom_level) FROM gpkg_tile_matrix 
   WHERE table_name = ''||table_name||''
  ) 
  WHEN data_type = 'featuresWithRasters' THEN 'ROWID' 
  END||';'||
 REPLACE(description,';','-')||';'||
 CASE 
  WHEN srs_id = '1' THEN '4326' 
  WHEN srs_id = '2' THEN '3857' 
  ELSE srs_id
  END||';'||
 REPLACE(identifier,';','-')||';' AS vector_data,
 '-1'||';'||
 min_x||';'||
 min_y||';'||
 max_x||';'||
 max_y||';'||
 last_change AS vector_extent 
FROM 
 gpkg_contents
WHERE 
 (last_change IS NOT NULL) AND
 (min_x IS NOT NULL) AND
 (min_y IS NOT NULL) AND
 (max_x IS NOT NULL) AND
 (max_y IS NOT NULL)  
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
   * `fromosm_tiles;tile_data;GeoPackage_tiles;0;10`
   * `geonames;shape;GeoPackage_features;ROWID;-1`

      * `table_name` 
      * `geometry_field` 
         * for  `features` and `featuresWithRasters`
            * the (hopefully) default name of the geometry-field `shape`
         * for  `tiles`
            * the (hopefully) default name of the tiles-field `location`
      * `data_type` 
         * `features` will be replaced with `GeoPackage_features`
         * `tiles` will be replaced with `GeoPackage_tiles`
         * `featuresWithRasters` will be replaced with `GeoPackage_featuresWithRasters`

      * `Primary-Key`: 
         * for  `tiles`
            * the **max** Zoom-level
         * for  `features` and `featuresWithRasters`
            * `ROWID` : not used
      * `picture`: 
         * for  `featuresWithRasters`
            * the (hopefully) default name of the tiles-field `picture`
         * for  `features` and `tiles`
            * `-1` : not used
* `vector_data`
   * `0;© OpenStreetMap contributors, See http://www.openstreetmap.org/copyright;3857;OSM Tiles;`
   * `ROWID;Data from http://www.geonames.org/, under Creative Commons Attribution 3.0 License;4326;Geonames;`

      * `geometry_type`: 
         * for  features` and `featuresWithRasters`
            * the geometry_type
         * for  ``tiles`
            * `-1` : not used
      * `description` : 
         * any `;` will be replaced with `-`
      *  `srid` : the set srid 
         * if `1` was used: will set as `4326`
         * if `2` was used: will set as `3857`
      * `identifier` : 
         * any `;` will be replaced with `-`
* `vector_extent`
   * `-1;-20037508.3428;-20037471.2051;20037508.3428;20037471.2051;2013-12-25T06:18:35.000Z`
   * `-1;-75.5;18.0;-71.06667;20.08333;2013-12-24T16:32:14.000000Z`
      *  `nothing` : not used
      *  `bounds` : separated with a  `,`
         * `x_min` 
         * `y_min` 
         * `x_max` 
         * `y_max` 
      *  `date-time stamp` : not used by geopaparazzi

<a name="GEOPACKAGE_QUERY_EXTENT_INVALID_R10"/>
* This query will attempt to analyze what error has occurred 
   * **GEOPACKAGE_QUERY_EXTENT_INVALID_R10**
      * this query will only return ***invalid*** records

--
This will return the same 3 fields above:
* only those fields have no ***valid*** value
   * will return the `field-name` 
      * in this way we can attempt why it is invalid
      * thus need not be loaded into geopaparazzi

```sql
SELECT DISTINCT
 table_name||';'||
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
 CASE 
  WHEN data_type = 'features' THEN 'ROWID' 
  WHEN data_type = 'tiles' THEN 
  (
   SELECT min(zoom_level) FROM gpkg_tile_matrix 
   WHERE table_name = ''||table_name||''
  ) 
  WHEN data_type = 'featuresWithRasters' THEN 'ROWID' 
  END||';'||
 CASE 
  WHEN data_type = 'features' THEN '-1' 
  WHEN data_type = 'tiles' THEN 
  (
   SELECT max(zoom_level) FROM gpkg_tile_matrix 
   WHERE table_name = ''||table_name||''
  )
  WHEN data_type = 'featuresWithRasters' THEN 'picture' 
  END AS vector_key,
 REPLACE(identifier,';','-')||';'||
 REPLACE(description,';','-')||';'||
 '-1'||';'||
 CASE 
  WHEN srs_id = '1' THEN '4326' 
  WHEN srs_id = '2' THEN '3857' 
  ELSE srs_id
  END||';'|| 
 srs_id||';'||
 REPLACE(identifier,';','-')||';' AS vector_data,
 '-1'||';'||
 CASE 
  WHEN min_x IS NULL 
   THEN 'min_x' 
   ELSE min_x
  END||','|| 
 CASE 
  WHEN min_y IS NULL 
   THEN 'min_y' 
   ELSE min_y 
  END||','|| 
 CASE 
  WHEN max_x IS NULL 
   THEN 'max_x' 
   ELSE max_x
  END||','|| 
 CASE 
  WHEN max_y IS NULL 
   THEN 'max_y' 
   ELSE max_y 
  END||';'|| 
 CASE 
  WHEN last_change IS NULL 
   THEN 'last_change' 
   ELSE last_change
  END
 AS vector_extent 
FROM 
 gpkg_contents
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

<a name="GEOPACKAGE_QUERY_EXTENT_LIST_R10"/>
* This query will attempt to return information that should never fail:
   * **GEOPACKAGE_QUERY_EXTENT_LIST_R10**
      * this query will retrieve minimal information on a ***valid*** or ***invalid*** database

```sql
SELECT DISTINCT
 table_name||';'||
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
 CASE 
  WHEN data_type = 'features' THEN 'ROWID' 
  WHEN data_type = 'tiles' THEN 
  (
   SELECT min(zoom_level) FROM gpkg_tile_matrix 
   WHERE table_name = ''||table_name||''
  ) 
  WHEN data_type = 'featuresWithRasters' THEN 'ROWID' 
  END||';'||
 CASE 
  WHEN data_type = 'features' THEN '-1' 
  WHEN data_type = 'tiles' THEN 
  (
   SELECT max(zoom_level) FROM gpkg_tile_matrix 
   WHERE table_name = ''||table_name||''
  )
  WHEN data_type = 'featuresWithRasters' THEN 'picture' 
  END AS vector_key
FROM 
 gpkg_contents
ORDER BY 
 table_name ASC, 
 identifier ASC;
```

This will return the first 2 fields above:
* this query may not be needed since
   * **RASTER_COVERAGES_QUERY_EXTENT_INVALID_V42**
      * will now be used

---

2014-05-10: Mark Johnson, Berlin Germany

---