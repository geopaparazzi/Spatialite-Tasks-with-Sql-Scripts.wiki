Analyzing a `Shape` File
* this sample will be used for the explanation on how to:
* You can download the created Shape file used in this page from here:
   * [[`20140722.berlin_plz_segments.zip` - 24.4 kB |https://raw.github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/master/Shapefiles_import/20140722.berlin_plz_segments.zip ]]
      * `wget https://raw.github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/master/Shapefiles_import/20140722.berlin_plz_segments.zip`

[<-- 'Index Page for Importing Shapefiles'] (Importing-Shapefiles-Index) 

['<--> creating a Shapefile from spatialite database from using QGIS'] (QGIS-berlin-plz-segments)

---
As we all know, all rods leads toward Rome
* the question is only which should be taken in this case:
   * `ogrinfo`
      * a `gdal` tool for Vector Formats (`gdalinfo` being only for Rasters)
   * `QGIS`
      * where the Shapefile can be loaded
   * `spatialite_gui`
      * with use of `virtualshape`

---

`ogrinfo`
* the following command will list the first record
   * including the `geometry` as `WKT` (Well Know Text)

```sh
ogrinfo -al -where 'fid in(1)'  berlin_plz_segments/berlin_plz_segments.shp

INFO: Open of `berlin_plz_segments/berlin_plz_segments.shp'
      using driver `ESRI Shapefile' successful.

Layer name: berlin_plz_segments
Geometry: Line String
Feature Count: 1
Extent: (18405.673758, 16709.072001) - (30386.451847, 26751.219329)
Layer SRS WKT:
PROJCS["DHDN_Soldner_Berlin",
    GEOGCS["GCS_DHDN",
        DATUM["Deutsches_Hauptdreiecksnetz",
            SPHEROID["Bessel_1841",6377397.155,299.1528128]],
        PRIMEM["Greenwich",0],
        UNIT["Degree",0.017453292519943295]],
    PROJECTION["Cassini_Soldner"],
    PARAMETER["latitude_of_origin",52.41864827777778],
    PARAMETER["central_meridian",13.62720366666667],
    PARAMETER["false_easting",40000],
    PARAMETER["false_northing",10000],
    UNIT["Meter",1],
    PARAMETER["scale_factor",1.0]]
name: String (254.0)
notes: String (254.0)
admin_leve: String (254.0)
belongs_to: String (254.0)
belongs__1: String (254.0)
valid_sinc: Date (10.0)
valid_unti: Date (10.0)
OGRFeature(berlin_plz_segments):1
  name (String) = C,W
  notes (String) = (null)
  admin_leve (String) = 3
  belongs_to (String) = 1101780000
  belongs__1 (String) = 1101200000
  valid_sinc (Date) = 1862/05/15
  valid_unti (Date) = 1873/07/24
  LINESTRING ( ... removed very long string ....)
```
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
            * that is why column names are always being 'raped' when exported to a shapefile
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

* Select `berlin_plz_segments` : right-Mouse: select `Save AS` 
 ![QGIS Save AS ](images/Shapefiles_import/20140722.qgis_save_as.png)

A QGIS-Dialog will show up:
 ![QGIS Save AS Shape](images/Shapefiles_import/20140722.qgis_save_as_shp.png)

You must set:
* 'Format' to `ESRI Shapefile`
* 'Save as' the directory/filename (**without** `.shp`)
   * here `berlin_plz_segments/berlin_plz_segments`

After pressing `OK` you should have in the directory `berlin_plz_segments` 
* 5 files starting with `berlin_plz`

---
You can download the created Shape file here:
   * [[`20140722.berlin_plz_segments.zip` - 24.4 kB |https://github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/Shapefiles_import/20140722.berlin_plz_segments.zip ]]

---

[--> 'Analyzing Exported Shapefile'] (Analyzing-Exported-Shapefile) 

---
2014-07-22: Mark Johnson, Berlin Germany

---