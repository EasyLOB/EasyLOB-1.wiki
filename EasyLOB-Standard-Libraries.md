## Contents

1. [EasyLOB Library](#easylob-library)
1. [Data Library](#data-library)
1. [Persistence Library](#persistence-library)
    - [Configuration](#configuration)
    - [ORM - Entity Framework](#orm---entity-framework)
    - [ORM - NHibernate](#orm---nhibernate)
    - [Micro ORM - LINQ to DB](#micro-orm---linq-to-db)
    - [NoSQL - MongoDB](#nosql---mongodb)
    - [NoSQL - RavenDB](#nosql---ravendb)
    - [NoSQL - Redis](#nosql---redis)
    - [OData](#odata)
    - [ADO.NET](#ado.net)
1. [Application Library](#application-library)
1. [Extensions Library](#extensions-library)
1. [Audit Trail Library](#audit-trail-library)
1. [Log Library](#log-library)
1. [Security Library](#security-library)

### EasyLOB Library

**EasyLOB Library** implements a lot of usefull Interfaces, Classes and Resources used throughout EasyLOB Libraries and Applications. Two of them are worth to mention:

* **LibraryHelper**, a static Class with a lot of common methods.
* **ZOperationResult**, a Class used to return operation results from methods, Views and Web API remote calls. It is necessary to create a standard way of dealing with Exceptions and Errors.

### Data Library

**Data Library** implements the Interfaces and Base Classes of all Models used by EasyLOB:

* **Data Models** used in the Persistence  Layer.
* **Data Transfer Objects (DTOs)** used to transfer data between layers.
* **View Models** used by Presentation Layer for MVC Applications.

### Persistence Library

**Persistence Library** implements the Unit of Work and Repository Interfaces and Base Classes, using the following technologies:

* ORM
  * Entity Framework
  * NHibernate
* Micro ORM
  * LINQ to DB
* No SQL
  * MongoDB
  * RavenDB
  * Redis
* OData

There are only 3 requirements to include any Persistence Technology (or DBMS API) in EasyLOB:

* .NET Driver.
* LINQ support.
* Code or Fluent Mapping (if necessary), so that Data Models can be shared by any Technology, without the need of Data Annotations.

### Configuration

EasyLOB supports standard "ConnectionsStrings" configurations besides using some custom "AppSettings" configurations for NoSQL DBMSs and ADO.NET. Below you find the "Web.config" or "App.config" Persistence related configuration:

```xml
<configuration>
  <configSections>
    <!-- For more information on Entity Framework configuration, visit http://go.microsoft.com/fwlink/?LinkID=237468 -->
    <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <appSettings>
    <!-- !!! EasyLOB Data -->
    <add key="AdoNet.RecordsBySearch" value="10" />
    <add key="AdoNet.SequencePrefix" value="" />
    <!-- !!! EasyLOB MongoDB -->
    <add key="MongoDB.Chinook.Url" value="mongodb://localhost" />
    <add key="MongoDB.Chinook.Database" value="Chinook" />
    <add key="MongoDB.Sequence.Url" value="mongodb://localhost" />
    <add key="MongoDB.Sequence.Database" value="Chinook" />
    <!-- !!! EasyLOB OData -->
    <add key="OData.Chinook" value="http://localhost:65014" />
    <!-- !!! EasyLOB RavenDB -->
    <add key="RavenDB.Chinook.Url" value="http://localhost:8080" />
    <add key="RavenDB.Chinook.Database" value="Chinook" />
    <!-- !!! EasyLOB Redis -->
    <add key="Redis.Chinook" value="localhost" />
  </appSettings>
  <connectionStrings>
    <!-- !!! MySQL -->
    <!--
    <add name="Chinook" connectionString="Data Source=localhost;Database=chinook;User ID=root;Password=P@ssw0rd" providerName="MySql.Data.MySqlClient" />
    <add name="AuditTrail" connectionString="Data Source=localhost;Database=audittrail;User ID=root;Password=P@ssw0rd" providerName="MySql.Data.MySqlClient" />
    <add name="Identity" connectionString="Data Source=localhost;Database=securityidentity;User ID=root;Password=P@ssw0rd" providerName="MySql.Data.MySqlClient" />  
    <add name="Security" connectionString="Data Source=localhost;Database=securityidentity;User ID=root;Password=P@ssw0rd" providerName="MySql.Data.MySqlClient" />
    -->
    <!-- !!! SQL Server -->
    <add name="Chinook" connectionString="Data Source=.;Initial Catalog=Chinook;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
    <add name="AuditTrail" connectionString="Data Source=.;Initial Catalog=AuditTrail;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
    <add name="Identity" connectionString="Data Source=.;Initial Catalog=SecurityIdentity;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
    <add name="Security" connectionString="Data Source=.;Initial Catalog=SecurityIdentity;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
    <!-- !!! SQLite -->
    <!--
    <add name="Chinook" connectionString="Data Source=C:/SQLite/Chinook.sqlite" providerName="System.Data.SQLite" />
    <add name="AuditTrail" connectionString="Data Source=C:/SQLite/AuditTrail.sqlite" providerName="System.Data.SQLite" />
    -->
  </connectionStrings>
  <entityFramework>
    <defaultConnectionFactory type="System.Data.Entity.Infrastructure.LocalDbConnectionFactory, EntityFramework">
      <parameters>
        <parameter value="mssqllocaldb" />
      </parameters>
    </defaultConnectionFactory>
    <providers>
      <!-- !!! MySQL -->
      <provider invariantName="MySql.Data.MySqlClient" type="MySql.Data.MySqlClient.MySqlProviderServices, MySql.Data.Entity.EF6, Version=6.9.8.0, Culture=neutral, PublicKeyToken=c5687fc88969c44d" />
      <!-- !!! SQL Server -->
      <provider invariantName="System.Data.SqlClient" type="System.Data.Entity.SqlServer.SqlProviderServices, EntityFramework.SqlServer" />
      <!-- !!! SQLite -->
      <provider invariantName="System.Data.SQLite" type="System.Data.SQLite.EF6.SQLiteProviderServices, System.Data.SQLite.EF6" />
    </providers>
  </entityFramework>
  <system.data>
    <DbProviderFactories>
      <!-- !!! MySQL -->
      <remove invariant="MySql.Data.MySqlClient" />
      <add name="MySQL Data Provider" invariant="MySql.Data.MySqlClient" description=".Net Framework Data Provider for MySQL" type="MySql.Data.MySqlClient.MySqlClientFactory, MySql.Data, Version=6.9.8.0, Culture=neutral, PublicKeyToken=c5687fc88969c44d" />
      <remove invariant="System.Data.SQLite.EF6" />
      <!-- !!! SQLite-->
      <add name="SQLite Data Provider (Entity Framework 6)" invariant="System.Data.SQLite.EF6" description=".NET Framework Data Provider for SQLite (Entity Framework 6)" type="System.Data.SQLite.EF6.SQLiteProviderFactory, System.Data.SQLite.EF6" />
    <remove invariant="System.Data.SQLite" /><add name="SQLite Data Provider" invariant="System.Data.SQLite" description=".NET Framework Data Provider for SQLite" type="System.Data.SQLite.SQLiteFactory, System.Data.SQLite" /></DbProviderFactories>
  </system.data>
</configuration>
```

#### ORM - Entity Framework

**EntityFramework** depends only on "ConnectionString" configurations and standard EF configurations.

#### ORM - NHibernate

**NHibernate** depends only on "ConnectionString" configurations.

#### Micro ORM - LINQ to DB

**LINQ to DB** depends only on "ConnectionString" configurations.

#### NoSQL - MongoDB

**MongoDB** depends on "MongoDB.*" "AppSettings".

#### NoSQL - RavenDB

**RavenDB** depends on "RavenDB.*" "AppSettings".

#### NoSQL- Redis

**Redis** depends on "Redis.*" "AppSettings".

#### OData

EasyLOB implements an **OData** Persistence Class Library, shown in the "ChinookODataClient" Solution. This implementantion needs DTO Classes based on OData. So if you want to use this feature is necessary to create a separate project for DTO Classes like you see in "Chinook.Data.DTO" Project.

**OData** depends on "OData.*" "AppSettings".

#### ADO.NET

EasyLOB implements an **ADO.NET** Library, very usefull for legacy systems migration.

**ADO.NET** depends on "ConnectionString" configurations and "AdoNet.*" "AppSettings" configurations.

### Application Library

Contains the Generic Application Repositories. A Generic Application Repository is important for two reasons: Separation of Concerns and Data Conversion. It implements the following functionalities:

* Audit Trail
* Data Conversion: Data Models <=> DTOs (Data Transfer Objects)
* Log
* Security
* Transactions

The Presentation or Service layer code could access directly the Persistence code, but you would have to include the Audit Trail, Data Conversion, Log, Security and Transaction logic in your Presentation layer: something not aligned with the layers Separation of Concerns concept. So, the Generic Application Repository implements them.

Data Models or DTOs may be used to transfer data between Presentation/Service and Application Layer. Presentation layer uses DTOs, so a conversion would be necessary if you do not use the Generic Application Repository. Below you find the code for the Create operation implemented by the Generic Application Repository for DTOs:

```csharp
public virtual bool Create(ZOperationResult operationResult, TEntityDTO entityDTO, bool isTransaction = true)
{
    try
    {
        if (IsCreate(operationResult))
        {
            TEntity entity = (TEntity)entityDTO.ToData();

            if (UnitOfWork.BeginTransaction(operationResult, isTransaction))
            {
                if (Repository.Create(operationResult, entity))
                {
                    if (UnitOfWork.Save(operationResult))
                    {
                        if (UnitOfWork.CommitTransaction(operationResult, isTransaction))
                        {
                            entityDTO = (TEntityDTO)Activator.CreateInstance(typeof(TEntityDTO), entity);

                            string logOperation = "C";
                            AuditTrailManager.AuditTrail(operationResult, logOperation, UnitOfWork.Name, Repository.Name, null, entity);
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
```

### Audit Trail Library

**Audit Trail** defines the classes responsible for Auditing the application. It follows the same standards of a normal EasyLOB Applications with classes for all layers. There are two classes available for Dependency Injection:

* **AuditTrailManagerMock** is a mock class that does nothing.
* **AuditTrailManager** implements Audit Trailing using Entity Framework or NHibernate (defined by Dependency Injection).

**Audit Trail** SCRUD implementation follows the same standards of a normal EasyLOB Applications with classes for all layers.

#### Log Library

**Log** defines the classes responsible for Logging the application. There are two classes available for Dependency Injection:

* **LogManagerMock** is a mock class that does nothing.
* **LogManager** implements Logging using NLog.

### Security Library

**Security** defines the classes responsible for Securityging the application. There are two classes available for Dependency Injection:

* **SecurityManagerMock** is a mock class that does nothing.
* **SecurityManager** implements Security.

**Security** implements Authentication and Authorization:

* **Authentication** is based on ASP.NET Identity, using Entity Framework or NHibernate as Persistence Layer. Chose one of them just referencing the appropriate Libraries.

* **Authorization** uses a custom Activity Based Authorization (ABA) database defined by EasyLOB.

**Security** SCRUD implementation follows the same standards of a normal EasyLOB Applications with classes for all layers. There are two technologies available for Dependency Injection:

* Entity Framework
* NHibernate
