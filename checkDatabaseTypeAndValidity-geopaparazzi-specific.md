[<-- 'List of Geopaparazzi Specific Themes'] (Home#geopaparazzi-specific) 

---

For the planned next release of `geopaparazzi` [2014-06-07]
* the method of how geometries are collected will be radically changed
* the spatialite driver will be updated from `3.0.1` to `4.2.0 RC1`
   * which will be updated to the final `4.2.0` when it released
* repair/correction of faulty tables will be attempted
   * which with the `3.0.1` was **not** possible

--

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

This should speed up the loading process in geopaparzzi enormously 

---

2014-06-07: Mark Johnson, Berlin Germany

---
