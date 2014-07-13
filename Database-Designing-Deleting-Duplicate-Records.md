There are many solutions as to how to `delete` duplicate records
* this, however, was the only one that worked for me in this situation
   *  [['Igor Tandetnik  --> You don't need a separate table at all. Try this: ' | http://sqlite.1065341.n5.nabble.com/Deleting-duplicate-records-td45658.html]]

[--> 'List of Sql-Commands'] (Home#commands) 

[--> 'List of Database Designing'] (Database-Designing-Index#themes) 

---

**Note**:
* with these types of commands, a `SELECT` version should always be used beforehand
   * many commands may work, but the results are not always as expected

---

* This `SELECT` will collect a result of an area I know well
   * and therefore can judge if it will bring the expected result

```sql
SELECT ROWID,* 
FROM
 temp_geometries
WHERE EXISTS
(
 SELECT 1 
 FROM
  temp_geometries AS temp_geometries_tmp_02
 WHERE 
 (
  -- compare if the geometries are the same (ST_Equals is NOT needed)
  (temp_geometries.soldner_segment = temp_geometries_tmp_02.soldner_segment) AND
  -- ignore duplicates from other data areas, we must retain these
  (temp_geometries.valid_since = temp_geometries_tmp_02.valid_since) AND
  -- check that the belongs_to logic is correct
  (temp_geometries.belongs_to_01=temp_geometries_tmp_02.belongs_to_02) OR
  (temp_geometries.belongs_to_02=temp_geometries_tmp_02.belongs_to_01) AND
  -- will delete the higher number - will not work the other way around
  (temp_geometries.rowid > temp_geometries_tmp_02.rowid)
 )
 GROUP BY temp_geometries_tmp_02.soldner_segment
)
AND (temp_geometries.belongs_to_01||','||temp_geometries.belongs_to_02 LIKE '%'||'1911000701'||'%');
```

**Amount of records beforehand**:
* `1187` 

---

This will delete the records:

```sql
DELETE
FROM
 temp_geometries
WHERE EXISTS
(
 SELECT 1 
 FROM
  temp_geometries AS temp_geometries_tmp_02
 WHERE 
 (
  -- compare if the geometries are the same (ST_Equals is NOT needed)
  (temp_geometries.soldner_segment = temp_geometries_tmp_02.soldner_segment) AND
  -- ignore duplicates from other data areas, we must retain these
  (temp_geometries.valid_since = temp_geometries_tmp_02.valid_since) AND
  -- check that the belongs_to logic is correct
  (temp_geometries.belongs_to_01=temp_geometries_tmp_02.belongs_to_02) OR
  (temp_geometries.belongs_to_02=temp_geometries_tmp_02.belongs_to_01) AND
  -- will delete the higher number - will not work the other way around
  (temp_geometries.rowid > temp_geometries_tmp_02.rowid)
 )
 GROUP BY temp_geometries_tmp_02.soldner_segment
);
```

**Amount of records afterwords**:
* `565` 

---

2014-04-22: Mark Johnson, Berlin Germany

---