What is a `SpatialView` and what is **not**

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Themes'] (Home#themes) 

[--> 'List of SpatialView Themes'] (SpatialView-Index) 

[--> 'List of Database-Designing'] (Database-Designing-Index) 

[--> 'List of Geopaparazzi Specific Themes'] (Home#geopaparazzi-specific) 

---

Original Documentation [[`spatialite - Spatial Views - recipe #20 - 2011 January 28`|http://www.gaia-gis.it/gaia-sins/spatialite-cookbook/html/sp-view.html]] 
   * using `spatialite_gui` to create and displaying samples of results in qgis 

Original Documentation [[`spatialite - switching-to-4.0`|https://www.gaia-gis.it/fossil/libspatialite/wiki?name=switching-to-4.0]] 
   * Changes affecting the "views_geometry_columns" Metadata table
      * `read_only` support for Updatable Views
         * possible values:
            * `0` : view is writable
               * precondition for this is that `triggers` have been created
                  * otherwise you will receive a sqlite error:
                      * `cannot modify view_xxx because it is a view`
               * this is done automatically in `spatialite_gui`
                  * when using the `Query/View Composer` 
            * `1` : view is read only

Original Documentation [[`spatialite - writable-view`|https://www.gaia-gis.it/fossil/libspatialite/wiki?name=writable-view]] 
   * `Generating a sample dataset`
      * [`here an explanation how the same task can be done with a sql-script`] (Updatable_Views) 

---

TODO: what it is not.

---
2014-04-24: Mark Johnson, Berlin Germany

---