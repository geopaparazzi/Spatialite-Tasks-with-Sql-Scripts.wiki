Loading a RasterLite2 Image from a WMS-Server

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

---

<a name="database_designing_index"/>
* `What does RasterLite2 offer`:
   * `Raster Coverages` 
   * `Vector Coverages` 
   * `Styling (SLD / SE (Version 1.1.0)` 
      * Older versions of SLD and SE are **not** supported
      * The QGIS SLD 1.1.0 **cannot** be used
         * QGIS create a SLD-Style for a specific Layer
            * the same Vector-Style, for different Layers, must be defined multiple times
      * RasterLite2 uses a **Collection** of Styles (Raster/Vector)
        * a specific Style is then **assigned** to a Raster/Vector Coverage
          * the Style is therefore created **once** and **used** multiple times
        * Raster / Vector-Styles
           * `Raster`
              * a specific Style to manipulate a Raster/Image
           * `Vector`
             * a specific Style to manipulate a Geometry
        * Single / Group-Styles
           * `Single`-Style (Raster/Vector)
              * is created to achieve **one** task
           * `Group`-Style (Raster/Vector)
              * is created to achieve **more** than **one** task
                 * is a **Collection** of `Single`-Styles
     
---

2015-07-28: Mark Johnson, Berlin Germany

---