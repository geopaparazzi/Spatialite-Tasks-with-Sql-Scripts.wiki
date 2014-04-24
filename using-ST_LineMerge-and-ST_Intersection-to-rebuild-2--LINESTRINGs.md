Scenario:

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Themes'] (Home#themes) 

---
While working on some older borders, two new LINESTRINGs were created from existing ones, where the border had shifted west.
* the placement of the of the **Start/EndPoint** did not seem important at the time, since I assumed (wrongly) that both LINESTRINGs would be merged later, since they were only valid until 1985.
   * unfortunately, only for the southern portion would this be true
      * the northern reamined valid until 2001
   * the 2 LINESTRINGs are the vertical blue LINE that can be seen 
* so we must merge these LINESTRINGs with [['ST_LineMerge'|What-is-the-difference-between-ST_Collect(LINESTRING)-and-ST_LineMerge(ST_Collect(LINESTRING))]] and ***split*** that
   * at the Intersection of the yellow horizontal LINESTRING, doing this with [['ST_Intersection'|ST_Intersects,ST_Intersection]]
      * the yellow LINESTRING also must be split at the same Intersection POINT

 ![before ST_LineMerge and ST_Intersection](images/20140408.ST_Intersection.01.png)

---
First it is important to test that:
* the 2 given LINESTRINGs Intersect with each other
* that the value returned by ST_Intersection is a `POINT`
   * if not
      * [['ST_Line_Substring'|ST_Line_Substring]] will not work correctly

The sample Sql in [['ST_Intersection'|ST_Intersects,ST_Intersection]] shows us that:
* `is_intersects` is TRUE (1)
* `geometry_intersection`  shows a valid POINT
* `geometry_type` shows us that the geometry returned is indeed a `POINT`

So the pre-conditions are fulfilled.

---

Since it is very easy to goof up, we will use a temporary table to store the results
* thus avoiding destroying the original geometries

```sql
CREATE TABLE line_merge_split AS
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

After that check that the results are correct
* important here is that `line_merge` 
   * is a `LINESTRING`  
      * and not a **MULTILINESTRING** or otherwise invalid

In this case:
* `geometry_intersection` has the following value:
   * `SRID=3068;POINT(31738.21701518122 27871.02492615875)`
* the `EWKT` of `line_merge` has this:

```
SRID=3068;LINESTRING(31858.28480596125 25997.12530949264,
31813.92927906492 26897.71705624269,
31726.22074366048 27627.40293486569,
31738.7514254823 27881.87780669689,
31748.22196248423 28205.51445156485,
31752.17515451253 28372.29933159583,
31772.46526644813 28600.13603332037,
31812.57272384351 29065.34748782119,
31848.78366324592 29477.96249998423,
31999.95950935608 29470.44894953445,
32043.05585828635 29469.29083059703)
```
If you look closely, you will see that `geometry_intersection` as a POINT does **not** exist in `line_merge`
* the same is true for `line_split`

---
Now we will `split` both LINESTRINGs with the `geometry_intersection` and store the results in the `line_merge_split` table:
* first `line_merge` 

```sql
INSERT INTO line_merge_split
 SELECT 
  1 AS id_line,
  SanitizeGeometry
  (
   ST_Line_Substring
   (
    -- Parm 1: the LINESTRING to use
    (SELECT line_merge FROM line_merge_split WHERE id_line = 0),
    -- Parm 2: the start position of the LINESTRING to use as a cutting POINT (0.0 to 1.0)
    0.0,
    -- to the selected POINT
    ST_Line_Locate_Point
    (
     -- Parm 1: the line to use
     (SELECT line_merge FROM line_merge_split WHERE id_line = 0),
     -- Parm 2: the POINT to search for [will return a value between 0.0 and 1.0]
     (SELECT geometry_intersection FROM line_merge_split WHERE id_line = 0)
    )
   )
  ) AS line_merge,
  (SELECT geometry_intersection FROM line_merge_split WHERE id_line = 0)
  AS geometry_intersection,
  SanitizeGeometry
  (
   ST_Line_Substring
   (
    -- Parm 1: the LINESTRING to use
    (SELECT line_merge FROM line_merge_split WHERE id_line = 0),
    -- Parm 2: the start position of the LINESTRING to use as a cutting POINT (0.0 to 1.0)
    ST_Line_Locate_Point
    (
     -- Parm 1: the line to use
     (SELECT line_merge FROM line_merge_split WHERE id_line = 0),
     -- Parm 2: the POINT to search for [will return a value between 0.0 and 1.0]
     (SELECT geometry_intersection FROM line_merge_split WHERE id_line = 0)
    ),
    -- to the end of the LINESTRING
    1.0
   )
  ) AS line_split;
