## Contents

**:computer: [EasyLOB Applications](https://github.com/EasyLOB/EasyLOB-1/wiki/EasyLOB-Applications)**

1. [Application Core](#application-core)
1. [Persistence](#persistence)
1. [Application](#application)
1. [Service](#service)
1. [Presentation](#presentation)

EasyLOB Applications are organized in Projects by Layer, like Chinook Demo Application  below:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Solution.Chinook.png)

### Application Core

**Application Core Layer** contains "Data" Projects and Application Projects not related to Business (Domain) Tasks. Usually you have just one "Data" project, (for instance "Chinook.Data"), but if you want to use OData it is necesxsary to have a separeted "DTO" Project, and as consequence a separated "View Model" Project.

### Persistence

**Persistence Layer** contains "Persistence" Projects, with the application Persistence Technology specific code. Defining application specific Interfaces, Unit of Work and Repository Classes is mandatory to resolve Dependency Injection correctly. Below you find the code related to Entity Framework technology:

```csharp
// Unit Of Work Interface

using EasyLOB.Persistence;

namespace Chinook.Persistence
{
    public interface IChinookUnitOfWork : IUnitOfWork
    {
    }
}

// Repository Interface

using EasyLOB.Data;
using EasyLOB.Persistence;

namespace Chinook.Persistence
{
    public interface IChinookGenericRepository<TEntity> : IGenericRepository<TEntity>
        where TEntity : class, IZDataBase
    {
    }
}
```

```csharp
// EF Unit of Work Class

using EasyLOB.Persistence;

namespace Chinook.Persistence
{
    public class ChinookUnitOfWorkEF : UnitOfWorkEF, IChinookUnitOfWork
    {
        #region Methods

        public ChinookUnitOfWorkEF()
            : base(new ChinookDbContext()) // Chinook Database
        {
            _name = "Chinook"; // Chinook Database

            //ChinookDbContext context = (ChinookDbContext)base.Context;
        }

        public override IGenericRepository<TEntity> GetRepository<TEntity>()
        {
            if (!Repositories.Keys.Contains(typeof(TEntity)))
            {
                var repository = new ChinookGenericRepositoryEF<TEntity>(this);
                Repositories.Add(typeof(TEntity), repository);
            }

            return Repositories[typeof(TEntity)] as IGenericRepository<TEntity>;
        }

        #endregion Methods
    }
}

// EF Repository Class

using EasyLOB.Data;
using EasyLOB.Persistence;

namespace Chinook.Persistence
{
    public class ChinookGenericRepositoryEF<TEntity> : GenericRepositoryEF<TEntity>, IChinookGenericRepository<TEntity>
        where TEntity : class, IZDataBase
    {
        #region Methods

        public ChinookGenericRepositoryEF(IUnitOfWork unitOfWork)
            : base(unitOfWork)
        {
            _context = (unitOfWork as ChinookUnitOfWorkEF).Context;
        }

        #endregion Methods
    }
}
```

### Application

**Application Layer** contains "Application" Projects with the Generic Application Repository and Application Custom Class Libraries related to Business (Domain) Tasks:

* **Generic Application Repository** is used to access the Persistence Layer Generic Repository, implementing Audit Trail, Transactions and Data Model <=> DTO Conversion, removing this code from Presentation/Service Layer and allowing code reuse. Below you find the code related to Entity Framework technology:

```csharp
// Generic Application Repositoty Interface

using EasyLOB.Application;
using EasyLOB.Data;

namespace Chinook.Application
{
    public interface IChinookGenericApplicationDTO<TEntityDTO, TEntity> : IGenericApplicationDTO<TEntityDTO, TEntity>
        where TEntityDTO : class, IZDTOBase<TEntityDTO, TEntity>
        where TEntity : class, IZDataBase
    {
    }
}
```

```csharp
// Generic Application Repositoty Class

using Chinook.Persistence;
using EasyLOB.Application;
using EasyLOB.AuditTrail;
using EasyLOB.Data;
using EasyLOB.Log;

namespace Chinook.Application
{
    public class ChinookGenericApplicationDTO<TEntityDTO, TEntity> : GenericApplicationDTO<TEntityDTO, TEntity>, IChinookGenericApplicationDTO<TEntityDTO, TEntity>
        where TEntityDTO : class, IZDTOBase<TEntityDTO, TEntity>
        where TEntity : class, IZDataBase
    {
        public ChinookGenericApplicationDTO(IChinookUnitOfWork unitOfWork, IAuditTrailManager auditTrailManager, ILogManager logManager)
            : base(unitOfWork, auditTrailManager, logManager)
        {
        }
    }
}
```

### Service

**Service Layer** contains "root" applications for Services, like:

* ASP.NET Web API REST
* ASP.NET Web API OData
* ASP.NET Web Services
* Console Applications (Windows Tasks)
* Windows Services

**Service Layer** needs "Web.config" and "App.Config" configuration files and Dependency Injection (DI) definitions. The DI definitions can be found inside the "EasyLOB" directory and sub-folders.

### Presentation

**Application Layer** contains "root" applications for UI Applications, like:

* ASP.NET MVC
* ASP.NET MVC AJAX
* Console Applications

**Application Layer** needs "Web.config" and "App.Config" configuration files and Dependency Injection (DI) definitions. The DI definitions can be found inside the "EasyLOB" directory and sub-folders.
