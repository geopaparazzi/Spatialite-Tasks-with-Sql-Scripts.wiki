This Page will contain a list of test Spatialite Databases used to
* test the validity
* check and test the version control
* contains certain errors that may possible (where practical) be corrected 

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Themes'] (Home#themes) 

[--> 'List of Database-Designing'] (Database-Designing-Index#themes) 

[--> 'List of Geopaparazzi Specific Themes'] (Home#geopaparazzi-specific) 

---
---
<a name="test-spatialite_databases"/>
* Spatialtite test databases (to be found in the `spatialite_versions` directory of this repository)
   * original spatialite test databases for pre-3.0 versions
      * `spatialite_2-0.test.db`
         * has only a `sqlite_stat1` table [existed until version `2.2`]
            * will be treated as a `2.2` version
      * `spatialite_2-1.test.sqlite` **and**
      * `spatialite_2-2.test.sqlite` **and**
      * `spatialite_2-3.test.sqlite` 
         * do **not** have a `views_geometry_columns` table
            * they are considered **invalid** and will be skipped without error
      * `ItalyRail.atlas.sqlite`
            * will be treated as a `2.4` version
         * this exceeds the maximum size (50 MB) permitted by git and is not included
         * can be downloaded from
            * [[gaia-sins/libreatlas-resources/ItalyRail.zip|http://www.gaia-gis.it/gaia-sins/libreatlas-resources/ItalyRail.zip]]
         * [the corrections that `geopaparazzi` will perform can be seen here] (#result_ItalyRail.atlas.sqlite)
      * `spatialite_2-4.dogane.sqlite` [2009-10-29]
         * this contains only `SpatialTable`'s 
      * `spatialite_2-4.spatialview.sqlite` [2009-10-29]
         * this contains a `SpatialView` and `SpatialTable`'s 
            * possibly the first `SpatialView` ever
               * [the LAYERS_QUERY_EXTENT_VALID_V3 must be used] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_VALID_V3)
            * there is no `VIRTUAL TABLE SpatialIndex` 
               * which often occurs in pre-spatialite 3 Databases
         * [the corrections that `geopaparazzi` will perform can be seen here] (#result_spatialite_2-4.spatialview.sqlite)
   * spatialite test databases with known errors that may need correction
<a name="20131217.aurina.sqlite"/>
      * `20131217.aurina.sqlite`
         * pre-spatialite 4.*
         * old format for `type` and `coord_dimension` fields in `geometry_columns`
         * missing `layer_statistics` table
               * [the VECTOR_LAYERS_QUERY_EXTENT_VALID_V4 fails] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VECTOR_LAYERS_QUERY_EXTENT_VALID_V4)
               * [the LAYERS_QUERY_EXTENT_VALID_V4 fails] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_VALID_V4)
               * [the LAYERS_QUERY_EXTENT_VALID_V3 fails] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_VALID_V3)
         * [the corrections that `geopaparazzi` will perform can be seen here] (#result_20131217.aurina.sqlite)
      * `Tim_Howard.ADK_TestDB.sqlite` **and**
      * `Eli_Adam.NGS_BM.sqlite`
         * pre-spatialite 4.* that has been changed by a spatialite 4.* software
            * still has a `layer_statistics` table with valid data
               * which spatialite 4 Databases do **not** have
            * `vector_layers_statistics` exists with `NULL` values
               * [the VECTOR_LAYERS_QUERY_EXTENT_VALID_V4 fails] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VECTOR_LAYERS_QUERY_EXTENT_VALID_V4)
               * [the LAYERS_QUERY_EXTENT_VALID_V4 must be used] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_VALID_V4)
         * [the corrections that `geopaparazzi` will perform can be seen here] (#result_Tim_Howard.ADK_TestDB.sqlite)

---
***SpatialiteDatabaseType***
* `SPATIALITE2` 
   * version `2.0` until `2.3`
      * these versions are **not** supported [no `views_geometry_columns`]
         * avoids a `IllegalArgumentException` in `DaoSpatialite.SpatialiteDatabaseType`
* `SPATIALITE3` 
   * version `2.4` until `3.*`
* `SPATIALITE4` 
   * version `4.*` 

---
**Results**:
* the changes that `geopaparazzi` make for the above test db's:

<a name="result_ItalyRail.atlas.sqlite"/>
* `ItalyRail.atlas.sqlite`
   * no corrections were needed
      * this Database had a valid Virtual `SpatialIndex` Table
      * [the LAYERS_QUERY_EXTENT_VALID_V3 shows] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_VALID_V3)

```
TrueMarble_metadata;geometry;SpatialTable;ROWID;-1;3;2;4326;1;195;6.25,35.2520833333333,18.75,47.75;2014-04-20T06:56:28.146Z
admin_areas;geom;SpatialTable;ROWID;-1;6;2;4326;1;8224;6.62662136875086,35.4923866204876,18.5203843199615,47.0917763919494;2014-04-20T06:56:28.146Z
railway_stations;geom;SpatialTable;ROWID;-1;1;2;4326;1;2607;6.7099661,36.7336061,18.4140906,46.9381359;2014-04-20T06:56:28.146Z
railways;geom;SpatialTable;ROWID;-1;5;2;4326;1;30754;6.6575914,36.7296309,18.4812289,47.0206088;2014-04-20T06:56:28.146Z
srtm_metadata;geometry;SpatialTable;ROWID;-1;3;2;4326;1;1211;6.2493751041835,35.2512081320119,18.7489585069537,47.7507915347821;2014-04-20T06:56:28.146Z
towns;geom;SpatialTable;ROWID;-1;1;2;4326;1;20021;6.68333,35.8629,18.48593,47.05;2014-04-20T06:56:28.146Z
```
   * although `geopaparazzi` does not support the `atlas` format directly
      * the file extension will **not** be recognized  (here I added `.sqlite`)
      * the included `rasters` **cannot** be read
      * the geometries can 
         * railroads, railroad stations, administration areas and towns

 ![tables admin_areas and railways venice](images/geopaparazzi_testdb/20140419.ItalyRail_atlas_venice.png)

 ![table railways north italy](images/geopaparazzi_testdb/20140419.ItalyRail_atlas_railroads.png)

<a name="result_spatialite_2-4.spatialview.sqlite"/>
* `spatialite_2-4.spatialview.sqlite`
   * before
      * [the LAYERS_QUERY_EXTENT_VALID_V3 shows] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_VALID_V3)
         * `capoluoghi;Geometry;SpatialTable;ROWID;-1	1;2;32632;1;	8101;321594.141241,3944616.10818,1306506.89062,5215372.27174;2014-04-20T03:26:20.593Z`
            * as **valid** 
 
      * [the LAYERS_QUERY_EXTENT_INVALID_V3 shows] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#LAYERS_QUERY_EXTENT_INVALID_V3)       
         * `reg2008_s;Geometry;SpatialTable;ROWID;-1;6;2;32632;0; 20;313360.9997,3933878.6099,1312106.7174,5220491.2037;2014-04-20T03:46:04.459Z`
            * as **invalid** 
               * the `spatial_index_enabled` is `0`
                  * `DaoSpatialite.SpatialiteCreateSpatialIndex` will be called to correct this
         * there are 2 other tables, that don't show up at all
            * `com2008_s`
            * `prov2008_s`
               * the show up in the `geometry_columns`
                  * but **not** in the `layer_statistics`
                     * this not shown in `LAYERS_QUERY_EXTENT_INVALID_V3`
            * since the Database had no `VIRTUAL TABLE SpatialIndex`
               * so after the creation of the `VIRTUAL TABLE SpatialIndex`
                  * geopaparazzi preforms a `UpdateLayerStatistics()` for the whole Database
                     * afterwhich the 2 tables show up in `layer_statistics`
 
      * [the VIEWS_QUERY_EXTENT_VALID_V3 shows] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#VIEWS_QUERY_EXTENT_VALID_V3)  
         * `toscana_meridionale;Geometry;SpatialView;ROWID;-1;6;2;32632;1;	103;639238.00143146,4678579.50131822,771703.251431461,4862031.00131822;2014-04-20T04:53:08.190Z`     
            * as **valid**    

