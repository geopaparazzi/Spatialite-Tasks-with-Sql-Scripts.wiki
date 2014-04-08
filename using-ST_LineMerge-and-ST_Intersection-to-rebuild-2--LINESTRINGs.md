While working on some older borders, two new LINESTRINGs were created from existing one, where the border had shifted west.
* the placement of the of the **Start/EndPoint** did not seem important at the time, since I assumed (wrongly) that both LINESTRINGs would be Merged later, since they were any valid until 1985.
   * unfortunately only for the southern portion would this be true
      * the northern would be valid until 2001
   * the 2 LINESTRINGs are the vertical blue LINE that can be seen 
* so we must merge these LINESTRINGS with [['ST_LineMerge'|What-is-the-difference-between-ST_Collect(LINESTRING)-and-ST_LineMerge(ST_Collect(LINESTRING))]] at the Intersection of the yellow horsontal LINESTRING, doing this with [['ST_Intersection'|ST_Intersects,ST_Intersection]]

 ![before ST_LineMerge and ST_Intersection](images/20140408.20140408.ST_Intersection.01.png)

---
2014-04-08: Mark Johnson, Berlin Germany

---