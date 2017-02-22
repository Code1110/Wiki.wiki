##Using EFCF via Package Manager Console
```
1. enable-migrations
2. add-migration Initial
3. update-database

Auf gewisse Migration wechseln: Update-Database –TargetMigration: AddBlogUrl
Auf ganz leere Datenbank wechseln: Update-Database –TargetMigration: $InitialDatabase
```

##SQL Server Compact
**Toolbox**

Install via Extensions and Updates in Visual Studio

SQLite / SQL Server Compact Toolbox: https://github.com/ErikEJ/SqlCeToolbox

**Install Provider**

`Install-Package EntityFramework.SqlServerCompact`

**Create Empty Database**

Right click in `SQL Server Compact Toolbox` on `Data Connections` and click `Add SQL Server Compact 4.0 Connection...`

**Connection String**

`<add name="DefaultConnection" connectionString="Data Source=|DataDirectory|\ImgGal.sdf" providerName="System.Data.SqlServerCe.4.0" />`