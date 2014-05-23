Creating / Destroying of a VirtualGPKG wrapper 

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for GeoPackage - Commands'] (GeoPackage-Index#commands)

---

Original Documentation [[`SQL functions implementing OGC GeoPackage compatibility`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p16gpkg]] 

   * AutoGPKGStart( void ) : Integer
   * AutoGPKGStop( void ) : Integer


---

* This function will inspect the DB layout, then automatically creating/refreshing a VirtualGPKG wrapper for each GPKG geometry table
  * returns **amount** of tables effected

```sql
SELECT AutoGPKGStart();
```

* for Revision 10 GeoPackages
  * returns 1

     
---

2014-05-23: Mark Johnson, Berlin Germany

---