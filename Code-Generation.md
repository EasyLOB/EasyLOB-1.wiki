## Contents

1. [Why Code Generation?](#why-code-generation)
1. [CodeSmith](#codesmith)
1. [CodeSmith Scripts](#codesmith-scripts)
    - [Data](#data)
    - [Persistence](#persistence)
        - [Entity Framework](#entity-framework)
        - [LINQ to DB](#linq-to-db)
        - [MongoDB](#mongodb)
        - [NHibernate](#nhibernate)
        - [OData](#odata)
        - [RavenDB](#ravendb)
        - [Redis](#redis)
    - [Application](#application)
    - [Service](#service)
        - [Web API - OData](#web-api---odata)
        - [Web API - REST](#web-api---rest)
    - [Presentation](#presentation)
        - [ASP.NET MVC](#asp.net-mvc)
        - [ASP.NET MVC AJAX](#asp.net-mvc-ajax)
1. [FAQ](#faq)
    - [How do I know if my generated code has been changed?](#how-do-i-know-if-my-generated-code-has-been-changed)
    - [How to deal with globalization in Code Generation?](#how-to-deal-with-globalization-in-code-generation)

### Why Code Generation?

Code Generation is one of the most important aspects of a LOB Application Archetype. SCRUD Applications are well known for the huge amount of repeated code they generate: the same logic you apply for one SCRUD View, you apply almost for all. With MVC the code gets even bigger, because you need Controllers, Views and Models.

Developing LOB Applications soon becomes a very boring process for the programmer. Should you have Code Generation you are able to generate almost all repeateable code in minutes, as many times you want. You may refactor your database and/or code as much as you want: something really common when you are starting the application and testing some different solutions.

### CodeSmith

[CodeSmith](http://www.codesmithtools.com/product/generator) is a commercial Code Generation software based on a C# script language you may use integrated in Visual Studio or as a stand-alone application. It is really powerfull and fast code generator.

There is a 30 days Trial Version. There is also a [FREEWARE 2.6 version](http://www.codesmithtools.com/freeware) compatible with .NET 1.1: unfortunatelly .NET 1.1 is not available for Windows 8, 8.1 and 10, and CodeSmith 2.6 version is quite limited when compared to the current versions. The EasyLOB script have been changed to run with version 2.6 also.

### CodeSmith Scripts

Below you find all the EasyLOB script and an exemple of Code Generation for each one. **My suggestion is not to generate the code directly inside your application directory.** Even using Code Versioning it may be dangerous. Instead, create another directory (for instance, "C:\CodeSmith"), generate your code there and then move to the application directory.

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.png)

### Data

**Generator.Data.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Data.png)

```
\Chinook.Data
    \DataModels
        \Album.cs
        \...
    \DTOs
        \AlbumDTO.cs
        \...
    \Resources
        \AlbumResources.resx
        \...
```
        
### Persistence

**Generator.Persistence.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Persistence.png)

```
\Chinook.Persistence
    \Interfaces
        \IChinookGenericRepository.cs
        \IChinookGenericRepositoryDTO.cs
        \IChinookUnitOfWork.cs
        \IChinookUnitOfWorkDTO.cs
```

#### EntityFramework

**Generator.Persistence.EntityFramework.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Persistence.EntityFramework.png)

```
\Chinook.PersistenceEntityFramework
    \Configurations
        \AlbumConfiguration.cs
        \...
    \UnitOfWork
        \ChinookGenericRepositoryEF.cs
        \ChinookUnitOfWorkEF.cs
    ChinookDbContext.cs
```
    
#### LINQ2DB

**Generator.Persistence.LINQ2DB.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Persistence.LINQ2DB.png)

```
\Chinook.PersistenceLINQ2DB
    \Maps
        \AlbumMap.cs
        \...
    \Repositories
        \ChinookAlbumRepositoryLINQ2DB.cs
        \...
    \UnitOfWork
        \ChinookGenericRepositoryLINQ2DB.cs
        \ChinookUnitOfWorkLINQ2DB.cs
    ChinookLINQ2DB.cs
```
    
#### MongoDB

**Generator.Persistence.MongoDB.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Persistence.MongoDB.png)

```
\Chinook.PersistenceMongoDB
    \Maps
        \AlbumMap.cs
        \...
    \Repositories
        \ChinookAlbumRepositoryMongoDB.cs        
        \...
    \UnitOfWork
        \ChinookGenericRepositoryMongoDB.cs
        \ChinookUnitOfWorkMongoDB.cs
```

#### NHibernate
**Generator.Persistence.NHibernate.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Persistence.NHibernate.png)

```
\Chinook.PersistenceNHibernate
    \Maps
        \AlbumMap.cs
        \...
    \UnitOfWork
        \ChinookGenericRepositoryNH.cs
        \ChinookUnitOfWorkNH.cs
    ChinookFactory.cs
```

#### PersistenceOData

**Generator.Persistence.OData.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Persistence.OData.png)

```
\Chinook.PersistenceOData
    \DTOs
        \AlbumDTO.cs
        \...
    \UnitOfWork
        \ChinookGenericRepositoryOData.cs
        \ChinookUnitOfWorkOData.cs
```

#### RavenDB

**Generator.Persistence.RavenDB.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Persistence.RavenDB.png)

```
\Chinook.PersistenceRavenDB
    \UnitOfWork
        \ChinookGenericRepositoryRavenDB.cs
        \ChinookUnitOfWorkRavenDB.cs
```

#### Redis

**Generator.Persistence.Redis.cst**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Persistence.Redis.png)

```
\Chinook.PersistenceRedis
    \Repositories
        \ChinookAlbumRepositoryRedis.cs
        \...
    \UnitOfWork
        \ChinookGenericRepositoryRedis.cs
        \ChinookUnitOfWorkRedis.cs
```

### Application

**Generator.Application.cs**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Application.png)

```
\Chinook.Application
    \Interfaces
        \IChinookGenericApplication.cs
        \IChinookGenericApplicationDTO.cs
    ChinookGenericApplication.cs
    ChinookGenericApplicationDTO.cs
```

### Service

#### Web API - OData

**Generator.Service.OData.cs**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Service.OData.png)

```
\Chinook.OData
    \Controllers
        \Chinook
            \AlbumController
            \...
```

#### Web API - REST

**Generator.Service.WebApi.cs**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Service.WebApi.png)

```
\Chinook.WebApi
    \Controllers
        \Chinook
            \AlbumController
            \...
```

### Presentation

#### ASP.NET MVC

**Generator.Presentation.MVC.cs**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Presentation.MVC.png)

The **Archetype** option is only usefull for Controllers code generation:

* **Application** option will generate Controller code to access the Generic Application Layer Repository, responsible for DataModel/DTO Conversion, Transactions and Audit Trail
* **Persistence** option will generate Controller code to access the Generic Persistence Layer Repository and to convert DataModel/DTO Conversion (Transaction and Audit Trail code is not generated)

```
\Chinook.Mvc
    \Controllers
        \Chinook
            \AlbumController.cs
            \...
    \Models
        \Chinook
            \CollectionModel
                \AlbumCollectionModel.cs
                \...
            \ItemModel
                \AlbumItemModel.cs
                \...
            \ViewModels
                \AlbumViewModel.cs
                \...
    \Views
        \Chinook
            \Album
                \_AlbumCollection.cshtml
                \_AlbumItem.cshtml
                \_AlbumLookup.cshtml                
                \Create.cshtml
                \Delete.cshtml
                \Index.cshtml
                \Read.cshtml
                \Update.cshtml
            \...
```

#### ASP.NET MVC AJAX

**Generator.Presentation.MVC.AJAX.cs**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/CodeSmith/CodeSmith.Presentation.MVC.AJAX.png)

The **Archetype** option is only usefull for Controllers code generation:

* **Application** option will generate Controller code to access the Generic Application Layer Repository, responsible for DataModel/DTO Conversion, Transactions and Audit Trail
* **Persistence** option will generate Controller code to access the Generic Persistence Layer Repository and to convert DataModel/DTO Conversion (Transaction and Audit Trail code is not generated)

```
\Chinook.Mvc
    \Controllers
        \Chinook
            \AlbumController.cs
            \...
    \Models
        \Chinook
            \CollectionModel
                \AlbumCollectionModel.cs
                \...
            \ItemModel
                \AlbumItemModel.cs
                \...
            \ViewModels
                \AlbumViewModel.cs
                \...
    \Views
        \Chinook
            \Album
                \_AlbumCollection.cshtml
                \_AlbumItem.cshtml
                \_AlbumLookup.cshtml                
                \Create.cshtml
                \Delete.cshtml
                \Index.cshtml
                \Read.cshtml
                \Update.cshtml
            \...
```

### FAQ

#### How do I know if my generated code has been changed?

I apply a simple rule, but it depends on me (you): every code that is change is marked with **!!!**.

If you search for **!!!** inside EasyLOB Demo Applications you will find some code that has been changed and so must be preserved when you generate code again. Below you find two examples:

```javascript
column.Field("LogOperation")
    .EditType(EditingType.String)
    .HeaderText(AuditTrailLogResources.PropertyLogOperation)
    .Visible(true)
    .Width(75)
    .Add(); // !!!
```

```csharp
public InvoiceLine()
{
    InvoiceLineId = LibraryDefaults.Default_Int32;
    InvoiceId = LibraryDefaults.Default_Int32;
    TrackId = LibraryDefaults.Default_Int32;
    UnitPrice = LibraryDefaults.Default_Decimal;
    Quantity = LibraryDefaults.Default_Int32;

    //Invoice = new Invoice();
    //Track = new Track();

    // !!!
    Quantity = 1;
}
```

#### How to deal with globalization in Code Generation?

CodeSmith code generation scripts have to deal with Globalization because they generate Plural and Singular Class names from database table names. Below you find the code related to Globalization in the **¨CodeSmithHelper.cs¨** file.

To include a new culture you need to append it to **"Cultures"** enum, implement the **"Plural_xx_XX"** and **"Singular_xx_XX"** methods and add them in **"Plural"** and **"Singular"** methods.

The default for naming classes is to get the singular table names and apply Pascal Case, for instance:

* Album => Album  
* CustomerDocument => CustomerDocument  
* Customer_Document => CustomerDocument 
* Categories => Category   

But, sometimes we have some exceptions and want to keep some tables with the original names, like:

* CRM => CRM, instead of Crm
* ZIP => ZIP, instead of Zip

To register your own exceptions, just append them to **"Acronyms"** string array.

```csharp
namespace XCodeSmith
{
    public enum Cultures
    {
        en_US, // English
        pt_BR // Brazilian Portuguese
    }
    
    public class CodeSmithHelper : CodeTemplate
    {   

        #region Properties
        
        // Acronyms that should not be renamed in Classes, Objects and Properties Names
        // Array.IndexOf(Acronyms, name) < 0
        private string[] Acronyms
        {
            get
            {
                return new string[]
                {
                    // en-US
                    "ERP",          // Enterprise Resource Planning
                    "CRM",          // Customer Relationship Management
                    "ZIP",          // Zone Improvement Plan
                    // pt-BR
                    "CEP",          // Código de Endereçamento Postal
                    "CFOP",         // Código Fiscal de Operação e Prestação
                    "CNPJ",         // Cadastro Nacional de Pessoas Jurídicas    
                    "CPF",          // Cadastro de Pessoas Físicas
                    "CST",          // Código de Situação Tributária
                    "DDD",          // Discagem Direta a Distância
                    "ICMS",         // Imposto sobre Circulação de Mercadorias e Serviços
                    "ICMSST",       // ICMS Substituição Tributária
                    "IPI",          // Imposto de Produtos Industralizados
                    "IR",           // Imposto de Renda
                    "IRRF",         // Imposto de Renda Retido na Fonte
                    "ISS",          // Imposto sobre Serviços
                    "NCM",          // Nomeclatura Comum do Mercosul
                    "NF",           // Nota Fiscal
                    "UF"            // Unidade da Federação
                };
            }
        }
        
        #endregion
        
        #region Methods
        
        public string Plural(string s, Cultures culture)
        {
            if (culture == Cultures.pt_BR)
            {
                return Plural_pt_BR(s);
            }
            else
            {
                return Plural_en_US(s);
            }
        }

        public string Singular(string s, Cultures culture)
        {
            if (culture == Cultures.pt_BR)
            {
                return Singular_pt_BR(s);
            }
            else
            {
                return Singular_en_US(s);
            }
        }
        
        #endregion        
    }
}
```
