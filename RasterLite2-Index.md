This is a collection of `RasterLite2` specific spatialite issues
* which will, very soon, be supported by `geopaparazzi`

[--> 'List of Sql-Commands'](Home#commands) 

[--> 'List of Themes'](Home#themes) 

[--> 'List of Database-Designing'](Database-Designing-Index#themes) 

[--> 'List of Geopaparazzi Specific Themes'](Home#geopaparazzi-specific) 

[--> 'Index Page for SpatialView'](SpatialView-Index)

[--> 'Index Page for GeoPackage'](GeoPackage-Index)

---
<a name="projects"/>

* ['Project 1811: 1811.Neuester_Grundriss_von_Berlin '](Project-1811-Index)
* ['Project 1418SR Middle Earth Index '](Project-1418SR.Middle_Earth-Index)

---
<a name="commands"/>

* `Commands`: (Note 20150611: this is outdated due to changes in the api)
   * ['RL2_GetMapImage'](RL2_GetMapImage)
   * ['RL2_LoadRasterFromWMS'](RL2_LoadRasterFromWMS)

<a name="database_creation"/>

* `Database creation and filling with Sql-Scripts`:
   * with `SPATIALITE_SECURITY=relaxed` 
      * `linux Bash-Script`
         * ['Bash Script to call a Sql-Script'](RL2_SQL_SCRIPT_BASH)
      * `windows Command-Script`
         * ['possible Command Script to call a Sql-Script'](RL2_SQL_SCRIPT_WINDOWS)
            * **I have no idea if this is the correct way to do this**
      * `Sql-Scripts`
            * ['Sql-Script to load a Geo-Referenced Image [OUTDATED]'](RL2_SQL_SCRIPT_POSTGRENZEN)
      * `Database Designing`
         * ['Collection of "How To's"'](RL2_DATABASE_DESIGNING_INDEX)

<a name="database_test"/>

* `Rasterlite2 Database with SpatialViews`: 
   * ['1910.berlin_karten.db'](RL2_1910.berlin_karten.db)

---

* this is an image of a collection of historical Berlin Maps around 1910 with
   * District (Stadtteile) borders of 1912
      * thin red lines
   * District (Ortsteile) borders of 1920 after the founding of `Greater Berlin` 1920-10-01
      * thick red lines

 ![view segments_umgebung_1912,1920](images/20140421.SpatialViews.Berlin_1912_1920.png)

---

2015-07-28: Mark Johnson, Berlin Germany

---