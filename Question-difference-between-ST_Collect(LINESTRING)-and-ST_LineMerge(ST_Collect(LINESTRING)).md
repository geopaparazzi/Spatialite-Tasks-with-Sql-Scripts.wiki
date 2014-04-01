What is the difference in the **usage** of `ST_Collect(LINESTRING)` and `ST_LineMerge(ST_Collect(LINESTRING))`

Original Documentation [[`spatialite 4.1.0 SQL functions that implement spatial operators
[GEOS advanced features]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-4.1.0.html#p14b]] 
   * ST_Collect( geom Geometry ) : Geometry
   * ST_LineMerge( geom Geometry ) : Geometry

* `ST_Collect`
   * will `Collect` the LINESTRINGs and create (in most cases) a MULTILINESTRING
      * each of the LINESTRINGs in the MULTILINESTRING will reflect the original LINESTRING

* `ST_LineMerge`
   * must run together with `ST_Collect` when collecting LINESTRING
     * or be used with an existing MULTILINESTRING
   * it will loog for common **Start/EndPoint** of the LINESTRING's
      * each of the LINESTRINGs in the MULTILINESTRING will reflect the original LINESTRING


```sql
SELECT 
 ST_Collect(soldner_segment) AS collect_linestrings,
 ST_LineMerge(ST_Collect(soldner_segment)) AS merge_linestrings  
FROM berlin_ortsteil_segments 
WHERE id_segment IN (66,692);
```

**collect_linestrings**:

```
SRID=3068;MULTILINESTRING((20227.37136504452 21116.58184714516,
20117.33678279049 21089.9567013849),
(20335.90747766208 20833.85087203844,
20240.10284381276 20921.09207751405,
20182.34549284263 20968.283176,
20153.46160475751 20998.34577219924,
20140.62438712485 21015.43373157895,
20117.33678279049 21089.9567013849))
```

**merge_linestrings**:

```SRID=3068;LINESTRING(20227.37136504452 21116.58184714516,
20117.33678279049 21089.9567013849,
20140.62438712485 21015.43373157895,
20153.46160475751 20998.34577219924,
20182.34549284263 20968.283176,
20240.10284381276 20921.09207751405,
20335.90747766208 20833.85087203844)
```