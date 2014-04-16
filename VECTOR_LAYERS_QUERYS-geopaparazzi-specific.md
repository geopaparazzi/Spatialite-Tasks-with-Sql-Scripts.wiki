This is a collection of `geopaparazzi` specific sql-querys used to determine
* if this a valid spatial database

---
Note: when `view` : **only** spatial-views are meant by this
* non-spatial-views are not supported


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

* for pre-spatialite 4.0 Databases
   * for spatialite 2.4 until 3.1.0
      * `tables` and `views` must be handled separately 
         * thus different query’s must be used

---
* for spatialite 4.0 with a `valid vector_layers_statistics` view

   * VECTOR_LAYERS_QUERY_EXTENT_VALID_V4
```sql
SELECT  
 vector_layers_statistics.table_name||';'|| vector_layers_statistics.geometry_column||';'|| vector_layers_statistics.layer_type||';ROWID;-1' AS vector_key,
 vector_layers.geometry_type||';'|| vector_layers.coord_dimension||';'|| vector_layers.srid||';'|| vector_layers.spatial_index_enabled||';' AS vector_data,
 vector_layers_statistics.row_count||';'|| vector_layers_statistics.extent_min_x||','|| vector_layers_statistics.extent_min_y||','||
 vector_layers_statistics.extent_max_x||','|| vector_layers_statistics.extent_max_y||';'|| vector_layers_statistics.last_verified AS vector_extent 
FROM  
 vector_layers_statistics INNER JOIN vector_layers ON 
  vector_layers_statistics.table_name =  vector_layers.table_name AND vector_layers_statistics.geometry_column =  vector_layers.geometry_column 
WHERE 
 (vector_layers_statistics.row_count IS NOT NULL) AND 
 (vector_layers_statistics.row_count > 0) AND 
 (vector_layers_statistics.extent_min_x IS NOT NULL) AND 
 (vector_layers_statistics.extent_min_y IS NOT NULL) AND 
 (vector_layers_statistics.extent_max_x IS NOT NULL) AND 
 (vector_layers_statistics.extent_max_y IS NOT NULL) 
ORDER BY  
 vector_layers_statistics.layer_type DESC, 
 vector_layers_statistics.table_name ASC, 
 vector_layers_statistics.geometry_column ASC;
```

---
* for spatialite 4.0 with non-working `vector_layers_statistics`

---
* for pre-spatialite 4.0 Databases `tables`

---
* for pre-spatialite 4.0 Databases `views`

---
---

2014-04-16: Mark Johnson, Berlin Germany

---