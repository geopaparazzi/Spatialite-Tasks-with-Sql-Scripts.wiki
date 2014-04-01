What could be the cause(es) of a ST_Collect(LINESTRING) not creating a valid POLYGON?
* to understand why the creation of a POLYGON from LINESTRINGs fail
   * it is important to fully understand what a valid POLYGON is considered to be

Some of these conditions are:
* the `ExternalRing` of a POLYGON must be
   * closed 
      * the `Start/EndPoint` **MUST** be the same
   * the LINESTRING of the `ExternalRing`
      * must **NOT** overlap itself
         * if double LINESTRINGs exist
            * they overlap themselves
* for possible `InternalRing`s of a POLYGON
   * the same rules apply
      * not only with themselves, but also with the `ExternalRing`

---

With these facts in mind, we will attempt to resolve this with existing commands
* `overlapping`
   * not the faintest idea how to do this
      * a quick and simple answer
      * if anybody has a solution, I will gladly add it
* `not closed`
   * `ST_LineMerge(ST_Collect(soldner_segment))`
     * is here your friend

In this case the Geometry looks correct, no missing links to be seen
* the MULTILINESTRING in `spatialite_gui` shows 12 LINESTRINGs

```sql
SELECT name,ST_LineMerge(ST_Collect(soldner_segments)) AS merged_multilinestring 
FROM berlin_geometries WHERE id_geometry IN (213);
```

`spatialite_gui` shows

```
SRID: 3068
Geometry type: MULTILINESTRING
#3 LINESTRINGs:
  1) 55 vertices
  2) 55 vertices
  3) 193 vertices

```

Here the result is:
* `MULTILINESTRING`
   * with 3 LINESTRINGs

      * I used `copy and paste` (**NOT** the `copy` button) to copy the `EWKT` text into an editor
         * this returns each POINT in **one** line (as apposed to the `copy` button which returns one line only)
      * there I confirmed, that for whatever reason, the same LINESTRING was being read in twice
         * 2 x **55** POINTS

---
2014-04-01: Mark Johnson, Berlin Germany

---