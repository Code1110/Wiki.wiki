# Working with dates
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
```

Only select specific part of a date:
```sql
select DATEPART(yyyy, '2015-01-13')  -- 2015
select DATEPART(m, '2015-01-13')  -- 01
select DATEPART(d, '2015-01-13')  -- 13
```

#Data manipulation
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

#Collation
Die Collation definiert den zu verwendenden Zeichensatz. Sie kann auf folgenden Ebenen definiert werden:

* Datenbankserver
* Datenbank
* Attribut

Im Namen der Collation sind folgende Kürzel enthalten:
