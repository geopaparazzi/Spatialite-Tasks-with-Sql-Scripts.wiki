Loading a RasterLite2 Image from a WMS-Server

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

---

Original Documentation [[`RasterLite2 SQL functions - reference list)`|https://www.gaia-gis.it/fossil/librasterlite2/wiki?name=sql_reference_list]] 
   * RL2_LoadRasterFromWMS ( coverageName String , sectionName String , getMapUrl String , boundingBox BLOB-Geometry , wmsVersion String , wmsLayerName String , wmsLayerStyle String , wmsImageFormat String , wmsPixelResolution Double ) : Integer

...

   * RL2_LoadRasterFromWMS ( coverageName String , sectionName String , getMapUrl String , boundingBox BLOB-Geometry , wmsVersion String , wmsLayerName String , wmsLayerStyle String , wmsImageFormat String , wmsHorzPixelResolution Double , wmsVertPixelResolution Double , opaque Integer , swapXY Integer , proxy String , transaction Integer ) : Integer

---

* Retrieve  the Raster-Image
  * from a `Wms-Server`

```sql
-- export "SPATIALITE_SECURITY=relaxed"
SELECT DateTime('now'),'Note the following must be done beforhand: export "SPATIALITE_SECURITY=relaxed"';
SELECT DateTime('now'),'sample: sqlite3 1890.berlin_stadt_postgrenzen.db < build_1890.berlin_stadt_postgrenzen_db.sql';

SELECT load_extension('/usr/local/lib/mod_rasterlite2');
SELECT load_extension('/usr/local/lib/mod_spatialite');
-- the following does not work for me
-- SELECT load_extension('mod_rasterlite2');
-- SELECT load_extension('mod_spatialite');
SELECT DateTime('now'),'command: InitSpatialMetadata(1)';
SELECT InitSpatialMetadata(1);
SELECT DateTime('now'),'Raster2 Version: ',RL2_Version(),
                       ' CPU Version: ',RL2_Target_CPU();
SELECT DateTime('now'),'command: CreateRasterCoveragesTable [raster_coverages]';
SELECT CreateRasterCoveragesTable();
----
SELECT DateTime('now'),'command: RL2_CreateCoverage : Castore - Carta Geometrica della Toscana';
SELECT RL2_CreateCoverage
(
  -- coverageName = Table-Name
 'toscana.1830',
 -- image sample-type
 'UINT8',
 -- image pixel-type
 'RGB',
 -- image Bands
 3,
 -- image compression-type
 'WEBP',
 -- jpeg quality (when jpeg is used)
 80,
 -- tile size x
 512,
 -- tile size y
 512,
 -- srid (here 'ETRS89 / UTM zone 32N')
 25832,
 -- image-resolution (meter per pixel)
 56.0);
--SELECT DateTime('now'),'command: RL2_CreateCoverage : Castore - Carta Geometrica della Toscana',
-- RL2_SetCoverageInfos
-- ( -- Note: this function has not yet been implemented [2014-05-12]
--  'toscana.1830',
--  -- title
--  'Castore - Carta Geometrica della Toscana',
--  -- abstract
-- 'Strato raster della Carta Geometrica della Toscana (G. Inghirami - 1830). 1:200000'
-- );
UPDATE raster_coverages
SET
 title='Castore - Carta Geometrica della Toscana',
 abstract='Strato raster della Carta Geometrica della Toscana (G. Inghirami - 1830). 1:200000'
WHERE coverage_name='toscana.1830';
--
SELECT DateTime('now'),'with WEBP compression [tif=271.0.MB, db=19.9 MB]';

SELECT RL2_LoadRasterFromWMS
(
  -- coverageName = Table-Name
 'toscana.1830', 
  -- sectionName
  --- A NULL sectionName always implies processing the whole Coverage
  '',
  -- getMapUrl 
  'http://www502.regione.toscana.it:80/wmsraster/com.rt.wms.RTmap/wms?map=wmscastore#r_toscan_cst_inghirami',
  -- boundingBox
  ---
  -- 776461−545379=231082 meters_x
  -- 4927940−4673150=254790 meters_y
  -- meters/ scale
  -- 1:200000 : 1cm = 2000 meters
  -- (231082/2000)=115.541 cm
  -- (254790/2000)=127.395 cm
  -- 115.541/0.028=4126.464285714 pixel
  -- 127.395/0.028=4549.821428571 pixel
  -- 231082÷4126.464285714=56
  -- 254790÷4549.821428571=56
  BuildMBR
  ( -- minx="545379" miny="4.67315e+06" maxx="776461" maxy="4.92794e+06"/>
   545379,4673150,776461,4927940,25832
  ),
  -- wmsVersion 
  '1.3.0',
  -- wmsLayerName
  'r_toscan_cst_inghirami',
  -- wmsLayerStyle
  'default',
  -- wmsImageFormat 
  'image/jpeg',
  -- wmsHorzPixelResolution
  56.0,
  -- wmsVertPixelResolution
  56.0
);
---
-- Importing: 1880.Berlin_Stadteilgrenzen.14500.3068.tif
-- ------------------
--     Image Size (pixels): 13183 x 10321
--                    SRID: 3068
--        LowerLeft Corner: X=18415.52 Y=17042.61
--       UpperRight Corner: X=30595.46 Y=26578.31
--        Pixel resolution: X=0.9239129822132337 Y=0.9239129822132337
-- 12:24:25-12:27:58 - 213 sec = 3 minutes 33 seconds
---

     
---

2014-05-11: Mark Johnson, Berlin Germany

---