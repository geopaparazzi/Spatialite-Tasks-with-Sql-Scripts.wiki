What could be the cause(es) of a ST_Collect(LINESTRING) not creating a valid POLYGON?
* to understand why the creation of a POLYGON from LINESTRINGs fail
   * it is important to fully understand what a valid POLYGON is considered to be

Some of these conditions are:
* the `ExternalRing` of a POLYGON must be
   * closed 
      * the `Start/EndPoint` **MUST** be the same
   * the LINESTRING of the `ExternalRing`
      * must **NOT** overlap itself
* for possible `InternalRing`s of a POLYGON
   * the same rules apply
      * not only with themselves, but also with the `ExternalRing`

---
2014-04-01: Mark Johnson, Berlin Germany

---