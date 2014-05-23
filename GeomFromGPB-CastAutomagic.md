Reading a GeoPackage Geometry

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for GeoPackage - Commands'] (GeoPackage-Index#commands)

---

Original Documentation [[`SQL functions implementing OGC GeoPackage compatibility`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p16gpkg]] 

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

```sql
SELECT ST_Collect(GeomFromGPB(geometry)) FROM geonames;
SELECT ST_Collect(CastAutomagic(geometry)) FROM geonames;
SELECT ST_Collect(CastAutomagic(geometry)) FROM vgpkg_geonames;
```
* returns a spatialite Geometry
  * `MULTIPOINT` with 15721 POINTS (sz=330189)

```sql

```

* returns a spatialite Geometry
  * `MULTIPOINT` with 15721 POINTS

     
---

2014-05-23: Mark Johnson, Berlin Germany

---