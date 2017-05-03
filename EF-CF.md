* [Using EFCF via Package Manager Console](#sqlce)
* [Model](#model)
* [SQL Server Compact](#sqlce)

---

Tutorial: http://www.entityframeworktutorial.net/code-first/entity-framework-code-first.aspx

## Using EFCF via Package Manager Console<a name="useefce"/>
```
1. enable-migrations
2. add-migration Initial
3. update-database

Auf gewisse Migration wechseln: Update-Database –TargetMigration: AddBlogUrl
Auf ganz leere Datenbank wechseln: Update-Database –TargetMigration: $InitialDatabase
```


## Model<a name="model"/>
Parent (Messung)
```csharp
public virtual ICollection<Temperatur> Messdaten { get; set; }
```

Child (Temperatur)
```csharp
public int? MessungID { get; set; }
public virtual Messung Messung { get; set; }
```

ApplicationDbContext
```csharp
    using System.Data.Entity;

    public class ApplicationDbContext : DbContext
    {
        public ApplicationDbContext()
            : base("DefaultConnection", throwIfV1Schema: false)
        {
        }
        
        public static ApplicationDbContext Create()
        {
            return new ApplicationDbContext();
        }

        public System.Data.Entity.DbSet<Temperatur> Temperaturs { get; set; }

        public System.Data.Entity.DbSet<Messung> Messungen { get; set; }
    }
```


## SQL Server Compact<a name="sqlce"/>
**Toolbox**

Install via Extensions and Updates in Visual Studio

SQLite / SQL Server Compact Toolbox: https://github.com/ErikEJ/SqlCeToolbox

**Install Provider**

`Install-Package EntityFramework.SqlServerCompact`

**Create Empty Database**

Right click in `SQL Server Compact Toolbox` on `Data Connections` and click `Add SQL Server Compact 4.0 Connection...`

**Connection String**

`<add name="DefaultConnection" connectionString="Data Source=|DataDirectory|\ImgGal.sdf" providerName="System.Data.SqlServerCe.4.0" />`