creating a spatialite database from using `spatialite_gui`

[<-- 'Network Tools Index'] (Network-Tools-Index) 

---
Original Documentation [[`Fine dining experience: Chez Dijkstra]`|http://www.gaia-gis.it/gaia-sins/spatialite-cookbook/html/dijkstra.html]] 
* `toscana.osm.bz2` : 108.0 MB
* `toscana.osm` : 1.5 GB
* `tuscany.sqlite`
   * after import: 89.1 MB
      * took about 5 minutes
   * after 'Build Network': 105.8 MB
      * **Note**: there is no menu for this
         * search for button : 'Build Network' (10th from right in spatialite_gui)

---

`spatialite_osm_net`
* `-o` : path to osm-file
* `-d` : name of spatialite database to create
* `-T` : name of table to create
* `-m` : use memory database during creation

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
spatialite_osm_net -o archives/berlin-latest.osm -d berlin.sqlite -T berlin -m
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
2014-06-26: Mark Johnson, Berlin Germany

---