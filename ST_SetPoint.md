Setting a specific POINT in a LINESTRING

[--> 'List of Sql-Commands'] (Home#commands) 

---
Original Documentation [[`Spatialite-Functions SQL functions on type LineString]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-latest.html#p7]] 
   * ST_SetPoint( line LineString , position Integer , point Point ) : Linestring

* Task:
   * Insure that the **Start/EndPoint** of one LINESTRING is the same as **Start/EndPoint** of another LINESTRING
      * Scenario: 
         * in [['ST_Line_Substring'| ST_Line_Substring]] we split a LINESTRING that was a valid border until 1920-09-30
         * after 1920-10-01 this was split into 2 sub-districts
            * the border itself did NOT change
         * now must insure that the new border LINESTRING meets these two POINTS
            * the green/orange LINESTRINGs are from a spatialite-view of 1938
            * the blue/something LINESTRINGs are from a spatialite-view of 1920
               * the vertical blue line, crossing the horizontal line, is the LINESTRING we want to change

      * ![ST_SetPoint after ST_Line_Substring](images/20140401.ST_SetPoint.01.png)

---
First: we must gather Information about the LINESTRING we want to change
* id_segment = 429
* LINESTRING **429** has 38 POINTs
* the POINT we want to change is the northern POINT
  * from the `EWKT` Text of spatialite_gui` we see
     * `SRID=3068;LINESTRING(22447.22859977803 25714.74492334538,`
     * `22997.81463652199 23389.9521816564)` 
        * ` 25714.74492334538` is greater that `23389.9521816564`
           * so it is POINT `0` that we want
        * otherwise we would have used:
           * `37` (0 based) would have been used, since the LINESTRING has 38 POINTs

Second: we must gather Information about the LINESTRING we want to use 

```sql
SELECT * FROM berlin_ortsteil_segments WHERE id_segment IN (64,65);
```
* `id_segment = 64` has the desired POINT as the `EndPoint` 
* `id_segment = 65` has the desired POINT as the `StartPoint`

* since both POINTs are the same, it doesn't which we use
   * we could use 
      * `id_segment = 64` and `EndPoint`
      * `id_segment = 65` and `StartPoint`
   * we **cannot** use
      * `id_segment = 64` and `StartPoint`
      * `id_segment = 65` and `EndPoint`
         * we could of course 
            * but it is **not** what we want

```sql
SELECT name,ST_SetPoint
(
 -- the LINESTRING to change 
 soldner_segment,
 -- the POINT in the above LINESTRING 429 we want to change (0 based)
 --- in this case 
 0,
 -- the POINT that we want to use to REPLACE the above POINT (StartPoint or EndPoint of give LINESTRING)
 --- we will use the `EndPoint` of LINESTRING 64
 (SELECT ST_EndPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 64)
)
FROM berlin_ortsteil_segments
WHERE id_segment = 429;
```
Since this command brought the desired result:

```sql
UPDATE berlin_ortsteil_segments SET soldner_segment =
ST_SetPoint
(
 -- the LINESTRING to change 
 soldner_segment,
 -- the POINT in the above LINESTRING 429 we want to change (0 based)
 --- in this case 
 0,
 -- the POINT that we want to use to REPLACE the above POINT (StartPoint or EndPoint of give LINESTRING)
 --- we will use the `EndPoint` of LINESTRING 64
 (SELECT ST_EndPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 64)
)
WHERE id_segment = 429;
```

* In `QGIS`  we see that the correction was correctly done:
    * ![ST_SetPoint after change](images/20140401.ST_SetPoint.02.png)

After rebuilding the POLYGONS
* the POLYGON is now correct, so we are happy.
   * still 51 more to go, since this effected a neighbouring Geometry ...

---
2014-04-01: Mark Johnson, Berlin Germany

---