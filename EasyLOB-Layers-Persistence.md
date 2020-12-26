## Contents

**:books: [EasyLOB Layers](https://github.com/EasyLOB/EasyLOB-1/wiki/EasyLOB-Layers)**

1. [Logging](#logging)
    - [Entity Framework Logging](#entity-framework-logging)
    - [NHibernate Logging](#nhibernate-logging)
1. [NoSQL DBMS](#nosql-dbms)

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Architecture.EasyLOB.Persistence.png)

### Logging

#### Entity Framework Logging

**EF5 backwards**

In former versions of Entity Framework you can set the Logging method as a property of "DbContext.Database". EasyLOB offers two options os Logging engines for this, File and NLog, using the "EntityFrameworkHelper" Class. It must be set during the "DbContext" creation.

```
C:\GitHub\EasyLOB-Chinook\Chinook.PersistenceEntityFramework\ChinookDbContext.cs
```

```csharp
public partial class ChinookDbContext : DbContext
{
    private void Setup()
    {
        Configuration.LazyLoadingEnabled = false;
        Configuration.ProxyCreationEnabled = false;

        Database.Log = null;
        //Database.Log = Console.Write;
        //Database.Log = log => EntityFrameworkHelper.Log(log, ZLibrary.ZDatabaseLogger.File);
        //Database.Log = log => EntityFrameworkHelper.Log(log, ZLibrary.ZDatabaseLogger.NLog);
    }
}
```

**EF6 onwards**

[Logging and Intercepting Database Operations (EF6 onwards)](https://msdn.microsoft.com/en-us/data/dn469464.aspx)

Starting with Entity Framework 6 there is new option for Logging: DbInterception. You just set it in any point of your code:

```csharp
DbInterception.Add(new NLogCommandInterceptor());
```

EasyLOB implements "DbInterceptor" using NLog Logging:

```csharp
public class NLogCommandInterceptor : IDbCommandInterceptor
{
    #region Properties

    private static ILogManager LogManager { get { return new LogManagerNLog(); } }

    #endregion Properties

    #region Methods

    public void NonQueryExecuting(DbCommand command, DbCommandInterceptionContext<int> interceptionContext)
    {
        LogIfNonAsync(command, interceptionContext);
    }
    
    ...

    #endregion Methods
}
```

#### NHibernate Logging

EasyLOB currently does not implement Logging for NHibernate.

### NoSQL DBMS

EasyLOB supports **MongoDB**, **RavenDB** and **Redis** NoSQL DBMSs. Besides the normal SCRUD operations, EasyLOB implements the following features:

**1. Identity (Sequence)**

NoSQL DBMSS implement sequences in different ways. EasyLOB supports them in the "GetSequence" and "SetSequence" methods of the Persistence Layer Generic Repository. Below you find the final schema for the Chinook Database for the three NoSQL DBMSs:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Chinook.MongoDB.png)

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Chinook.RavenDB.png)

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Chinook.Redis.png)

**2. Client-side Joins**

NoSQL DBMS do not have Server-side Joins. So, for instance, you will not be able to bring the Artist Name of an Album: all the Joins must be executed client-side, record-by-record. EasyLOB performs it automatically in the "Join" method of the custom Persistence Layer Repository, for a limited number of records, usually 10:

```csharp
public abstract class GenericRepositoryMongoDB<TEntity> : IGenericRepository<TEntity>
    where TEntity : class, IZDataBase
{
    public virtual int Joins
    {
        get { return 10; }
    }
        
    public virtual IEnumerable<TEntity> Select(Expression<Func<TEntity, bool>> where = null,
        Func<IQueryable<TEntity>, IOrderedQueryable<TEntity>> orderBy = null,
        int? skip = null,
        int? take = null,
        List<Expression<Func<TEntity, object>>> associations = null)
    {
        ...

        IEnumerable<TEntity> enumerable = query.ToList<TEntity>();
        Join(enumerable);

        return enumerable;
    }

    public virtual IEnumerable<TEntity> Select(string where = null,
        object[] args = null,
        string orderBy = null,
        int? skip = null,
        int? take = null,
        string[] associations = null)
    {
        ...
        
        IEnumerable<TEntity> enumerable = query.ToList<TEntity>();
        Join(enumerable);

        return enumerable;
    }

    public virtual void Join(TEntity entity)
    {
    }
        
    public virtual void Join(IEnumerable<TEntity> enumerable)
    {
        if (enumerable != null)
        {
            int items = 0;
            foreach (TEntity entity in enumerable)
            {
                Join(entity); // ChinookAlbumRepositoryMongoDB.Join(Album)

                if (++items >= Joins)
                {
                    break;
                }
            }
        }
    }    
}
```

```csharp
public class ChinookAlbumRepositoryMongoDB : ChinookGenericRepositoryMongoDB<Album>
{
    public override void Join(Album album)
    {
        if (album != null)
        {
            album.Artist = UnitOfWork.GetRepository<Artist>().GetById(album.ArtistId);
        }
    }
}
```
