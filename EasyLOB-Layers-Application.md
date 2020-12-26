## Contents

**:books: [EasyLOB Layers](https://github.com/EasyLOB/EasyLOB-1/wiki/EasyLOB-Layers)**

1. [AuditTrail](#audittrail)
1. [Data Models <=> DTOs Mapping](#data-models-<=>-dtos-mapping)
1. [Security](#security)
1. [Transactions](#transactions)

### Audit Trail

EasyLOB implements Audit Trail with custom classes, usually called from the Application Layer:

```csharp
namespace EasyLOB.Application
{
    public abstract class GenericApplication<TEntity> : IGenericApplication<TEntity>
        where TEntity : class, IZDataBase
    {
        public bool Update(ZOperationResult operationResult, TEntity entity, bool isTransaction = true)
        {
            try
            {
                if (IsUpdate(operationResult))
                {
                    if (UnitOfWork.BeginTransaction(operationResult, isTransaction))
                    {
                        string logOperation = "U";
                        bool isAuditTrail = AuditTrailManager.IsAuditTrail(UnitOfWork.Domain, Repository.Entity, logOperation);
                        TEntity entityBefore = null;
                        if (isAuditTrail)
                        {
                            entityBefore = Repository.GetById(entity.GetId());
                        }

                        if (Repository.Update(operationResult, entity))
                        {
                            if (UnitOfWork.Save(operationResult))
                            {
                                if (UnitOfWork.CommitTransaction(operationResult, isTransaction))
                                {
                                    if (isAuditTrail)
                                    {
                                        AuditTrailManager.AuditTrail(operationResult, UnitOfWork.Domain, Repository.Entity, logOperation, entityBefore, entity);
                                    }
                                }
                            }
                        }
                    }
                }
            }
            catch (Exception exception)
            {
                UnitOfWork.RollbackTransaction(operationResult, isTransaction);

                operationResult.ParseException(exception);
            }

            return operationResult.Ok;
        }
    }
}
```

```csharp
namespace EasyLOB.Application
{
    public abstract class GenericApplicationDTO<TEntityDTO, TEntity> : GenericApplication<TEntity>, IGenericApplicationDTO<TEntityDTO, TEntity>
        where TEntityDTO : class, IZDTOBase<TEntityDTO, TEntity>
        where TEntity : class, IZDataBase
    {
        public virtual bool Update(ZOperationResult operationResult, TEntityDTO entityDTO, bool isTransaction = true)
        {
            try
            {
                if (IsUpdate(operationResult))
                {
                    TEntity entity = (TEntity)entityDTO.ToData();

                    if (UnitOfWork.BeginTransaction(operationResult, isTransaction))
                    {
                        string logOperation = "U";
                        bool isAuditTrail = AuditTrailManager.IsAuditTrail(UnitOfWork.Domain, Repository.Entity, logOperation);
                        TEntity entityBefore = null;
                        if (isAuditTrail)
                        {
                            entityBefore = Repository.GetById(entity.GetId());
                        }

                        if (Repository.Update(operationResult, entity))
                        {
                            if (UnitOfWork.Save(operationResult))
                            {
                                if (UnitOfWork.CommitTransaction(operationResult, isTransaction))
                                {
                                    if (isAuditTrail)
                                    {
                                        AuditTrailManager.AuditTrail(operationResult, UnitOfWork.Domain, Repository.Entity, logOperation, entityBefore, entity);
                                    }
                                }
                            }
                        }
                    }

                    entityDTO = (TEntityDTO)Activator.CreateInstance(typeof(TEntityDTO), entity);
                }
            }
            catch (Exception exception)
            {
                UnitOfWork.RollbackTransaction(operationResult, isTransaction);

                operationResult.ParseException(exception);
            }

            return operationResult.Ok;
        }
    }
}
```

The "Web.config" or "App.config" configuration files have an entry to disable Audit Trail globally:

```xml
<configuration>
  <appSettings>
    <!-- !!! EasyLOB Audit Trail -->
    <add key="EasyLOB.AuditTrail" value="true" />
  </appSettings>
</configuration>
```

Audit Trail uses a database called "EasyLOBAuditTrail":

[Audit Trail Database Schema](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Schemas/EasyLOBAuditTrail-Schema.pdf)  

### Data Models <=> DTOs Mapping

The Generic Application Repository has two versions: for Data Models and for DTOs. Should you use DTOs (see code above) the Repository converts DTOs to Data Models.

### Security

Security may be enforced in many places, including Generic Application Repository (see IsUpdate() in the code above).

Security uses a database called "EasyLOBSecurity":

[Security Database Schema](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Schemas/EasyLOBSecurity-Schema.pdf)  

### Transactions

Transactions are also executed in the Application Layer (see code above). The "Web.config" or "App.config" configuration files have an entry to disable Audit Trail globally:

```xml
<configuration>
  <appSettings>
    <!-- !!! EasyLOB Transaction -->
    <add key="EasyLOB.Transaction" value="true" />
  </appSettings>
</configuration>
```

You may also disable Transaction locally setting the "isTransaction" parameter of the Generic Repository methods as "false".  
