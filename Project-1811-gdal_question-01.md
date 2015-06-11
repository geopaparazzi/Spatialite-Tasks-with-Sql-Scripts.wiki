[<-- 'Index Page for RasterLite2'] (RasterLite2-Index)

[<-- 'Project 1811'] (Project-1811-Index)

[<-- 'Question of 2015-06-10 from gdal-dev'] (Project-1811-gdal_question)

[--> 'Question 01'] (#gdal_question)

[--> 'Result of gdal_translate'] (#gdal_translate_output)

[--> 'Result of gdalinfo'] (#gdalinfo_output)

[--> 'Usage of cutline with of gdalwarp'] (#gdalwarp_output)

[--> 'Output of gdal_translate shown in gimp'] (#gimp_output)

[--> 'Output of gdal_translate shown in QGIS'] (#qgis_output)

[--> 'Answer to question 2: Can I used gdal_rasterize to draw shape over the GeoTIFF with
transparency'] (Project-1811-gdal_question-02)

[--> 'Answer to question 3: Can I read a part of the GeoTIFF using GDALRasterIO and write as PNG
with the same transparency preserved.'] (Project-1811-gdal_question-03)

---
<a name="gdal_question"/>
`1. Can I create a transparent GeoTIFF like PNG with alpha channel ?`
* yes, for this you can use [['gdal_translate' | http://www.gdal.org/gdal_translate.html]]

```
gdal_translate -of PNG -a_nodata 192 ../sources/1811.Neuester_Grundriss_von_Berlin.5800.3068.tif 1811.Neuester_Grundriss_von_Berlin.5800.3068.png
```

Parameters:
* `-of`
   * `PNG`
      * [['GDAL Raster Formats' | http://www.gdal.org/formats_list.html]]

* `-a_nodata`
   * `192`
      * read value from `gdalinfo`

* `input-file`
* `output-file`

--
<a name="gdal_translate_output"/>
When completed, you should find 2 files:
* `1811.Neuester_Grundriss_von_Berlin.5800.3068.png`
* `1811.Neuester_Grundriss_von_Berlin.5800.3068.png.aux.xml`
   * which contains the georefenced information from the GeoTiff
```xml
<PAMDataset>
  <SRS>PROJCS["DHDN / Soldner Berlin",GEOGCS["DHDN",DATUM["Deutsches_Hauptdreiecksnetz",SPHEROID["Bessel 1841",6377397.155,299.1528128000033,AUTHORITY["EPSG","7004"]],TOWGS84[598.1,73.7,418.2,0.202,0.045,-2.455,6.7],AUTHORITY["EPSG","6314"]],PRIMEM["Greenwich",0],UNIT["degree",0.0174532925199433],AUTHORITY["EPSG","4314"]],PROJECTION["Cassini_Soldner"],PARAMETER["latitude_of_origin",52.41864827777778],PARAMETER["central_meridian",13.62720366666667],PARAMETER["false_easting",40000],PARAMETER["false_northing",10000],UNIT["metre",1,AUTHORITY["EPSG","9001"]],AUTHORITY["EPSG","3068"]]</SRS>
  <GeoTransform>  2.2513618545924408e+04,  4.7521175994232767e-01,  0.0000000000000000e+00,  2.2930571001377259e+04,  0.0000000000000000e+00, -4.7521295642288719e-01</GeoTransform>
  <Metadata>
    <MDI key="AREA_OR_POINT">Area</MDI>
    <MDI key="TIFFTAG_ARTIST">mj10777.de.eu</MDI>
    <MDI key="TIFFTAG_DATETIME">1811</MDI>
    <MDI key="TIFFTAG_DOCUMENTNAME">1811 Grundriss von Berlin mit Stadtbezirke - 1:5800</MDI>
    <MDI key="TIFFTAG_IMAGEDESCRIPTION">Grundriss von Berlin / von neuem aufgenommen und mit Genehmigung der Königl. Academie der Wissenschaften hrsg. von J. C. Selter. Gestochen von C. Mare, 1811</MDI>
    <MDI key="TIFFTAG_SOFTWARE">srid=3068;bbox=bbox=22513,18601,28105,22930;scale=1:5800;area=5592x4194=23452848</MDI>
  </Metadata>
  <Metadata domain="IMAGE_STRUCTURE">
    <MDI key="INTERLEAVE">PIXEL</MDI>
  </Metadata>
</PAMDataset>
```
**Question**: why is there no `Nodata Value` ?

---
<a name="gdalinfo_output"/>
Checking the result with [['gdalinfo' | http://www.gdal.org/gdalinfo.html]]
```bash
gdalinfo 1811.Neuester_Grundriss_von_Berlin.5800.3068.png
```

will show the following:

```bash
Driver: PNG/Portable Network Graphics
Files: 1811.Neuester_Grundriss_von_Berlin.5800.3068.png
       1811.Neuester_Grundriss_von_Berlin.5800.3068.png.aux.xml
Size is 11767, 8826
Coordinate System is:
PROJCS["DHDN / Soldner Berlin",
    GEOGCS["DHDN",
        DATUM["Deutsches_Hauptdreiecksnetz",
            SPHEROID["Bessel 1841",6377397.155,299.1528128000033,
                AUTHORITY["EPSG","7004"]],
            TOWGS84[598.1,73.7,418.2,0.202,0.045,-2.455,6.7],
            AUTHORITY["EPSG","6314"]],
        PRIMEM["Greenwich",0],
        UNIT["degree",0.0174532925199433],
        AUTHORITY["EPSG","4314"]],
    PROJECTION["Cassini_Soldner"],
    PARAMETER["latitude_of_origin",52.41864827777778],
    PARAMETER["central_meridian",13.62720366666667],
    PARAMETER["false_easting",40000],
    PARAMETER["false_northing",10000],
    UNIT["metre",1,
        AUTHORITY["EPSG","9001"]],
    AUTHORITY["EPSG","3068"]]
Origin = (22513.618545924407954,22930.571001377258654)
Pixel Size = (0.475211759942328,-0.475212956422887)
Metadata:
  AREA_OR_POINT=Area
  NODATA_VALUES=192 192 192
  TIFFTAG_ARTIST=mj10777.de.eu
  TIFFTAG_DATETIME=1811
  TIFFTAG_DOCUMENTNAME=1811 Grundriss von Berlin mit Stadtbezirke - 1:5800
  TIFFTAG_IMAGEDESCRIPTION=Grundriss von Berlin / von neuem aufgenommen und mit Genehmigung der Königl. Academie der Wissenschaften hrsg. von J. C. Selter. Gestochen von C. Mare, 1811
  TIFFTAG_SOFTWARE=srid=3068;bbox=bbox=22513,18601,28105,22930;scale=1:5800;area=5592x4194=23452848
Image Structure Metadata:
  INTERLEAVE=PIXEL
Corner Coordinates:
Upper Left  (   22513.619,   22930.571) ( 13d22'10.12"E, 52d32' 4.50"N)
Lower Left  (   22513.619,   18736.341) ( 13d22'10.91"E, 52d29'48.80"N)
Upper Right (   28105.435,   22930.571) ( 13d27' 6.81"E, 52d32' 5.04"N)
Lower Right (   28105.435,   18736.341) ( 13d27' 7.35"E, 52d29'49.34"N)
Center      (   25309.527,   20833.456) ( 13d24'38.80"E, 52d30'56.94"N)
Band 1 Block=11767x1 Type=Byte, ColorInterp=Red
  NoData Value=192
Band 2 Block=11767x1 Type=Byte, ColorInterp=Green
  NoData Value=192
Band 3 Block=11767x1 Type=Byte, ColorInterp=Blue
  NoData Value=192
```

---
<a name="gdalwarp_output"/>
When creating the geo-referenced image with [['gdalwarp' | http://www.gdal.org/gdalwarp.html]]
* the outer portion of the map was cut out
   * the cut out portion, still remain in the image
      * will have the NoData value of `192`

```bash
# Creating output file that is 11767P x 8826L.
gdalwarp -s_srs epsg:3068 -t_srs epsg:3068 \
-crop_to_cutline -cutline qgis/berlin_segments_qgis.db \
-csql "SELECT soldner_polygon FROM berlin_polygons_create WHERE (name = '1811.Neuester_Grundriss_von_Berlin');" \
-r lanczos  -co COMPRESS=DEFLATE -co PREDICTOR=2 -co ZLEVEL=9  -co BIGTIFF=IF_SAFER \
-srcnodata 192 -dstnodata 192 \
-to 'TIFFTAG_DATETIME=1811' \
-to 'TIFFTAG_IMAGEDESCRIPTION=Grundriss von Berlin / von neuem aufgenommen und mit Genehmigung der Königl. Academie der Wissenschaften hrsg. von J. C. Selter. Gestochen von C. Mare, 1811' \
-to 'TIFFTAG_DOCUMENTNAME=1811 Grundriss von Berlin mit Stadtbezirke - 1:5800' \
-to 'TIFFTAG_ARTIST=mj10777.de.eu' \
-to 'TIFFTAG_SOFTWARE=srid=3068;bbox=bbox=22513,18601,28105,22930;scale=1:5800;area=5592x4194=23452848' \
-to 'TIFFTAG_COPYRIGHT=http://tools.wmflabs.org/zoomviewer/index.php 
```

---
<a name="gimp_output"/>

When `1811.Neuester_Grundriss_von_Berlin.5800.3068.png` is opened in `gimp`
* you can see the transparent portion in the top/left portion of the image

![Gimp : ](images/Project_1811/1811.Neuester_Grundriss_von_Berlin.5800.png.gimp.png)

---
<a name="qgis_output"/>

When `1811.Neuester_Grundriss_von_Berlin.5800.3068.png` is opened in `QGIS`
* a simple `Drag and Drop` can be done
* whereby the created file
   * `1811.Neuester_Grundriss_von_Berlin.5800.3068.png.aux.xml`
      * must remain in the same directory as the png
* In QGIS, I use `170, 170, 127` (goldish) as the default background colour
   * since the default `white` of QGIS is, strangely enough, often used in images
      * as apposed to my `goldish` colour
* To insure that the position information is correct
   * I have activated street geometries
      * `green` from streets that existed in 1786
      * `red` from streets that existed in 1844
         * some streets have been added or extended

![QGIS : ](images/Project_1811/1811.Neuester_Grundriss_von_Berlin.5800.png.qgis.png)

---

[--> 'Answer to question 2: Can I used gdal_rasterize to draw shape over the GeoTIFF with
transparency'] (Project-1811-gdal_question-02)

[--> 'Answer to question 3: Can I read a part of the GeoTIFF using GDALRasterIO and write as PNG
with the same transparency preserved.'] (Project-1811-gdal_question-03)

[<-- 'Question of 2015-06-10 from gdal-dev'] (Project-1811-gdal_question)
---
2015-06-11: Mark Johnson, Berlin Germany

---