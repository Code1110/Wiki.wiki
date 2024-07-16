* [Working with dates](#workwithdates)
* [Data manipulation](#dataman)
* [Collation](#collation)
* [Text suchen in Views und Stored Procedures](#textstorproc)
* [Kriterien auf OUTER JOIN-Tabelle anwenden](#critoutjoin)
* [Transaktionslog leeren](#translog)
* [Get all fields from all tables](#allfieldsfromtables)
* [Find Overlapping (Conflicting) Date Ranges](#conflictingRanges)
* [SELECT for JSON](#selectforjson)

##  Working with dates<a name="workwithdates"/>
There is no TO_DATE() function in SQL Server. Equivalent functions are CAST() and CONVERT(). 

Where CONVERT() is more rich function and mostly used to get different styles of datetime data.
* Oracle: `SELECT to_date('01-JAN-2009') FROM dual`
* SQL Server: `SELECT CAST('01-JAN-2009' AS DATETIME)`
* Or you can use `SELECT CONVERT(DATETIME,'01/JAN/2009')`


To get output in different formats you can use CONVERT() function as follow.

```sql
DECLARE @MyDate DATETIME
SELECT @MyDate = '01/JAN/09'
SELECT CONVERT(VARCHAR(20),@MyDate,106)
```


106 is style number. Get top 20 commonly used datetime formats [here](http://connectsql.blogspot.com/2011/02/sql-server-20-most-commonly-used.html)

Example for WHERE:
```sql
WHERE ANMDAT < CONVERT(DATETIME, '31.12.2014', 104)
```

Calculating with dates:
```sql
-- Syntax: DATEADD (datepart , number , date )
-- GETDATE() = Aktuelles Datum ermitteln.
SELECT DATEADD(year, -1, GETDATE())
```

Format a date:
```sql
SELECT CONVERT(VARCHAR(20),GETDATE(),104)
-- Returns: 13.01.2015

SELECT CONVERT(VARCHAR(20),GETDATE(),108)
-- Returns: 07:06:00
```

Only select specific part of a date:
```sql
select DATEPART(yyyy, '2015-01-13')  -- 2015
select DATEPART(m, '2015-01-13')  -- 01
select DATEPART(d, '2015-01-13')  -- 13
```

Convert to a date:
```sql
SELECT CONVERT(DATETIME, CONVERT(VARCHAR(20), 20240412, 112), 112)
```

## Data manipulation<a name="dataman"/>
An example:
```sql
SELECT 'x' + REPLACE(UPPER(RTRIM(LTRIM(' Hans '))), '$', '') + 'x'
```

SUBSTRING and LEN:
```sql
-- SUBSTRING ( expression ,start , length )
 
select SUBSTRING('Hans', 2, 2)
-- Gibt 'an'
 
select LEN('Hans')
-- Gibt 4
```

## Collation<a name="collation"/>
Die Collation definiert den zu verwendenden Zeichensatz. Sie kann auf folgenden Ebenen definiert werden:

* Datenbankserver
* Datenbank
* Attribut

Im Namen der Collation sind folgende Kürzel enthalten:

Kürzel | Bedeutung
--- | ---
100 | Das Kürzel 100 bedeutet, dass der Zeichensatz eine grössere Auswahl an Zeichen zur Verfügung stellt. Die Zeichensätze mit "100" im Namen wurden später eingeführt.
CS / CI | **Case Sensitive:** A != a, **Case Insensitive:** A == a
AS / AI | **Accent Sensitive:** a != ä, **Accent Insensitive:** a == ä
KS | **Kana Sensitive:** Wird nur für Japanisch verwendet. Hiragana- und Katakana Zeichen werden unterschiedlich behandelt.
WS | **Width Sensitive:** Wenn aktiv (also Sensitive), wird das gleichen Zeichen in Unicode und in Nicht-Unicode nicht als gleiches Zeichen behandelt.
SQL | Ist aus Kompatibilitätsgründen zu SQL Server bis und mit Version 2005 vorhanden.
BIN | ?
BIN2 | ?

Siehe auch (http://www.dbi-services.com/index.php/blog/entry/collation-changes-in-microsoft-sql-server-are-not-that-simple)

Die Collation kann auch direkt im JOIN angegeben werden:

```sql
--
-- Auf der DB eingestellt ist: "Latin1_General_CI_AI"
--
--
-- Findet "Denée" NICHT:
--
SELECT * FROM
GeoPC_WO_Places
WHERE locality='Denee' COLLATE Latin1_General_CI_AS
--
-- Findet "Denée":
--
SELECT * FROM
GeoPC_WO_Places
WHERE locality='Denee'
```

## Text suchen in Views und Stored Procedures<a name="textstorproc"/>
```sql
SELECT DISTINCT o.name AS Object_Name,o.type_desc
FROM sys.sql_modules m
INNER JOIN sys.objects o
ON m.object_id=o.object_id
WHERE m.definition Like '%CASE WHEN a.TBE%'
```

## Kriterien auf OUTER JOIN-Tabelle anwenden<a name="critoutjoin"/>
Im nachfolgenden Beispiel wird aufgezeigt, wie Kriterien auf die Tabelle im JOIN angewendet werden können:
```sql
select t1.*
from t1
left outer join t2 on t1.ID = t2.ID  -- alles aus t1 und nur übereinstimmende aus t2
and t2.ADRESSART = 'MAIN' -- Zusatzkriterium für t2
and t2.GUELTIGBIS is null -- Zusatzkriterium für t2
where t1.EINWOHNER_CD='E'
and t2.ID is null -- alles aus t1, wo keine übereinstimmenden in t2
```

## Transaktionslog leeren<a name="translog"/>
1. Recovery Mode auf Simple einstellen
2. Tasks/Shrink/Files
3. File type: Log / OK

## Get all fields from all tables<a name="allfieldsfromtables"/>
```sql
SELECT [INFORMATION_SCHEMA].[COLUMNS].[TABLE_NAME]
      ,[COLUMN_NAME]
      ,[ORDINAL_POSITION]
      ,[COLUMN_DEFAULT]
      ,[IS_NULLABLE]
      ,[DATA_TYPE]
      ,[CHARACTER_MAXIMUM_LENGTH]
      ,[CHARACTER_OCTET_LENGTH]
      ,[NUMERIC_PRECISION]
      ,[NUMERIC_PRECISION_RADIX]
      ,[NUMERIC_SCALE]
      ,[DATETIME_PRECISION]
FROM [INFORMATION_SCHEMA].[COLUMNS]
INNER JOIN [INFORMATION_SCHEMA].[TABLES] ON [INFORMATION_SCHEMA].[COLUMNS].[TABLE_NAME] = [INFORMATION_SCHEMA].[TABLES].[TABLE_NAME]
WHERE TABLE_TYPE='BASE TABLE'
ORDER BY [INFORMATION_SCHEMA].[COLUMNS].[TABLE_NAME], COLUMN_NAME
```

## Find Overlapping (Conflicting) Date Ranges<a name="conflictingRanges"/>
```sql
-- === Date Range Query for Exclusive End Dates ===
-- 1.1) select date ranges that lie outside [d1, d2) (d2 and end_date are exclusive)
SELECT * FROM <table> WHERE @d2 <= start_date OR  end_date <= @d1

-- 1.2) select date ranges that overlap [d1, d2) (d2 and end_date are exclusive)
SELECT * FROM <table> WHERE @d2 >  start_date AND end_date >  @d1

-- === Date Range Query for Inclusive End Dates ===
-- 2.1) select date ranges that lie outside [d1, d2] (d2 and end_date are inclusive)
SELECT * FROM <table> WHERE @d2 <  start_date OR  end_date <  @d1

-- 2.2) select date ranges that overlap [d1, d2] (d2 and end_date are inclusive)
SELECT * FROM <table> WHERE @d2 >= start_date AND end_date >= @d1
```
http://salman-w.blogspot.ch/2012/06/sql-query-overlapping-date-ranges.html

## SELECT for JSON<a name="selectforjson"/>
```sql
  SELECT *
  FROM myTable
  WHERE myId=196563
  FOR JSON AUTO
```