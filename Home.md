Welcome to the Spatialite-Tasks-with-Sql-Scripts wiki!

* Goals:
   * Expand on the Sql-Syntax used with Spatialite 
      * specially with the 0-base and 1-based parameters
   * Completion of specific Tasks using a **combination** of different commands
   * Use of Sql-Scripts build Databases with Geometries
   * Creation of Spatial-Views

Most of these sample are based on experiences during an ongoing project
* therefore will be updated often

---
<a name="commands"/>
* `Commands`:
   * [['ST_AddPoint'|ST_AddPoint]]
   * [['ST_Equals,ST_IsClosed,ST_IsRing,ST_IsSimple'|ST_Equals,IsClosed,IsRing,IsSimple]]
   * [['ST_CollectionExtract'|ST_CollectionExtract]]
   * [['ST_Collect and ST_LineMerge'|What-is-the-difference-between-ST_Collect(LINESTRING)-and-ST_LineMerge(ST_Collect(LINESTRING))]]
   * [['ST_Intersects,ST_Intersection'|ST_Intersects,ST_Intersection]]
   * [['ST_Line_Substring'|ST_Line_Substring]]
   * [['ST_NumGeometries'|ST_NumGeometries]]
   * [['MakeLine (without 'ST_')'|MakeLine]]
   * [['ST_SetPoint'|ST_SetPoint]]
   * [['ST_SplitLeft and ST_SplitRight'|ST_SplitLeft--Right]]
   * [['CreateSpatialIndex'|CreateSpatialIndex]]


---
<a name="themes"/>
* `Themes`: 
   * [['cause(es) of a ST_Collect(LINESTRING) not creating a valid POLYGON?'|What-could-be-the-cause(es)-of-a-ST_Collect(LINESTRING)-not-creating-a-valid-POLYGON]]
   * [['difference in the usage of ST_Collect(LINESTRING) and ST_LineMerge(ST_Collect(LINESTRING))'|What-is-the-difference-between-ST_Collect(LINESTRING)-and-ST_LineMerge(ST_Collect(LINESTRING))]]
   * [['using ST_LineMerge and ST_Intersection to rebuild 2 LINESTRINGs'|using-ST_LineMerge-and-ST_Intersection-to-rebuild-2--LINESTRINGs]]
   * [['using a `:memory:` db in sql scripts'|using-a-memory-db-in-sql-scripts]] 
   * [['using ST_Line_Substring to retrieve center of a LINESTRING'|using-ST_Line_Substring-to-retrieve-center-of-LINESTRING]] 
      * with a sample for `MULTILINESTRING`s 
   * [['using VirtualText to import csv files'|using-VirtualText-to-import-csv-files]] 
      * with a sample for `MULTILINESTRING`s 
* `SpatialView Themes`:
   * [['Index Page for SpatialView'|SpatialView-Index]]
* `RasterLite2 Themes`:
   * [['Index Page for RasterLite2'|RasterLite2-Index]]
* `GeoPackage Themes (R10)`:
   * [['Index Page for GeoPackage'|GeoPackage-Index]]
* `Spatialite Network Tools`:
   * [['Index Page for Network Tools'|Network-Tools-Index]]
* `Spatialite Importing Shapefiles`:
   * [['Index Page for Importing Shapefiles'|Importing-Shapefiles-Index]]

---
<a name="database-designing"/>
* `Database Designing Themes`:
   * [['Index Page for Database Designing Issues'|Database-Designing-Index]]

