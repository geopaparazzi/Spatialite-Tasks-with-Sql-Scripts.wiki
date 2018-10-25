[<-- 'Index Page for RasterLite2'](RasterLite2-Index)

[<-- 'Project 1418SR.Middle_Earth'](Project-1418SR.Middle_Earth-Index)

[--> 'Source: Map of Middle Earth from Lord of the Rings'](#donsmap_source)

[--> 'Source: Blog Reference'](#stackexchange_source)

[--> 'Description: '](#image_description)

[--> 'GeoTiff to be used in tutorial '](#download_geotiff)

[--> 'Spatialite-Database to be used in tutorial'](#download_database)

[--> 'A (hopefully correct) Copyright notice'](#copyright_notice)


---

There are 2 sources for this image

<a name="donsmap_source"/>

* [Map of Middle Earth from Lord of the Rings'](https://www.donsmaps.com/middleearthmap.html)
   * ['Download Image (3200x1600) as jpg (1.4 MB)'](https://www.donsmaps.com/images29/middleearthlargelargerstill.jpg)


<a name="stackexchange_source"/>

* ['scifi.stackexchange.com: Why did the Fellowship not choose to pass the Misty Mountains further north or south?'](http://blog.lefigaro.fr/hightech/assets_c/2011/06/middle-earth-map-33096.html)
   * ['Download Image (1600x1200) as jpg (2.5 MB)'](http://blog.lefigaro.fr/hightech/middle-earth-map.jpg)

---

I downloaded the 3200x1600 jpg version and saved the image as a TIF file (shown here as a PNG)

!['Preview : 1418SR.Middle_Earth.Tolkien_Tree_Oxford'](1418SR.Middle_Earth/1418SR.Middle_Earth.Tolkien_Tree_Oxford.png)

with the following command: 
```c
gdal_translate "https://www.donsmaps.com/images29/middleearthlargelargerstill.jpg" -of GTiff \
 -mo 'TIFFTAG_DOCUMENTNAME=Map of Middle Earth, Hobbiton based on position Tolkien Tree, Oxford' \
 -mo 'TIFFTAG_IMAGEDESCRIPTION=Map of Middle Earth from Lord of the Rings, from the Lord of the Rings books by J.R.R. Tolkien.' \
 -mo 'TIFFTAG_COPYRIGHT=Tolkien Estate, Tolkien Map request : JRR001-0006, 16 December 2017 18:22. Tolkien maps are not available for licensing in the proposed manner. ; https://www.donsmaps.com/images29/middleearthlargelargerstill.jpg' \
 -mo 'TIFFTAG_DATETIME=1418SR' \
 -mo 'TIFFTAG_ARTIST=mj10777.de.eu' \
 1418SR.Middle_Earth.Tolkien_Tree_Oxford.tif
```

---
<a name="image_description"/>

Description of image:

<table style="width: 100%; direction: ltr;" cellpadding="4">
 <tr>
  <td>Title of image</td>
  <td><b>The Realm of Middle Earth</b>
   <ul>
    <li>with Scale Bar of 250 miles</li>
    <li>and a compass pointing to the north</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>Date of Creation</td>
  <td>unknown</td>
 </tr>
 <tr>
  <td>Artist</td>
  <td>unknown</td>
 </tr>
 <tr>
  <td>Publication</td>
  <td>unknown</td>
 </tr>
 <tr>
  <td>Description</td>
  <td>
   <p><b>Map of Middle Earth</b> with a background colour 
   <ul>
    <li>giving the impression of a old stained parchment.</li>
   </ul>
   </p>
   <ul>
    <li>Size: 3200 x 1600 pixels</li>
    <li>Maßstab: 1:100000</li>
    <li>Orientierung: Nord</li>
    <li>Background Color: Parchment type</li>
   </ul>
   <hr>
   <dl>
    <dt>Area shown</dt>
   </dl>
   as compared to the first map (1953): <a href="http://tolkiengateway.net/wiki/General_Map_of_Middle-earth">The General Map of Middle-earth</a>
   <ul>
    <li>North: <b>Northern Waste</b> and coastline not shown</li>
    <li>South: Area south of <b>Umbar</b> not shown</li>
    <li>West: shows less Ocean area west of <b>Forlindon</b></li>
    <li>East: shows greater area east of the <b>Sea of Rhûn</b></li>
   </ul>
   <hr>
   as compared to the second map: <a href="http://tolkiengateway.net/wiki/The_West_of_Middle-earth_at_the_End_of_the_Third_Age">The West of Middle-earth at the End of the Third Age</a>
   <ul>
    <li>North, South and West: same area</li>
    <li>East: shows greater area east of the <b>Sea of Rhûn</b></li>
    <li>less contour lines radiating from the coasts</li>
   </ul>
  <hr>
   <ul>
    <li>West of Ireland to Istanbul</li>
    <li>Southern Tips of Norway and Finland to Sicily</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>Copyright</td>
  <td>
   To my knowledge, the 'Tolkien Estate' holds all rights to the 'Middle Earth' maps.<br>
   A request for information about this specific map and the conditions for use of that map for
   educational purposes of an Open-Source Project.<br><br>
   <b>Answer</b>: 16 December 2017 18:22 Tolkien Map request : JRR001-0006
   <ul>
    <li>Unfortunately, though your project sounds very interesting, I regret that the Tolkien maps are not
available for licensing in the manner you propose.</li>
   </ul>
   No information was given about this specific map.<br>
   A further request (19. December 2017 04:03) for more information about the image was not answered.<br>
  </td>
 </tr>
</table>

* [`2017 correspondence with the Tolkien Estate` - 177.9 MB as Pdf](1418SR.Middle_Earth/docu/20171218.Tolkien_EstateThe_Realm_of_Middle_Earth_image.pdf)

<table style="width: 100%; direction: ltr;" cellpadding="4">
 <tr style="vertical-align: top">
  <td>Usage of image elsewhere</td>
  <td>
   <b>The Realm of Middle Earth</b> is often used in other articles:<br><br>
   <ul>
    <li><a href="https://www.tor.com/2017/08/01/tolkiens-map-and-the-messed-up-mountains-of-middle-earth/">Tolkien’s Map and The Messed Up Mountains of Middle-earth</a></li>
    <li><a href="https://www.tor.com/2017/10/10/tolkiens-map-and-the-perplexing-river-systems-of-middle-earth/">Tolkien’s Map and the Perplexing River Systems of Middle-earth</a></li>
    <li><a href="http://www.stephenwigmore.com/2012/08/populations-of-middle-earth-lord-of.html">Populations of Middle Earth - Lord of the Rings Part 1</a></li>
    <li><a href="http://www.stephenwigmore.com/2012/08/populations-of-middle-earth-lord-of_19.html">Populations of Middle Earth - Lord of the Rings & The Hobbit: Eriador</a></li>
   </ul>
  <hr>
  So it may be assumed that there are others who use the image,<br>
  applying the <a href="https://en.wikipedia.org/wiki/Fair_use"><b>Fair use</b></a> doctrine.
  <hr>
   <ul>
    <li><a href="https://www.etsy.com/de/listing/629929696/mittelerde-lotr-karte-filmplakat-bunte">Etsy Ireland UC, sells the image (<i>a rather vague claim</i>) as being a 'film' poster</a></li>
    <li><a href="https://www.amazon.com/Tolkien-Fridge-Magnets-rectangular-magnets/dp/B013JT4SMY">MAGNET Fridge Classic sells it as a Fridge Magnets</a></li>
   </ul>
   With no mention from which film or source of the original image,<br>
   which (I assume) has nothing to do with <b>Fair use</b>.
  </td>
 </tr>
</table>

<table style="width: 100%; direction: ltr;" cellpadding="4">
 <tr style="vertical-align: top">
  <td>Projection used in geo-referencing</td>
  <td>
   Projection when used in geo-referencing
   <ul>
    <li>LAEA Europe, EPSG:3035</li>
   </ul>
  <hr>
   Based on points along the inner frame:
   <ul>
    <li>West/North: 2796067.0,3818419.0</li>
    <li>East/North: 5838318.092486634,4045812.578155939</li>
    <li>East/South: 5959159.666021304,1716865.888215053</li>
    <li>West/South: 2915200.0,1472956.0</li>
    <li>Width around (in meters): 304300 meters</li>
    <li>Height around (in meters): 2330000 meters</li>
    <li>Area (in meters): 7140635848234.942383</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>Base point</td>
  <td>
   <a href="https://commons.wikimedia.org/wiki/File:Tolkien%27s_Favorite_Tree,_Oxford_Botanical_Garden.jpg">Tolkien Tree, Oxford</a> as Hobbiton (Tree, Party Field)
   <ul>
    <li>Wsg84, EPSG:4326:  x=-1.247575, y=51.750493</li>
    <li>LAEA Europe, EPSG:3035: x=3547808.585257804, y=3242030.511268596</li>
   </ul>
  </td>
 </tr>
 <tr style="vertical-align: top">
  <td>Gcp points</td>
  <td>
   <ul>
    <li>159 gcp_points 
     <ul>
      <li>based on overlayed geometries of countries of Europe</li>
     </ul>
    </li>
    <li>Resolution (meters per pixel): 970.429903115999991</li>
    <li>Scale Bar of 250 miles measured as : 250.235 miles</li>
   </ul>
  </td>
 </tr>
</table

!['Preview : Scale-Bar showing measured 250.235 miles'](1418SR.Middle_Earth/images/1418SR.Middle_Earth.Tolkien_Tree_Oxford.ScalBar_250.png)

<table style="width: 100%; direction: ltr;" cellpadding="4">
 <tr style="width: 100%;vertical-align: top">
  <td style="width:25%;">World-file</td>
  <td style="width:74%;">
970.4299031160<br>
0.0000000000<br>
0.0000000000<br>
-970.4299029040<br>
2771918.2269515581<br>
4066776.8490922488<br>
  </td>
 </tr>
</table>

---
<a name="image_georeferenced_europe"/>

The geo-referenced image, with European countries overlayed (shown here as a PNG)

!['Preview : 1418SR.Middle_Earth.Tolkien_Tree_Oxford, with European countries overlayed'](1418SR.Middle_Earth/1418SR.Middle_Earth.Tolkien_Tree_Oxford.Europe.3035.png)

---
<a name="download_geotiff"/>

The geo-referenced image, to be used for the RasterLite2 tutorial can be downloaded with :

   * [`1418SR.Middle_Earth.Tolkien_Tree_Oxford.3035.tif` - 26.9 MB as Geotiff](https://github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/wiki/1418SR.Middle_Earth/scripts/1418SR.Middle_Earth.Tolkien_Tree_Oxford.3035.tif)

```system
wget https://github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/wiki/1418SR.Middle_Earth/scripts/1418SR.Middle_Earth.Tolkien_Tree_Oxford.3035.tif
```


---
<a name="download_database"/>

The Database with geometries and RasterLite2-Styles, to be used for the RasterLite2 tutoral can be downloaded with :

   * [`middle_earth.3035.db` - 7.3 MB as Spatialite-Database](https://github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/wiki/1418SR.Middle_Earth/database/middle_earth.3035.db)

```system
wget https://github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/wiki/1418SR.Middle_Earth/database/middle_earth.3035.db
```
and looks like this in **QGis**:

!['Preview : Spatialite with geometries and RasterLite2-Styles, shown in QGis'](1418SR.Middle_Earth/images/1418SR.Middle_Earth.Tolkien_Tree_Oxford.Styles.png)

---
<a name="copyright_notice"/>

A (hopefully correct) Copyright notice:

<table style="width:100%; clear:both; margin:0.5em auto; background-color:#f7f8ff; border:2px solid #8888aa; direction: ltr; border-spacing: 8px; padding: 0px;" class="layouttemplate mw-content-ltr" lang="en">
 <tr>
  <td width="135">
   <img alt="Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public License" src="images/Cc-by-nc-sa_icon.svg.png" title="Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public License" width="132" height="46"/>
  </td>
  <td>
   <p><span lang="en" class="description en">This work is copyrighted and owned by the <a href="http://www.tolkienestate.com/">Tolkien Estate</a>.</i></span></p>
   <p><span lang="en" class="description en">It is believed that the use of this image,
</p>
<ul><li><b>on this not-for-profit educational website,</b>
</li></ul>
<p>qualifies as <a href="http://www.copyright.gov/fls/fl102.html" class="external text" rel="nofollow"><b>fair use</b> under copyright law in the United States of America</a>.
</p></i></span></p>
  </td>
 </tr>
</table>

<table style="width:100%; clear:both; margin:0.5em auto; background-color:#f7f8ff; border:2px solid #8888aa; direction: ltr; border-spacing: 8px; padding: 0px;" class="layouttemplate mw-content-ltr" lang="en">
 <tr>
  <td width="135">
   <img alt="Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public License" src="images/Cc-by-nc-sa_icon.svg.png" title="Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public License" width="132" height="46"/>
  </td>
  <td>
   <p><span lang="en" class="description en">It is believed that the use of this map which relates to <a href="https://en.wikipedia.org/wiki/J._R._R._Tolkien" title="J.R.R. Tolkien">J.R.R. Tolkien's</a> <a href="https://en.wikipedia.org/wiki/Tolkien%27s_legendarium" title="Legendarium">legendarium</a>,</i></span></p>
<ul><li><b>on this not-for-profit educational website,</b>
</li></ul>
<p>qualifies as <a href="http://www.copyright.gov/fls/fl102.html" class="external text" rel="nofollow"><b>fair use</b> under copyright law in the United States of America</a>.
</p></i></span></p>
  </td>
 </tr>
</table>

<table style="width:100%; clear:both; margin:0.5em auto; background-color:#f7f8ff; border:2px solid #8888aa; direction: ltr; border-spacing: 8px; padding: 0px;" class="layouttemplate mw-content-ltr" lang="en">
 <tr>
  <td width="135">
   <img alt="Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public License" src="images/Cc-by-nc-sa_icon.svg.png" title="Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public License" width="132" height="46"/>
  </td>
  <td>
   <p><span lang="en" class="description en">It is believed that the use of the created geometries which relates to <a href="https://en.wikipedia.org/wiki/J._R._R._Tolkien" title="J.R.R. Tolkien">J.R.R. Tolkien's</a> <a href="https://en.wikipedia.org/wiki/Tolkien%27s_legendarium" title="Legendarium">legendarium</a>,</i></span></p>
<ul><li><b>on this not-for-profit educational website,</b>
</li></ul>
<p>qualifies as <a href="http://www.copyright.gov/fls/fl102.html" class="external text" rel="nofollow"><b>fair use</b> under copyright law in the United States of America</a>.
</p></i></span></p>
  </td>
 </tr>
</table>

---
2018-10-25: Mark Johnson, Berlin Germany

---