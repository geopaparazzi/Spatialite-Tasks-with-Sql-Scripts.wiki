[<-- 'List of Geopaparazzi Specific Themes'] (Home#geopaparazzi-specific) 

---

For the planned next release of `geopaparazzi` [2014-06-07]
* the method of how geometries are collected will be radically changed
* the spatialite driver will be updated from `3.0.1` to `4.2.0 RC1`
   * which will be updated to the final `4.2.0` when it released
* repair/correction of faulty tables will be attempted
   * which with the `3.0.1` was **not** possible

--
<a name="geometry_collection"/>

In previous versions, this was done for each geometry found
* checking the spatialite Database version 
   * which may had differed from the Database driver
* checking the bounds

This meant that there could have been up to 5 queries per geometry

Starting this the next version, where `SpatialViews` will also be supported
* there will 1 query for correct geometries per **Database**
   * [the query used for spatialite 4.0 Databases can be found here] (VECTOR_LAYERS_QUERYS-geopaparazzi-specific#valid-spatialite_40)

Yesterday [2014-06-06] sandro furieri  wrote:
```
... usually any sane minded Spatial DBMS is expected to
contain tenths if not hundredths of different tables, ...
```

This should speed up the loading process in `geopaparazzi` enormously 
* starting with Databases created with spatialite 4.0 upwards
   * the information will be contained in `Views`
      * these Views will be adapted as needed to reflect 
         * any internal changes in new versions of spatialite
* for pre 4.0 Database Versions
   * extra queries have be developed in `geopaparazzi`
      * that will return results in the present format supported by spatialite 

All code has now been removed for the extensive validity checks needed beforehand

`geopaparazzi` will be able to read and display
* versions `2.4.0` to the present version
   * including the geometries of  `.atlas` files
      * it will **not** display the `Rasterlite(1)` images

--
<a name="repair_corrections"/>
With the new android spatialite driver
* **PERMANENT** corrections/repair of faulty tables are now possible
   * missing `SpatialIndex`
   * missing `UpdateLayerStatistics`

For this a static variable has been introduced in `DaoSpatialite`
* `VECTOR_LAYERS_QUERY_MODE`

At the moment [2014-06-07]
* the default value is `3` : ON
   * `geopaparazzi` will always try to repair faulty tables

---

2014-06-07: Mark Johnson, Berlin Germany

---