---
<a name="geopaparazzi-specific"/>
* `geopaparazzi-specific`: 

   * [['Changes in geopaparazzi spatialite support '|checkDatabaseTypeAndValidity-geopaparazzi-specific]]
   * [['Sql used to retrieve Spatialite Geometries'|VECTOR_LAYERS_QUERYS-geopaparazzi-specific]]
      * the sql shown can be used to test the validity of the Database that are to be used with `geopaparazzi` 
          * these can be used in `spatialite_gui`
      * [['Description of the record returned'|VECTOR_LAYERS_QUERYS-geopaparazzi-specific#vector_key_data_extent]]
         * [for spatialite 4.0 with a valid `vector_layers_statistics` view] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#valid-spatialite_40)
            * [VECTOR_LAYERS_QUERY_EXTENT_VALID_V4] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VECTOR_LAYERS_QUERY_EXTENT_VALID_V4)
            * [VECTOR_LAYERS_QUERY_EXTENT_INVALID_V4] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VECTOR_LAYERS_QUERY_EXTENT_INVALID_V4)
            * [VECTOR_LAYERS_QUERY_EXTENT_LIST_V4] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VECTOR_LAYERS_QUERY_EXTENT_LIST_V4)
         * [for spatialite 4.0 with non-working `vector_layers_statistics`] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#invalid-spatialite_40)
            * [LAYERS_QUERY_EXTENT_VALID_V4] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_VALID_V4)
            * [LAYERS_QUERY_EXTENT_INVALID_V4] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_INVALID_V4)
            * [LAYERS_QUERY_EXTENT_LIST_V4] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_LIST_V4)
         * [LAYERS_QUERY_EXTENT_VALID_V3] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#pre-spatialite)
            * `tables`
               * [LAYERS_QUERY_EXTENT_VALID_V3] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_VALID_V3)
               * [LAYERS_QUERY_EXTENT_INVALID_V3] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_INVALID_V3)
               * [LAYERS_QUERY_EXTENT_LIST_V3] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_LIST_V3)
            * `views`
               * [VIEWS_QUERY_EXTENT_VALID_V3] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VIEWS_QUERY_EXTENT_VALID_V3)
               * [VIEWS_QUERY_EXTENT_INVALID_V3] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VIEWS_QUERY_EXTENT_INVALID_V3)
               * [VIEWS_QUERY_EXTENT_LIST_V3] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VIEWS_QUERY_EXTENT_LIST_V3)
         * [for spatialite 4.2 with a valid `raster_coverages` table] (RASTER_COVERAGES_QUERYS-geopaparazzi-specific#valid-rasterlite2_42)
            * [RASTER_COVERAGES_QUERY_EXTENT_VALID_V42] (RASTER_COVERAGES_QUERYS-geopaparazzi-specific#RASTER_COVERAGES_QUERY_EXTENT_VALID_V42)
            * [RASTER_COVERAGES_QUERY_EXTENT_INVALID_V42] (RASTER_COVERAGES_QUERYS-geopaparazzi-specific#RASTER_COVERAGES_QUERY_EXTENT_INVALID_V42)
            * [RASTER_COVERAGES_QUERY_EXTENT_LIST_V42] (RASTER_COVERAGES_QUERYS-geopaparazzi-specific#RASTER_COVERAGES_QUERY_EXTENT_LIST_V42)
<a name="GEOPACKAGE_QUERY"/>
         * [for GeoPackage R10 with a valid `geopackage_contents` table] (GEOPACKAGE_QUERY_R10-geopaparazzi-specific)
            * [GEOPACKAGE_QUERY_EXTENT_VALID_R10] (GEOPACKAGE_QUERY_R10-geopaparazzi-specific#GEOPACKAGE_QUERY_EXTENT_VALID_R10)
            * [GEOPACKAGE_QUERY_EXTENT_INVALID_R10] (GEOPACKAGE_QUERY_R10-geopaparazzi-specific#GEOPACKAGE_QUERY_EXTENT_INVALID_R10)
            * [GEOPACKAGE_QUERY_EXTENT_LIST_R10] (GEOPACKAGE_QUERY_R10-geopaparazzi-specific#GEOPACKAGE_QUERY_EXTENT_LIST_R10)
   * [['How geopaparazzi checks for valid geometries'|Spatialite-validity-checks-geopaparazzi-specific]]
   * [['Spatialite test Databases used to check for valid geometries'|Spatialite-test-databases-geopaparazzi-specific]]


---
2014-06-07: Mark Johnson, Berlin Germany

---