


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
  (temp_geometries.soldner_segment = temp_geometries_tmp_02.soldner_segment) AND
  (temp_geometries.valid_since = temp_geometries_tmp_02.valid_since) AND
  (temp_geometries.belongs_to_01=temp_geometries_tmp_02.belongs_to_02) OR
  (temp_geometries.belongs_to_02=temp_geometries_tmp_02.belongs_to_01) AND
  (temp_geometries.rowid > temp_geometries_tmp_02.rowid)
 )
 GROUP BY temp_geometries_tmp_02.soldner_segment
)
AND (temp_geometries.belongs_to_01||','||temp_geometries.belongs_to_02 LIKE '%'||'1911000701'||'%');
```

**Amount of records beforehand**:
* `1187` 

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
  (temp_geometries.soldner_segment = temp_geometries_tmp_02.soldner_segment) AND
  (temp_geometries.valid_since = temp_geometries_tmp_02.valid_since) AND
  (temp_geometries.belongs_to_01=temp_geometries_tmp_02.belongs_to_02) OR
  (temp_geometries.belongs_to_02=temp_geometries_tmp_02.belongs_to_01) AND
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