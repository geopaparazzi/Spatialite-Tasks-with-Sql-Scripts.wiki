[<-- 'Index Page for RasterLite2'] (RasterLite2-Index)

[<-- 'Project 1811'] (Project-1811-Index)

[<-- 'Question of 2015-06-10 from gdal-dev'] (Project-1811-gdal_question)

[--> 'Question 03'] (#gdal_question)

[--> 'Result of gdal_translate'] (#gdal_translate_output)

[--> 'Result of gdalinfo'] (#gdalinfo_output)

[--> 'Output of gdal_translate shown in gimp'] (#gimp_output)

[--> 'Output of gdal_translate shown in QGIS'] (#qgis_output)

[--> 'Answer to question 3: Can I read a part of the GeoTIFF using GDALRasterIO and write as PNG
with the same transparency preserved.'] (Project-1811-gdal_question-03)

[<-- 'Answer to question 1: Can I create a transparent GeoTIFF like PNG with alpha channel ?'] (Project-1811-gdal_question-01)

[<-- 'Answer to question 2: Can I used gdal_rasterize to draw shape over the GeoTIFF with
transparency.'] (Project-1811-gdal_question-02)

[<-- 'Answer to question 1: Can I create a transparent GeoTIFF like PNG with alpha channel ?'] (Project-1811-gdal_question-01)

---

<a name="gdal_question"/>
`3. Can I read a part of the GeoTIFF using GDALRasterIO and write as PNG
with the same transparency preserved.`
* yes, you can use 
   * [['gdalwarp' | http://www.gdal.org/gdalwarp.html]] **or**
   * [['gdal_translate' | http://www.gdal.org/gdal_translate.html]] 
      * since I have never done this with `gdal_translate`, I will use this
        * also since no **warping** is being done
           * this should be considered as the **correct** tool

```
gdal_translate -of PNG -a_nodata 192 -projwin 24800 21300 25800 20700  ../sources/1811.Neuester_Grundriss_von_Berlin.5800.3068.tif 1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png
```

Parameters:
* `-of`
   * `PNG`
      * [['GDAL Raster Formats' | http://www.gdal.org/formats_list.html]]

* `-a_nodata`
   * `192`
      * read value from `gdalinfo`

* `--projwin` [ulx (**min_x**) uly (**max_y**) lrx (**max_x**) lry (**min_y**)]
   * `24800 21300 25800 20700`
      * `-te`, which is the same as a wms `BBOX`: [ulx (**min_x**) lry (**min_y**) lrx (**max_x**) uly (**max_y**)]
         * `24800,20700,25800,21300`
            * do not get confused (as I just did) at the different order

* `input-file`
* `output-file`

```
Input file size is 11767, 8826
Computed -srcwin 4811 3431 2104 1263 from projected window.
```

--
<a name="gdal_translate_output"/>
When completed, you should find 2 files:
* `1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png`
* `1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png.aux.xml`
   * which contains the georefenced information from the GeoTiff
```xml
<PAMDataset>
  <SRS>PROJCS["DHDN / Soldner Berlin",GEOGCS["DHDN",DATUM["Deutsches_Hauptdreiecksnetz",SPHEROID["Bessel 1841",6377397.155,299.1528128000033,AUTHORITY["EPSG","7004"]],TOWGS84[598.1,73.7,418.2,0.202,0.045,-2.455,6.7],AUTHORITY["EPSG","6314"]],PRIMEM["Greenwich",0],UNIT["degree",0.0174532925199433],AUTHORITY["EPSG","4314"]],PROJECTION["Cassini_Soldner"],PARAMETER["latitude_of_origin",52.41864827777778],PARAMETER["central_meridian",13.62720366666667],PARAMETER["false_easting",40000],PARAMETER["false_northing",10000],UNIT["metre",1,AUTHORITY["EPSG","9001"]],AUTHORITY["EPSG","3068"]]</SRS>
  <GeoTransform>  2.4799862323006946e+04,  4.7521175994232767e-01,  0.0000000000000000e+00,  2.1300115347890332e+04,  0.0000000000000000e+00, -4.7521295642288719e-01</GeoTransform>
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

---
<a name="gdalinfo_output"/>
Checking the result with [['gdalinfo' | http://www.gdal.org/gdalinfo.html]]
```bash
gdalinfo 1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png
```

will show the following:

```bash
Driver: PNG/Portable Network Graphics
Files: 1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png
       1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png.aux.xml
Size is 2104, 1263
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
Origin = (24799.862323006946099,21300.115347890332487)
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
Upper Left  (   24799.862,   21300.115) ( 13d24'11.69"E, 52d31'11.99"N)
Lower Left  (   24799.862,   20699.921) ( 13d24'11.79"E, 52d30'52.57"N)
Upper Right (   25799.708,   21300.115) ( 13d25' 4.72"E, 52d31'12.09"N)
Lower Right (   25799.708,   20699.921) ( 13d25' 4.82"E, 52d30'52.67"N)
Center      (   25299.785,   21000.018) ( 13d24'38.25"E, 52d31' 2.33"N)
Band 1 Block=2104x1 Type=Byte, ColorInterp=Red
  NoData Value=192
Band 2 Block=2104x1 Type=Byte, ColorInterp=Green
  NoData Value=192
Band 3 Block=2104x1 Type=Byte, ColorInterp=Blue
  NoData Value=192
```
Here you can see that the `NoData` value has been retained.

---
<a name="gimp_output"/>

When `1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png` is opened in `gimp`
* you can see the transparent portion in a gap of the image that remained while removing the folds in the original image

![Gimp : ](images/Project_1811/1811.Neuester_Grundriss_von_Berlin.5800.area_rote_rathausturm_panorama.png.gimp.png)
---
<a name="qgis_output"/>

When `1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png` is opened in `QGIS`
* a simple `Drag and Drop` can be done
* whereby the created file
   * `1811.Neuester_Grundriss_von_Berlin.5800.3068.area_rote_rathausturm_panorama.png.aux.xml`
      * must remain in the same directory as the png
* In QGIS, I use `170, 170, 127` (goldish) as the default background colour
   * since the default `white` of QGIS is, strangely enough, often used in images
      * as apposed to my `goldish` colour
* To insure that the position information is correct
   * I have activated street geometries
      * `green` from streets that existed in 1786
      * `red` from streets that existed in 1844
         * some streets have been added or extended

![QGIS : ](images/Project_1811/1811.Neuester_Grundriss_von_Berlin.5800.area_rote_rathausturm_panorama.png.qgis.png)


---

[<-- 'Answer to question 2: Can I used gdal_rasterize to draw shape over the GeoTIFF with
transparency.'] (Project-1811-gdal_question-02)

[<-- 'Answer to question 1: Can I create a transparent GeoTIFF like PNG with alpha channel ?'] (Project-1811-gdal_question-01)

[<-- 'Question of 2015-06-10 from gdal-dev'] (Project-1811-gdal_question)

---
2015-06-11: Mark Johnson, Berlin Germany

---