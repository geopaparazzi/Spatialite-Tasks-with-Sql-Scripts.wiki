Checking for valid GeoPackage metadata

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for GeoPackage - Commands'] (GeoPackage-Index#commands)

---

Original Documentation [[`SQL functions implementing OGC GeoPackage compatibility`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-latest.html#p16gpkg]] 

   * CheckGeoPackageMetaData( void ) : Integer


---

* This function will inspect the DB layout checking if it corresponds to the GPKG own style
  * returns 1 if true

```sql
SELECT CheckGeoPackageMetaData();
```

* for Revision 10 GeoPackages
  * returns 1

* for Revision 9 GeoPackages
  * returns 0
     
---

2014-05-23: Mark Johnson, Berlin Germany

---