```
Then, we should replace 
* `1 AS id_line,` with '**2 AS id_line,**' 
* `line_merge` with '**line_split**' 
   * all 4 cases

and split `line_split`, INSERTing the results.

---
One way to check if the results are correct is:

```sql
SELECT
 id_line,
 -- this POINT will always be different
 AsEWKT(StartPoint(line_merge)) AS start_point_merge,
 -- this POINT should always be the same as geometry_intersection
 AsEWKT(EndPoint(line_merge)) AS end_point_merge,
 -- this POINT should always be the same as geometry_intersection
 AsEWKT(StartPoint(line_split)) AS start_point_split,
 -- this POINT will always be different
 AsEWKT(EndPoint(line_split)) AS end_point_split
FROM line_merge_split 
 -- skip the original LINESTRINGs
WHERE id_line > 0;
```

If `AsEWKT(EndPoint(line_merge))` and `AsEWKT(StartPoint(line_split))` are the same as `geometry_intersection`
* then the results are correct

If a `ST_LineMerge` is done of the split LINESTRINGs and **compared** with the original LINESTRING
* with [['ST_Equals'|ST_Equals,IsClosed,IsRing,IsSimple]]
   * it will fail ([['sql used in ST_Equals'|ST_Equals,IsClosed,IsRing,IsSimple]])
      * reason:
         * the ***POINT*** `geometry_intersection` will have been added to the split LINESTRINGs
            * and are therefore different

---
Now we can `UPDATE` or `INSERT` the geometries with the results in `line_merge_split`
* replace the North/South LINESTRING with new common **Start/EndPoint**

```sql
UPDATE berlin_ortsteil_segments 
SET 
name='Malchow,Wartenberg (Nord) 1920',
valid_until='2000-01-01',
soldner_segment=
(
 SELECT line_split FROM line_merge_split WHERE id_line=1
)
WHERE id_segment IN (132);

UPDATE berlin_ortsteil_segments 
SET 
name='Malchow,Wartenberg (Süd) 1920',
valid_until='1985-08-31',
soldner_segment=
(
 SELECT line_merge FROM line_merge_split WHERE id_line=1
)
WHERE id_segment IN (133);
```

* create the West portion, with new common **Start/EndPoint**

```sql
INSERT INTO berlin_ortsteil_segments 
(
 soldner_segment,
 name,
 comment,
 belongs_to_01,
 belongs_to_02,
 valid_since,
 valid_until
)
VALUES
(
 (SELECT line_merge FROM line_merge_split WHERE id_line=2),
 'Hohenschönhausen (Nord),Malchow 1985',
 '',
 '1911001105',
 '1911001106',
 '1985-09-01',
 '2000-08-31'
);
```

* replace the West/East LINESTRING, with the East portion, that has been split with new common **Start/EndPoint**

```sql
UPDATE berlin_ortsteil_segments 
SET 
name='Hohenschönhausen (Nord),Wartenberg 1985',
belongs_to_01='1911001105',
belongs_to_02='1911001107',
soldner_segment=
(
 SELECT line_split FROM line_merge_split WHERE id_line=2
)
WHERE id_segment IN (652);
```

* after-which a 
   * `DROP TABLE line_merge_split`
      * can be done

---
2014-04-10: Mark Johnson, Berlin Germany

---