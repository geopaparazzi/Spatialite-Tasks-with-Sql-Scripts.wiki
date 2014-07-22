exporting a geometry set to a `Shape` File `QGIS`
* this sample will be used for the explanation on how to:
   * import a Shapefile to spatialite for use with `geopaparazzi`

[<-- 'Index Page for Importing Shapefiles'] (Importing-Shapefiles-Index) 

[--> 'Analyzing Exported Shapefile'] (Analyzing-Exported-Shapefile) 

---
`QGIS` project used here:
* this image shows:
   * area of Berlin around 1910
   * red lines: political borders (Stadtteile) of 1912
   * blue lines: postal borders (Himmelsrichtungen) as of 1862-05-15
      * blue `Posthorns` : Post offices as of 1873

In this sample we will be using the `postal borders` of 1862-05-15
* called `berlin_plz_segments`
   * these are `LINESTRING`s
      * that will be used to create a `POLYGON` of each area
         * `C`  Central
         * `N`  North
         * `NW` North-West
         * `NO` North-East
         * `S`  South
         * `SW` South-West
         * `SO` South-East

 ![Postal code Project shown in QGIS](images/Shapefiles_import/20140722.berlin_post_areas.png)

--
The Spatialite `SpatialTable` used here is called:
* `berlin_plz_segments` 
   * and in `spatialite_gui` looks like this:
 ![SpatialTable berlin_plz_segments](images/Shapefiles_import/20140722.berlin_plz_segments.png)

---

Exporting `berlin_plz_segments` to a Shape-File with QGIS

**Note:**
* since `Shape-Files` are a combination of multiple files:
   * `.dbf`
      * stores the Data in a `DBASE` Database
         * `DBASE` only supports field/column names up to `8` Characters
            * that is why column names are always being 'raped' when exported to a Shapefile
   * `.prj`
      * stores the Projection Data
   * `.shp`
      * stores the `geometries`
   * `.shx`
      * index file of `.shp`
   * `.qpj`
      * this is a QGIS version of the Projection Data
         * **Note**:  not all shape file will have this
* It would be wise to create an extra directory to store the Shapefile
   * `berlin_plz_segments` 

--

In `QGIS` select the desired `SpatialTable` to export:

* Select `berlin_plz_segments` : right-Mouse: select `Save AS` 

 ![QGIS Save AS ](images/Shapefiles_import/20140722.qgis_save_as.png)

A QGIS-Dialog will show up:

 ![QGIS Save AS Shape](images/Shapefiles_import/20140722.qgis_save_as_shp.png)

You must set:
* 'Format' to `ESRI Shapefile`
* 'Save as' the directory/filename (**without** `.shp`)
   * here `berlin_plz_segments/berlin_plz_segments`

After pressing `OK` you should have in the directory `berlin_plz_segments` 
* 5 files starting with `berlin_plz_segments`

---
You can download the created Shape file here:
   * [[`20140722.berlin_plz_segments.zip` - 24.4 kB |https://raw.github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/master/Shapefiles_import/20140722.berlin_plz_segments.zip ]]
      * `wget https://raw.github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/master/Shapefiles_import/20140722.berlin_plz_segments.zip`

This shapfile-sample will be used on the other pages

---

[--> 'Analyzing Exported Shapefile'] (Analyzing-Exported-Shapefile) 

[<-- 'Index Page for Importing Shapefiles'] (Importing-Shapefiles-Index) 

---
2014-07-22: Mark Johnson, Berlin Germany

---