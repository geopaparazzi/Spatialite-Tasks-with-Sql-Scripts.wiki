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
    * read value from `gdalinfo`



---
2015-06-11: Mark Johnson, Berlin Germany

---