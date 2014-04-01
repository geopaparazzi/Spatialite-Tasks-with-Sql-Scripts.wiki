Setting a specific POINT in a LINESTRING

Original Documentation [[`spatialite 4.1.0 SQL functions on type LineString]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p7]] 
   * ST_SetPoint( line LineString , position Integer , point Point ) : Linestring

* Task:
   * Insure that the **Start/EndPoint** of one LINESTRING is the same as **Start/EndPoint** of another LINESTRING
      * Scenario: 
         * in [['ST_Line_Substring'| ST_Line_Substring]] we split a LINESTRING that was a valid border until 1920-09-30
         * after 1920-10-01 this was split into 2 sub-districts
            * the border itself did NOT change
         * now must insure that the new border LINESTRING meets these two POINTS

      * ![ST_SetPoint after ST_Line_Substring](images/20140401.ST_SetPoint.01.png)

```sql
SELECT name,ST_SetPoint
(
 soldner_segment,
 0,
 (SELECT ST_EndPoint(soldner_segment) FROM berlin_ortsteil_segments WHERE id_segment = 730)
)
FROM berlin_ortsteil_segments
WHERE id_segment = 731;
```

```sql
```


---
2014-04-01: Mark Johnson, Berlin Germany

---