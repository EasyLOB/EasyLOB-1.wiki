## Contents

**:shoe: [Step-by-Step Northwind Contents](https://github.com/EasyLOB/EasyLOB-1/wiki/Step-by-Step)**

1. [Application Core Layer](#application-core-layer)
    - [1.1. Northwind.Data](#11-northwinddata)
1. [Persistence Layer](#persistence-layer)
    - [2.1. Northwind.Persistence](#21-northwindpersistence)
    - [2.2. Northwind.PersistenceEntityFramework](#22-northwindpersistenceentityframework)
    - [2.3. Northwind.PersistenceNHibernate](#23-northwindpersistencenhibernate)
    - [2.4. Northwind.PersistenceLINQ2DB](#24-northwindpersistencelinq2db)
    - [2.5. Northwind.PersistenceMongoDB](#25-northwindpersistencemongodb)
    - [2.6. Northwind.PersistenceRavenDB](#26-northwindpersistenceravendb)
    - [2.7. Northwind.PersistenceRedis](#27-northwindpersistenceredis)
    - [2.8. Northwind.PersistenceOData](#28-northwindpersistenceodata)
1. [Application Layer](#3-application-layer)
    - [3.1. Northwind.Application](#31-northwindapplication)

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Solution.Northwind.2.png)

### 1. Applications Core Layer

#### 1.1. Northwind.Data

```
\Northwind\Northwind.Data\Northwind.Data.csproj
```

- INSTALL the following Nuget packages:

_Install-Package Newtonsoft.Json -Version 8.0.3_

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Library  
System.ComponentModel.DataAnnotations_  

- GENERATE the following files with CodeSmith:

_Generate.Data.cst_

```
\Northwind
    \Northwind.Data
        \DataModels
            *.cs
        \DTOs
            *DTO.cs
        \Resources
            *Resources.cs
        \ViewModels
            *ViewModel.cs
```

- SELECT all the Resources files and define **"Custom Tool"** as **"PublicResXFileCodeGenerator"**

### 2. Persistence Layer

:warning:  
**Below you find a Step-by-Step for all Persistence Technologies.  
You must choose at least one for your application.**

* ORM
    * Entity Framework
    * NHibernate
* Micro ORM
    * LINQ to DB
* NoSQL
    * MongoDB
    * RavenDB
    * Redis    
* OData

#### 2.1. Northwind.Persistence

```
\Northwind\Northwind.Persistence\Northwind.Persistence.csproj
```

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Persistence  
Northwind.Data  
System.ComponentModel.DataAnnotations_

- GENERATE the following files with CodeSmith:

_Generator.Persistence.cst_

```
\Northwind
    \Northwind.Persistence
        \Interfaces
            INorthwindGenericRepository.cs
            INorthwindGenericRepositoryDTO.cs
            INorthwindUnitOfWork.cs
            INorthwindUnitOfWorkDTO.cs
```

#### 2.2. Northwind.PersistenceEntityFramework

```
\Northwind\Northwind.PersistenceEntityFramework\Northwind.PersistenceEntityFramework.csproj
```

- **CHANGE "Default Namespace" to "Northwind.Persistence"** :warning:

- INSTALL the following Nuget packages:

_Install-Package EntityFramework -Version 6.1.3  
Install-Package FluentValidationNA -Version 1.2.16_  

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Library  
EasyLOB.Persistence  
EasyLOB.PersistenceEntityFramework  
Northwind.Data  
Northwind.Persistence  
System.ComponentModel.DataAnnotations_  

- GENERATE the following files with CodeSmith:

_Generator.Persistence.EntityFramework.cst_

```
\Northwind
    \Northwind.PersistenceEntityFramework
        \Configurations
            *Configuration.cs
        \UnitOfWork
            NorthwindGenericRepositoryEF.cs
            NorthwindUnitOfWorkEF.cs
        NorthwindDbContext.cs
```

#### 2.3. Northwind.PersistenceNHibernate

```
\Northwind\Northwind.PersistenceNHibernate\Northwind.PersistenceNHibernate.csproj
```

- **CHANGE "Default Namespace" to "Northwind.Persistence"** :warning:

- INSTALL the following Nuget packages:

_Install-Package NHibernate -Version 4.0.4.4000  
{ Iesi.Collections 4.0.1.4000 is installed with NHibernate }  
Install-Package FluentNHibernate -Version 2.0.3_  

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Library  
EasyLOB.Persistence  
EasyLOB.PersistenceNHibernate  
Northwind.Data  
Northwind.Persistence  
System.ComponentModel.DataAnnotations_

- GENERATE the following files with CodeSmith:

_Generator.Persistence.NHibernate.cst_

```
\Northwind
    \Northwind.PersistenceNHibernate
        \Maps
            *Map.cs
        \UnitOfWork
            NorthwindGenericRepositoryNH.cs
            NorthwindUnitOfWorkNH.cs
        NorthwindFactory.cs
```

#### 2.4. Northwind.PersistenceLINQ2DB

```
\Northwind\Northwind.PersistenceLINQ2DB\Northwind.PersistenceLINQ2DB.csproj
```

- **CHANGE "Default Namespace" to "Northwind.Persistence"** :warning:

- INSTALL the following Nuget packages:

_Install-Package linq2db -Version 1.0.7.4_

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Library  
EasyLOB.Persistence  
EasyLOB.PersistenceLINQ2DB  
Northwind.Data  
Northwind.Persistence  
System.ComponentModel.DataAnnotations_

- GENERATE the following files with CodeSmith:

_Generator.Persistence.LINQ2DB.cst_

```
\Northwind
    \Northwind.PersistenceLINQ2DB
        \Maps
            *Map.cs
        \Repositories
            Chinook*RepositoryLINQ2DB.cs
        \UnitOfWork
            NorthwindGenericRepositoryLINQ2DB.cs
            NorthwindUnitOfWorkLINQ2DB.cs
        NorthwindLINQ2DB.cs
```

#### 2.5. Northwind.PersistenceMongoDB

```
\Northwind\Northwind.PersistenceMongoDB\Northwind.PersistenceMongoDB.csproj
```

- **CHANGE "Default Namespace" to "Northwind.Persistence"** :warning:

- INSTALL the following Nuget packages:

_Install-Package MongoDB.Driver -Version 2.2.3_

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Library  
EasyLOB.Persistence  
EasyLOB.PersistenceMongoDB  
Northwind.Data  
Northwind.Persistence  
System.ComponentModel.DataAnnotations_

- GENERATE the following files with CodeSmith:

Generator.Persistence.MongoDB.cst

```
\Northwind
    \Northwind.PersistenceMongoDB
        \Maps
            *Map.cs
        \Repositories
            Northwind*RepositoryMongoDB.cs
        \UnitOfWork
            NorthwindGenericRepositoryMongoDB.cs
            NorthwindUnitOfWorkMongoDB.cs
```

#### 2.6. Northwind.PersistenceRavenDB

```
\Northwind\Northwind.PersistenceRavenDB\Northwind.PersistenceRavenDB.csproj
```

- **CHANGE "Default Namespace" to "Northwind.Persistence"** :warning:

- INSTALL the following Nuget packages:

_Install-Package RavenDB.Client -Version 3.0.30115_

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Library  
EasyLOB.Persistence  
EasyLOB.PersistenceRavenDB  
Northwind.Data  
Northwind.Persistence  
System.ComponentModel.DataAnnotations_

- GENERATE the following files with CodeSmith:

_Generator.Persistence.RavenDB.cst_

```
\Northwind
    \Northwind.PersistenceRavenDB
        \UnitOfWork
            NorthwindGenericRepositoryRavenDB.cs
            NorthwindUnitOfWorkRavenDB.cs
```

#### 2.7. Northwind.PersistenceRedis

```
\Northwind\Northwind.PersistenceRedis\Northwind.PersistenceRedis.csproj
```

- **CHANGE "Default Namespace" to "Northwind.Persistence"** :warning:

- INSTALL the following Nuget packages:

_Install-Package ServiceStack.Redis -Version 4.0.56_

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Library  
EasyLOB.Persistence  
EasyLOB.PersistenceRedis  
Northwind.Data  
Northwind.Persistence  
System.ComponentModel.DataAnnotations_

- GENERATE the following files with CodeSmith:

_Generator.Persistence.Redis.cst_

```
\Northwind
    \Northwind.PersistenceRedis
        \Repositories
            Northwind*RepositoryRedis.cs
        \UnitOfWork
            NorthwindGenericRepositoryRedis.cs
            NorthwindUnitOfWorkRedis.cs
```

#### 2.8. Northwind.PersistenceOData

```
\Northwind\Northwind.PersistenceOData\Northwind.PersistenceOData.csproj
```

- **CHANGE "Default Namespace" to "Northwind.Persistence"** :warning:

- INSTALL the following Nuget packages:

_Install-Package Microsoft.OData.Client -Version 6.15.0  
{ Microsoft.OData.Core 6.15.0 is installed with OData.Client }  
{ Microsoft.OData.Edm 6.15.0 is installed with OData.Client }  
{ Microsoft.Spatial 6.15.0 is installed with OData.Client }_

- REFERENCE the following Class Libraries:

_EasyLOB.Data  
EasyLOB.Library  
EasyLOB.Persistence  
System.Data_

- GENERATE the following files with CodeSmith:

_Generator.Persistence.OData.cst_

```
\Northwind
    \Northwind.PersistenceOData
        \DTOs
            *DTO.cs
        \OData
            Northwind.tt
        \UnitOfWork
            NorthwindGenericRepositoryOData.cs
            NorthwindUnitOfWorkOdata.cs
```

- INSTALL Visual Studio Extension

_"OData Client Code Generator"  
https://visualstudiogallery.msdn.microsoft.com/9b786c0e-79d1-4a50-89a5-125e57475937_

- CREATE and UPDATE Northwind.tt file

_public const string MetadataDocumentUri = "http://localhost:65014";  
public const string NamespacePrefix = "Northwind.PersistenceOData";_

- RUN "Northwind.OData" Application, in another Visual Studio instance, and GENERATE "CHINOOK.tt" T4 Code

### 3. Application Layer

#### 3.1. Northwind.Application

- INSTALL the following Nuget packages:

_Install-Package Newtonsoft.Json -Version 8.0.3_

- REFERENCE the following Class Libraries:

_EasyLOB.Application  
EasyLOB.AuditTrail  
EasyLOB.AuditTrailManager  
EasyLOB.Data  
EasyLOB.Library  
EasyLOB.Log  
EasyLOB.LogManager  
EasyLOB.Persistence    
EasyLOB.Security  
EasyLOB.SecurityManager  
Northwind.Data  
Northwind.Persistence  
System.ComponentModel.DataAnnotations_

- GENERATE the following files with CodeSmith:

_Generator.Application.cst_

```
\Northwind
    \Northwind.Application
        \Interfaces
            INorthwindGenericApplication.cs
            INorthwindGenericApplicationDTO.cs
        NorthwindGenericApplication.cs
        NorthwindGenericApplicationDTO.cs
```