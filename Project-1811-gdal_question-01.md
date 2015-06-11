[<-- 'Index Page for RasterLite2'] (RasterLite2-Index)

[<-- 'Project 1811'] (Project-1811-Index)

[<-- 'Question of 2015-06-10 from gdal-dev'] (Project-1811-gdal_question)

---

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

---

---
2015-06-11: Mark Johnson, Berlin Germany

---