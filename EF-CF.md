* [Using EFCF via Package Manager Console](#sqlce)
* [Model](#model)
* [SQL Server Compact](#sqlce)
* [.NET Core (MySQL)](#netcoremysql)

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

## .NET Core (MySQL)<a name="netcoremysql"/>

Add this to csproj:

```
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="2.0.1" />
    <PackageReference Include="Pomelo.EntityFrameworkCore.MySql" Version="2.0.1" />
  </ItemGroup>
```

**DB First**

```
Scaffold-DbContext "Server=127.0.0.1;Port=6603;User Id=root;Password=pwd;Database=mysql" "Pomelo.EntityFrameworkCore.MySql" -OutputDir Model
```

**Code First**

1. Create Model
2. Add DbContext:

```
    public class ApplicationDbContext : DbContext
    {
        public virtual DbSet<Person> Personen { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            if (!optionsBuilder.IsConfigured)
            {
                optionsBuilder.UseMySql("Server=127.0.0.1;Port=6603;User Id=root;Password=pwd;Database=waledb");
            }
        }
    }
```

3. Run:

```
add-migration Initial
update-database
```

4. List all commands:

```
get-help entityFramework
```

5. Unapply Migrations
* https://stackoverflow.com/a/55323154/5016720