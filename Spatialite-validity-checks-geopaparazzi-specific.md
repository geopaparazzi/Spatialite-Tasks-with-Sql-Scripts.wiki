The intention of the Page to to explain the methods / reasons 
* for a valid geometry to be shown
* for a invalid geometry not to be shown
* what types of repairs (where practical) will be done
   * what these condition must be fulfilled
* the different ways that it will handle
   * pre-spatialite 4.*
   * spatialite starting with 4.0

---
* `SpatialiteDatabaseHandler`
   * is the container for a spatialite, but also for a mbtiles, Database
   * during construction it will call 
      * `DaoSpatialite.checkDatabaseTypeAndValidity`
         * the Database connection will be given **and*
         * 2 `HashMap<String,String>` to store the results
            * `spatialVectorMap`
               * will contain all information about all the **valid** geometries of this Database
                  * each entry can be used to create a `SpatialVectorTable`
                     * a long term goal should be, to change that constructor to receive a
                        * `Map.Entry<String, String> vector_entry` 
                           * where the needed parsing can be done
            * `spatialVectorMapErrors`
               * will contain all information about all the **invalid** geometries of this Database
                  * this could be used to inform users about geometries that have failed

---
* `DaoSpatialite.checkDatabaseTypeAndValidity`

---
2014-04-17: Mark Johnson, Berlin Germany

---