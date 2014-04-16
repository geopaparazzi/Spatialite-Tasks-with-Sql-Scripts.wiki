This is a collection of `geopaparazzi` specific sql-querys used to determine
* if this a valid spatial database

---

There a 3 categories:

* return only `valid` results
   * if ***invalid*** an empty result will be returned
* return only `invalid` results
   * if ***valid*** an empty result will be returned
* return `minimal` results
   * if ***valid*** or ***invalid*** the same results will be returned

---

There are 3 Database types to support:
* for spatialite 4.0 with a `valid vector_layers_statistics` view
   * not all of which have a `layers_statistics` table
      * mostly original 3.1.0 databases still have this table
      * 4.1.0 databases do ***not*** have this table anymore

* for spatialite 4.0 with non-working `vector_layers_statistics`
   *  but still has a valid `layers_statistics` table
      * mostly original 3.1.0 databases 
         * where `UpdateLayerStatistics` has ***not*** been called for each table
            * this is a situation that ***can be permanently*** resolved by geopaparazzi
               * `SELECT UpdateLayerStatistics('table_name','geometry_name');`
                  * returns 1 and `valid vector_layers_statistics` has a valid entry

---
2014-04-16: Mark Johnson, Berlin Germany

---