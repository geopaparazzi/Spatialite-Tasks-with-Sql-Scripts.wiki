Calling a Sql-Script
* setting `SPATIALITE_SECURITY=relaxed` properly

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

[<-- 'Index Page for RasterLite2 - Database Creation'] (RasterLite2-Index#database_creation)

---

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
-- rl2tool CREATE -db berlin_stadtteilgrenzen.1880.db -cov berlin_stadtteilgrenzen.1880 -smp UINT8 -pxl RGB -cpr JPEG -srid 3068 -res 0.923912982213234
-- rl2tool IMPORT -db berlin_stadtteilgrenzen.1880.db -cov berlin_stadtteilgrenzen.1880 -src 1880.Berlin_Stadteilgrenzen.14500.3068.tif -pyr
-- tiffinfo 1880.Berlin_Stadteilgrenzen.14500.3068.tif
-- listgeo 1880.Berlin_Stadteilgrenzen.14500.3068.tif
-- gdalinfo 1880.Berlin_Stadteilgrenzen.14500.3068.tif
----
SELECT DateTime('now'),'command: RL2_CreateCoverage : berlin_stadtteilgrenzen.1880';
SELECT RL2_CreateCoverage
(
 -- coverageName = Table-Name
 'berlin_stadtteilgrenzen.1880',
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
 -- srid (here 'Soldner Berlin')
 3068,
 -- image-resolution
 0.923912982213234);
----
-- rl2tool CREATE -db berlin_postgrenzen.1890.db -cov berlin_postgrenzen.1890 -smp UINT8 -pxl RGB -cpr JPEG -srid 3068 -res 1.130086238622524
-- rl2tool IMPORT -db berlin_postgrenzen.1890.db -cov berlin_postgrenzen.1890 -src 1890.Berlin_Postbezirksgrenzen.17777.3068.tif -pyr
-- tiffinfo 1890.Berlin_Postbezirksgrenzen.17777.3068.tif
-- listgeo 1890.Berlin_Postbezirksgrenzen.17777.3068.tif
-- gdalinfo 1890.Berlin_Postbezirksgrenzen.17777.3068.tif
SELECT DateTime('now'),'command: RL2_CreateCoverage : berlin_postgrenzen.1890';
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
 1.130086238622524);
--SELECT DateTime('now'),'command: RL2_CreateCoverage : berlin_stadtteilgrenzen.1880 Infos',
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
UPDATE raster_coverages
SET
 title='Berlin Straube Postgrenzen',
 abstract='1890 - 1:17777'
WHERE coverage_name='berlin_postgrenzen.1890';
SELECT DateTime('now'),'command: RL2_LoadRaster : berlin_stadtteilgrenzen.1880 : 1880.Berlin_Stadteilgrenzen.14500.3068.tif [400 dpi - tif=271.0.MB]';
SELECT DateTime('now'),'with WEBP compression [tif=271.0.MB, db=19.9 MB]';
SELECT RL2_LoadRaster
(
  -- coverageName = Table-Name
 'berlin_stadtteilgrenzen.1880', 
  -- image input-file
 '1880.Berlin_Stadteilgrenzen.14500.3068.tif'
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
SELECT DateTime('now'),'command: RL2_LoadRaster : berlin_postgrenzen.1890 : 1890.Berlin_Postbezirksgrenzen.17777.3068.tif [300 dpi - tif=140.4.MB]';
SELECT DateTime('now'),'with WEBP compression [tif=140.4.MB, db=??.? MB]';
SELECT RL2_LoadRaster
(
  -- coverageName = Table-Name
 'berlin_postgrenzen.1890',
  -- image input-file 
 '1890.Berlin_Postbezirksgrenzen.17777.3068.tif'
);
---
-- Importing: 1890.Berlin_Postbezirksgrenzen.17777.3068.tif
-- ------------------
--     Image Size (pixels): 10607 x 8292
--                    SRID: 3068
--        LowerLeft Corner: X=17903.04 Y=17211.53
--       UpperRight Corner: X=29889.86 Y=26582.21
--        Pixel resolution: X=1.130086238622524 Y=1.130086238622524
-- 12:27:58-12:29:51 113 seconds - 1 minute 53 seconds
---
SELECT DateTime('now'),'with WEBP compression [both tiff files= 411.7 MB = final db=28.7 MB - without geometries ; 48.4 with geometries]';
SELECT DateTime('now'),'build_1890.berlin_stadt_postgrenzen_db [finished] [Habe fertig!]';
--
SELECT DateTime('now'),'command: RL2_CreateCoverage : RASTER_COVERAGES_QUERY_EXTENT_INVALID';
SELECT RL2_CreateCoverage
( -- DO NOT DO THIS
 'raster_coverages_query_extent_invalid',
 'UINT8','RGB',3,'WEBP',80,512,512,3068,1.130086238622524
);
UPDATE raster_coverages
SET
 title='empty raster_coverages table entry',
 abstract='to test for invalid raster_coverages table entry '
WHERE coverage_name='raster_coverages_query_extent_invalid';
--
```

---

2014-05-12: Mark Johnson, Berlin Germany

---

