Builds an RTree Spatial Index on a geometry column, creating any required trigger required in order to enforce full data coherency between the main table and Spatial Index

[--> 'List of Sql-Commands'] (Home#commands) 

---

Original Documentation [[`SQL functions for Spatial-MetaData and Spatial-Index handling`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p16]] 
   * CreateSpatialIndex( table String , column String ) : Integer
      * a return value of 1 for TRUE or 0 for FALSE
         * -1 will be returned if any physical column named "rowid" (caseless) 
            * (is) shadowing the real ROWID is (has been) detected.

```sql
SELECT CreateSpatialIndex('vgpkg_geonames','geometry');
```

---

2014-05-23: Mark Johnson, Berlin Germany

---