Scenario:

While working on some older borders, two new LINESTRINGs were created from existing one, where the border had shifted west.
* the placement of the of the **Start/EndPoint** did not seem important at the time, since I assumed (wrongly) that both LINESTRINGs would be Merged later, since they were any valid until 1985.
   * unfortunately only for the southern portion would this be true
      * the northern would be valid until 2001
   * the 2 LINESTRINGs are the vertical blue LINE that can be seen 
* so we must merge these LINESTRINGs with [['ST_LineMerge'|What-is-the-difference-between-ST_Collect(LINESTRING)-and-ST_LineMerge(ST_Collect(LINESTRING))]] 
   * at the Intersection of the yellow horizontal LINESTRING, doing this with [['ST_Intersection'|ST_Intersects,ST_Intersection]]
      * the yellow LINESTRING to must be split at the same Intersection POINT

 ![before ST_LineMerge and ST_Intersection](images/20140408.ST_Intersection.01.png)

---
First it is important to test that:
* the 2 given LINESTRINGs Intersect
* that the value returned by ST_Intersection is a `POINT`
   * if not
      * [['ST_Line_Substring'|ST_Line_Substring]] will not work correctly

The sample Sql in [['ST_Intersection'|ST_Intersects,ST_Intersection]] shows us that:
* `is_intersects` is TRUE (1)
* `geometry_intersection'  shows a valid POINT
* `geometry_type` shows us that the geometry returned is indeed a `POINT`

So the pre-conditions are fulfilled.

Since it is very easy to goof up, we will use a temporary table to store the results
* this avoiding destroying the original geometries

```sql
CREATE TABLE line_132_652 AS
 SELECT 
 0 AS id_line,
 -- the 2 LINESTRINGs that, after merging, will be split
 (
  SELECT ST_LineMerge(ST_Collect(soldner_segment)) 
  FROM berlin_ortsteil_segments 
  WHERE id_segment IN (132,133)
 ) AS line_merge,
 -- the POINT to use with ST_Line_Substring to split both LINESTRINGs
 ST_Intersection
 (
  (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (132)),
  (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (652))
 ) AS geometry_intersection,
 -- the LINESTRING that, also, will be split
 (SELECT soldner_segment FROM berlin_ortsteil_segments WHERE id_segment IN (652))
 AS line_split;
```

After checking that the results are correct
* important here is that `line_merge` 
   * is a `LINESTRING`  
      * and not a **MULTILINESTRING** or otherwise invalid

```sql
INSERT INTO line_132_652 
 SELECT 
  1 AS id_line,
  SanitizeGeometry
  (
   ST_Line_Substring
   (
    -- Parm 1: the LINESTRING to use
    (SELECT line_merge FROM line_132_652 WHERE id_line = 0),
    -- Parm 2: the start position of the LINESTRING to use as a cutting POINT (0.0 to 1.0)
    0.0,
    -- to the selected POINT
    ST_Line_Locate_Point
    (
     -- Parm 1: the line to use
     (SELECT line_merge FROM line_132_652 WHERE id_line = 0),
     -- Parm 2: the POINT to search for [will return a value between 0.0 and 1.0]
     (SELECT geometry_intersection FROM line_132_652 WHERE id_line = 0)
    )
   )
  ) AS line_merge,
  (SELECT geometry_intersection FROM line_132_652 WHERE id_line = 0)
  AS geometry_intersection,
  SanitizeGeometry
  (
   ST_Line_Substring
   (
    -- Parm 1: the LINESTRING to use
    (SELECT line_merge FROM line_132_652 WHERE id_line = 0),
    -- Parm 2: the start position of the LINESTRING to use as a cutting POINT (0.0 to 1.0)
    ST_Line_Locate_Point
    (
     -- Parm 1: the line to use
     (SELECT line_merge FROM line_132_652 WHERE id_line = 0),
     -- Parm 2: the POINT to search for [will return a value between 0.0 and 1.0]
     (SELECT geometry_intersection FROM line_132_652 WHERE id_line = 0)
    ),
    -- to the end of the LINESTRING
    1.0
   )
  ) AS line_split;
```


---
2014-04-08: Mark Johnson, Berlin Germany

---