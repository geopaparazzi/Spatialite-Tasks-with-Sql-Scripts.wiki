Reading a GeoPackage Geometry

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for GeoPackage - Commands'] (GeoPackage-Index#commands)

---

Original Documentation [[`SQL functions implementing OGC GeoPackage compatibility`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-latest.html#p16gpkg]] 

   * GeomFromGPB( geom GPKG Blob Geometry ) : BLOB encoded geometry
      * This function will convert a GeoPackage format geometry blob into a SpatiaLite geometry blob.
   * CastAutomagic( geom Blob ) : BLOB encoded geometry
      * This function will indifferently accept on input:
         * a SpatiaLite own BLOB Geometry
         * a GPKG own BLOB Geometry
            * then returning a SpatiaLite own BLOB geometry.

---

* sample `20140101.world_Haiti.gpkg`
  * a valid R10 GeoPackage 
     * ['CheckGeoPackageMetaData'] (CheckGeoPackageMetaData) returns `1`
        * 1 `features` [**Geometry**] table called `geonames`
     * ['AutoGPKGStart'] (AutoGPKGStart-Stop) returns `1`
        * `1` new table called `vgpkg_geonames` now exists

```sql
SELECT ST_Collect(GeomFromGPB(geometry)) FROM geonames;
SELECT ST_Collect(CastAutomagic(geometry)) FROM geonames;
SELECT ST_Collect(CastAutomagic(geometry)) FROM vgpkg_geonames;
SELECT ST_Collect(geometry) FROM vgpkg_geonames;
```
* all 4 commands return the same spatialite Geometry result
  * `MULTIPOINT` with 15721 POINTS (sz=330189)

 ![spatialite-gui CastAutomagic_Haiti](images/GeoPackage/20140523.CastAutomagic_Haiti.png)

     
---

2014-05-23: Mark Johnson, Berlin Germany

---