After `geopaparazzi runs 
* **LAYERS_QUERY_EXTENT_VALID_V3** and **VIEWS_QUERY_EXTENT_VALID_V3** shows the following:

```
capoluoghi;Geometry;SpatialTable;ROWID;-1;1;2;32632;1;8101;321594.141241,3944616.10818,1306506.89062,5215372.27174;2014-04-20T05:24:53.606Z
com2008_s;Geometry;SpatialTable;ROWID;-1;6;2;32632;1;8101;313361.00143146,3933878.50131822,1312106.75143146,5220491.25131822;2014-04-20T05:24:53.606Z
prov2008_s;Geometry;SpatialTable;ROWID;-1;6;2;32632;1;107;313360.9997,3933878.6099,1312106.7174,5220491.2037;2014-04-20T05:24:53.606Z
reg2008_s;Geometry;SpatialTable;ROWID;-1;6;2;32632;1;20;313360.9997,3933878.6099,1312106.7174,5220491.2037;2014-04-20T05:24:53.606Z
toscana_meridionale;Geometry;SpatialView;ROWID;-1;6;2;32632;1;103;639238.00143146,4678579.50131822,771703.251431461,4862031.00131822;2014-04-20T05:28:31.361Z
```

which is a **correct** result.

The **table** `prov2008_s` shows up in geopaparazzi as:

 ![table prov2008_s](images/geopaparazzi_testdb/20140419.spatialite_2-4.spatialview.prov2008_s.png)

The **view** `toscana_meridionale` shows up in geopaparazzi as:

 ![view toscana_meridionale](images/geopaparazzi_testdb/20140419.spatialite_2-4.spatialview.toscana_meridionale.png)


---

<a name="result_20131217.aurina.sqlite"/>
* `20131217.aurina.sqlite`
   * missing `layer_statistics` table
      * a `SELECT UpdateLayerStatistics()` must be executed for the whole Database
         * that will create the needed `layer_statistics` table
         * this will be done automaticly in `DaoSpatialite: getSpatialVectorMap_V3`
         * this will be permanent resolution of this problem

After `geopaparazzi runs 
* **LAYERS_QUERY_EXTENT_VALID_V3** shows the following:
```
topcloud;Geometry;SpatialTable;ROWID;-1;1;2;32632;1;3837;724768.03,5204934.98,725978.4,5206945.28;2014-04-20T05:52:17.399Z
topraster_gaussian;Geometry;SpatialTable;ROWID;-1;1;2;32632;1;2552;724770.25,5204938.0,725975.75,5206943.0;2014-04-20T05:52:17.399Z
topraster_triangular;Geometry;SpatialTable;ROWID;-1;1;2;32632;1;3111;724770.25,5204938.5,725975.75,5206943.0;2014-04-20T05:52:17.399Z
```

 ![tables topraster_gaussian and topraster_triangular](images/geopaparazzi_testdb/20140419.aurina.01.png)

---

<a name="result_Tim_Howard.ADK_TestDB.sqlite"/>
* `Tim_Howard.ADK_TestDB.sqlite`

      * a `SELECT RecoverSpatialIndex('table','geometry',0)` must be executed for each table/geometry field
         * which will check if a recovery is needed
            * if yes, a recovery will be done
      * a `SELECT UpdateLayerStatistics('table','geometry')` must be executed for each table/geometry field

 ![table AlpineSummitsToSample_2013_final](images/geopaparazzi_testdb/20140420.Tim_Howard.ADK_TestDB.01.png)

---
2014-04-18: Mark Johnson, Berlin Germany

---