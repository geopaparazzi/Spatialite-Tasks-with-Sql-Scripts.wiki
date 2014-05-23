This is a collection of `GeoPackage` specific spatialite issues
* which will, very soon, be supported by `geopaparazzi`

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Themes'] (Home#themes) 

[--> 'List of Database-Designing'] (Database-Designing-Index#themes) 

[--> 'List of Geopaparazzi Specific Themes'] (Home#geopaparazzi-specific) 

[--> 'Index Page for SpatialView'] (SpatialView-Index)

[--> 'Index Page for RasterLite2'] (RasterLite2-Index)

--
from ' spatialite-users' forum: [[`GeoPackage (GPKG) support in 4.2.0`|https://groups.google.com/forum/#!topic/spatialite-users/D0MV4Z3k0-E]] 

---
<a name="commands"/>
* `Commands`:
   * ['CheckGeoPackageMetaData'] (CheckGeoPackageMetaData)
   * ['AutoGPKGStart / AutoGPKGStop'] (AutoGPKGStart-Stop)
   * ['GeomFromGPB / CastAutomagic'] (GeomFromGPB-CastAutomagic)
   * ['gpkgAddSpatialIndex'] (gpkgAddSpatialIndex)


<a name="GEOPACKAGE_QUERY"/>
* `Database reading with Geopaparazzi`:
   * [--> 'List of Geopaparazzi Specific GeoPackage Queries'] (GEOPACKAGE_QUERY_R10-geopaparazzi-specific) 


---
**Note**:
* **2014-05-23** (2 days after the release of the 'release candidate 1' of spatialite 4.2.0)
   * a `GeoPackage` cannot be used in `geopaparazzi`
      * due to a missing `SpatialIndex` that `geopaparazzi` relies on for rendering
      * the `VirtualGPKG wrapper`
         * offers a transparent use of spatialite specific Geometries for
            * `SELECT,UPDATE and DELETE` commands
         * but **not** the QUERY of the `GeoPackage`-SpatialIndex
            * this may change with time, but at the moment it is **not** possible 
   * I propose the following:
      * implementation of
         * ['AutoGPKGStart / AutoGPKGStop'] (AutoGPKGStart-Stop)
         * ['gpkgAddSpatialIndex'] (gpkgAddSpatialIndex)
            * in `DaoSpatialite` which would be used in
               * `DaoSpatialite.getGeoPackageMap_R10`
                  * which would return a result to `SpatialiteDatabaseHandler`
                     * conforming to a `SpatialVectorTable`
      * if agreed to:
         * I would implement this now and submit it as a part of the
            * branch `spatialite_views` pull request


---

2014-05-23: Mark Johnson, Berlin Germany

---