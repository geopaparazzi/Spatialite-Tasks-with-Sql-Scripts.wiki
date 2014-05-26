What is the difference in the **usage** of `ST_Collect(LINESTRING)` and `ST_LineMerge(ST_Collect(LINESTRING))`

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Themes'] (Home#themes) 

---
Original Documentation [[`Spatialite-Functions SQL functions that implement spatial operators [GEOS advanced features]`|http://www.gaia-gis.it/gaia-sins/spatialite-sql-latest.html#p14b]] 
   * ST_Collect( geom Geometry ) : Geometry
   * ST_LineMerge( geom Geometry ) : Geometry

* `ST_Collect`
   * will `Collect` the LINESTRINGs and create (in most cases) a MULTILINESTRING
      * each of the LINESTRINGs in the MULTILINESTRING will reflect the original LINESTRING

* `ST_LineMerge`
   * must run together with `ST_Collect` when collecting LINESTRING
     * or be used with an existing MULTILINESTRING
   * it will look for common **Start/EndPoint** of the LINESTRING's
      * each of the LINESTRINGs in the MULTILINESTRING will reflect the original LINESTRING

```sql
SELECT 
 ST_Collect(soldner_segment) AS collect_linestrings,
 ST_LineMerge(ST_Collect(soldner_segment)) AS merged_linestrings  
FROM berlin_ortsteil_segments 
WHERE id_segment IN (692,66);
```

* which both share a common **Start/EndPoint**
   * `20117.33678279049 21089.9567013849` 
      * in this case: a common **End/EndPoint**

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

* here you see 2 LINESTRINGs combined to one MULTILINESTRING
   * LINESTRING **66** comes first
      * I assume because it was found first in the table
   * LINESTRING **692** comes second
   * with the **EndPoint** of LINESTRING **66** 
     * `ST_LineMerge` will look for a common **Start/EndPoint**
        * in this case it found 
           * the **EndPoint** of LINESTRING **692** 
              * skipping the common POINT, it will add all the POINTs until it reaches the **StartPoint**

**merged_linestrings**:

```
SRID=3068;LINESTRING(20227.37136504452 21116.58184714516,
20117.33678279049 21089.9567013849,
20140.62438712485 21015.43373157895,
20153.46160475751 20998.34577219924,
20182.34549284263 20968.283176,
20240.10284381276 20921.09207751405,
20335.90747766208 20833.85087203844)
```
* had there been a third LINESTRING:
   * in this case it found 
      * the **StartPoint** of LINESTRING **692** would have been taken
         * if found (assuming that the next found POINT was the **StartPoint**
           * skipping the common POINT, it will add all the POINTs until it reaches the **EndPoint**
         * if **not** found:
           * it would create a MULTILINESTRING

* if some of the given `soldner_segment` LINESTRINGs were **not** found (invalid number)
   * those LINESTRINGs found will be returned

* if **none** of the given `soldner_segment` LINESTRINGs were **not** found (invalid numbers)
   * `NULL` will be returned

---
Sample based on [['using ST_LineMerge and ST_Intersection to rebuild 2 LINESTRINGs'|using-ST_LineMerge-and-ST_Intersection-to-rebuild-2--LINESTRINGs]]
* `LINESTRING 83` was a copy of '***LINESTRING 652***' 
* `LINESTRING 652` was split using ST_Intersection
   * the ST_Intersection `POINT` will be added to the merged LINESTRING

```sql
UPDATE berlin_ortsteil_segments SET 
soldner_segment=
(
 SELECT 
 ST_LineMerge
 (
  ST_Collect
  (
   -- first part if LINESTRING
   (SELECT line_merge FROM line_132_652 WHERE id_line=2),
   -- second part if LINESTRING
   (SELECT line_split FROM line_132_652 WHERE id_line=2)
  ) 
 )
)
WHERE id_segment IN (83);
```

---
2014-04-01: Mark Johnson, Berlin Germany

---
