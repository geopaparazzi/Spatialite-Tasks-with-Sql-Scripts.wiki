exporting a geometry set to a `Shape` File `QGIS`
* this sample will be used for the explanation on how to:
   * import a Shapefile to spatialite for use with `geopaparazzi`

[<-- 'Index Page for Importing Shapefiles'] (Importing-Shapefiles-Index) 

---
QGIS project used here:
* this image shows:
   * area of Berlin around 1910
   * red lines: political borders (Stadtteile) of 1912
   * blue lines: postal borders (Himmelsrichtungen) as of 1862-05-15
      * blue `Posthorns` : Post offices 1873

In this sample we will be using the `postal borders` of 1862-05-15
* called `berlin_plz_segments`
   * these are `LINESTRING`s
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
      * stores the Data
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

* Select ``berlin_plz_segments`` : right-Mouse: select `Save AS` 
 ![QGIS Save AS ](images/Shapefiles_import/20140722.qgis_save_as.png)

A QGIS-Dialog will show up:
 ![QGIS Save AS Shape](images/Shapefiles_import/20140722.qgis_save_as_shp.png)


---
* ['Download OpenStreetMap data for Berlin'] (http://download.geofabrik.de/europe/germany/berlin.html) 
   * [2014-06-26]: 53.3 MB
```
wget http://download.geofabrik.de/europe/germany/berlin-latest.osm.bz2
```
* `berlin-latest.osm.bz2`: 53.3 MB

--
* unpack `.bz` file (Note: the .bz will be removed after unpacking):
```
bzip2 -d berlin-latest.osm.bz2
```
* `berlin-latest.osm`: 666.7 MB


--
Create network Database with `spatialite_osm_net`:
```
spatialite_osm_net -o berlin-latest.osm -d berlin.sqlite -T berlin -m
```
* `berlin.sqlite`
   * after import: 26.7 MB
      * took about 2 minutes
         * table: `berlin`        : 86347 rows
         * table: `berlin_nodes`  : 67400 rows
   * after 'Build Network': 40.7 MB
         * table: `berlin_net` : 1 row
            * sql `CREATE VIRTUAL TABLE "berlin_net" USING VirtualNetwork("berlin_net_data")`
         * table: `berlin_net_data` : 7 rows
            * sql: `CREATE TABLE "berlin_net_data" (Id INTEGER PRIMARY KEY, NetworkData BLOB NOT NULL)`

---
To test the network functionality, we look for valid node numbers:

```sql
SELECT * FROM berlin WHERE name='Nollendorfstraße';
node_from: 24493 :
node_to:   25259 : 
geometry: 
'SRID=4326;LINESTRING(13.3495848 52.49735419999999,13.3542424 52.4982211)'
```
* `node_from`is the first `POINT` of the `LINESTRING`
* `node_to`is the last `POINT` of the `LINESTRING`
   * **Note**: this `LINESTRING` has only 2 points, so as such a bad sample

```sql
SELECT * FROM berlin_nodes WHERE ((node_id=24493) OR (node_id=25259));
'SRID=4326;POINT(13.3495848 52.49735419999999)' 
'SRID=4326;POINT(13.3542424 52.4982211)' 
```
---
* Query the network from `Nollendorfstraße` to `Pariser Platz`
  * 46 rows fetched in 00:00:00.020 seconds
     * with `LIMIT 1`, only the first row (with the resulting geometry) is returned

```sql
SELECT * FROM berlin_net WHERE NodeFrom = 24493 AND NodeTo = 30363;

Dijkstra  NULL  24493  30363  230.368947  BLOB sz=1760 GEOMETRY  NULL
Dijkstra  5758  24493  25259  39.564125  NULL  Nollendorfstraße
Dijkstra  15737  25259  25253  12.662824  NULL  Maaßenstraße
Dijkstra  5764  25253  25473  4.483146  NULL  Bülowstraße
Dijkstra  5765  25473  25728  5.445784  NULL  Bülowstraße
Dijkstra  5766  25728  26165  9.496846  NULL  Bülowstraße
Dijkstra  5767  26165  26626  8.954474  NULL  Bülowstraße
Dijkstra  31686  26626  26651  1.235951  NULL  Potsdamer Straße
Dijkstra  36285  26651  26781  7.885464  NULL  Potsdamer Straße
...
Dijkstra  38606  28765  28992  3.236291  NULL  Potsdamer Straße
Dijkstra  38607  28992  29495  7.491703  NULL  Potsdamer Straße
Dijkstra  38002  29495  29711  2.716668  NULL  Potsdamer Platz
Dijkstra  48908  29711  29707  0.821204  NULL  Potsdamer Platz
Dijkstra  67625  29707  29689  2.778152  NULL  Potsdamer Platz
Dijkstra  38003  29689  29715  3.850944  NULL  Ebertstraße
Dijkstra  38004  29715  29804  8.209054  NULL  Ebertstraße
Dijkstra  38005  29804  29817  1.011307  NULL  Ebertstraße
Dijkstra  38006  29817  29822  0.604639  NULL  Ebertstraße
Dijkstra  44068  29822  29827  2.999370  NULL  Ebertstraße
Dijkstra  44069  29827  29880  9.134733  NULL  Ebertstraße
Dijkstra  65773  29880  29734  7.630018  NULL  Ebertstraße
Dijkstra  56183  29734  29727  0.707776  NULL  Ebertstraße
Dijkstra  57643  29727  29749  9.184399  NULL  Ebertstraße
Dijkstra  49047  29749  29882  1.749216  NULL  Dorotheenstraße
Dijkstra  70995  29882  30543  10.648350  NULL  Dorotheenstraße
Dijkstra  54374  30543  30582  8.591649  NULL  Wilhelmstraße
Dijkstra  22945  30582  30363  9.295030  NULL  Unter den Linden
```
* the first row contains a `LINESTRING` geometry
   * `BLOB sz=1760 GEOMETRY`
      * when placed into a `gml` file, the result in QGIS looks like this:

 ![Result of Network-Query shown in QGIS](images/osm_network/20140626.nollendorfstrasse_pariser_platz.png)

---
2014-07-22: Mark Johnson, Berlin Germany

---