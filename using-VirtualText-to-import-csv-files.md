[<-- 'List of Sql-Commands'] (Home#commands) 

---
Original Documentation [[`Performing SQL queries directly on CSV or TXT-tab files`|http://www.gaia-gis.it/spatialite-2.3.1/spatialite-tutorial-2.3.1.html#t7]] 
   * USING VirtualText(text_file_pathname, charset_encoding, first_line_contains_column_names [, decimal_separator , text_separator, field_separator ] )
      * `text_file_pathname`
         * in a sql-script, when called in the same directory as the source file
            * no path is needed
            * **however** when reading the table with `spatialite_gui`
               * the application will fail, this giving the full path is wise
      * `charset_encoding`
         * `CP1252` [default]
         * `UTF-8` 
      * `first_line_contains_column_names`
         * `0` no, first line will be treated as data
         * `1` yes [default]
      * `decimal_separator` **optional**
         * `POINT` [default]
         * `COMMA` 
      * `text_separator` **optional**
         * `DOUBLEQUOTE` [default]
         * `SINGLEQUOTE`
         * `NONE`
      * `field_separator` **optional**
         * `TAB` [default]
         * `','`,`';'`,`'#'` or any other character not used in the csv file

--
**Note**
* when the command has been completed
   * no data has been stored in the database
   * the data **has** been read in
      * so if any changes have been made in the original file
         * `spatialite_gui` must be restarted to view the changes
* you are not allowed to perform any `DELETE`, `INSERT` or `UPDATE` commands
* I always set the last field as a `csv_check`
   * with the following (unix) command
      * you can easily check if the data is complete:
         * `cat plz_amt_import.csv | cut -d'#' -f8`
            * assuming you have **8**  fields `-f8` will list the last field
               * which in my case has **csv_check** 

---
**Sample Data** `plz_amt_import.csv`
```csv
source_date#id_plz#id_street#plz_text#plz_addr#id_street_nr#ewkt#csv_check
"1873-03-25"#0#41644#"SW 1"#"Krausenstraße 42"#0#"SRID=3068;POINT(24657.16 20324.85)"#"csv_check"
"1873-03-25"#0#42069#"C 2"#"Neue Schönhauser Straße 2"#277652#""#"csv_check"
"1873-03-25"#0#42143#"N 3"#"Oranienburger Straße 35"#0#"SRID=3068;POINT(24197.82 22034.15)"#"csv_check"
"1873-03-25"#0#16233#"N 4"#"Stettiner-Eisenbahnhof, Invalidenstraße 26"#0#"SRID=3068;POINT(23787.12 22751.90)"#"csv_check"
"1873-03-25"#0#16233#"NW 5"#"Hamburger-Eisenbahnhof, Invalidenstraße 50-51"#0#"SRID=3068;POINT(22815.0 22373.5)"#"csv_check"
"1873-03-25"#0#44804#"NW 6"#"Louisenstraße 22"#0#"SRID=3068;POINT(23336.54 21496.98)"#"csv_check"
```

* field: `id_street_nr`
   * when `empty`
      * field will be ignored
   * when `0`
      * field: `ewkt`
         * will be used to set the `POINT`
   * otherwise the value will be used as the `id` that contains a POINT

---
2014-06-24: Mark Johnson, Berlin Germany

---