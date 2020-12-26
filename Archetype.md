## Contents

1. [Architectural Patterns](#architectural-patterns)
1. [Design Patterns](#design-patterns)
1. [Design Practices](#design-practices)
1. [Unit Testing](#unit-testing)
1. [FAQ](#faq)
    - [Why does an EasyLOB based Solution have so many Projects?](#why-does-an-easylob-based-solution-have-so-many-projects)

### Architectural Patterns

#### Application Layers

EasyLOB is based on the multi-layer Architecture shown below:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Architecture.EasyLOB.png)

Below you find the final Solution for Chinook Demo Application:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Solution.Chinook.png)

**Presentation Layer** contains all the code related to User Interface (UI). Any other code should be moved to Application or Persistence Layer. The kind of projects you will find in this layer are:

* Web Applications: ASP.NET MVC
* Desktop Applications: Console, Windows Forms or WPF

**Service Layer** contains all the code related to Services. Again, any other code should be moved to Application or Persistence Layer. The kind of projects you will find in this layer are:

* ASP.NET MVC Web API REST
* ASP.NET MVC Web API OData
* ASP.NET Web Services
* Console Applications without User Interfaces (Windows Tasks)
* Windows Services

**Application Layer** contains all the code that performs Business (Domain) Tasks. Is implemented as Class Libraries, to be shared by the other Layers.

**Persistence Layer** contains all the code related to Data Persistence. EasyLOB accepts many different Persistence APIs for many DBMSs, under the same Unit of Work & Repository Design Pattern. Is implemented as Class Libraries, to be shared by the other Layers.

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Architecture.EasyLOB.Persistence.png)

**Application Core Layer** contains the "Application" code not related to Business (Domain) Tasks that must be shared by **all** Layers, like Data Models. Is implemented as Class Libraries and shared by the other layers.

**EasyLOB Core Layer** contains the "EasyLOB" code. Is implemented as Class Libraries and shared by the other layers.

Below you find the Solution for EasyLOB Class Libraries Projects:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Solution.EasyLOB.png)

### Design Patterns

#### Dependency Injection

Dependency Injection is implemented using using [Unity Library](https://github.com/unitycontainer/unity), very well documented in the Guide [Microsoft Patterns & Practices - Dependency Injection with Unity](https://msdn.microsoft.com/en-us/library/dn170416.aspx).

Dependency Injection is responsible for giving EasyLOB Application the capacity to use different Libraries (Persistence, Audit Trail, etc) implementations, just changing few lines of code in the main (root) application. For instance, below you find the code that defines the Persistence Technology for an ASP.NET MVC Application:

```csharp
using Microsoft.Practices.Unity;
using Chinook.Application;
using Chinook.Persistence;

namespace EasyLOB.Unity
{
    public static class UnityHelperChinook
    {
        public static void RegisterMappings(IUnityContainer container)
        {
            container.RegisterType(typeof(IChinookGenericApplication<>), typeof(ChinookGenericApplication<>));
            container.RegisterType(typeof(IChinookGenericApplicationDTO<,>), typeof(ChinookGenericApplicationDTO<,>));

            container.RegisterType(typeof(IChinookApplication), typeof(ChinookApplication));

            // Entity Framework
            container.RegisterType(typeof(IChinookUnitOfWork), typeof(ChinookUnitOfWorkEF));
            container.RegisterType(typeof(IChinookGenericRepository<>), typeof(ChinookGenericRepositoryEF<>));

            // LINQ to DB
            //container.RegisterType(typeof(IChinookUnitOfWork), typeof(ChinookUnitOfWorkLINQ2DB));
            //container.RegisterType(typeof(IChinookGenericRepository<>), typeof(ChinookGenericRepositoryLINQ2DB<>));

            // MongoDB
            //container.RegisterType(typeof(IChinookUnitOfWork), typeof(ChinookUnitOfWorkMongoDB));
            //container.RegisterType(typeof(IChinookGenericRepository<>), typeof(ChinookGenericRepositoryMongoDB<>));

            // NHibernate
            //container.RegisterType(typeof(IChinookUnitOfWork), typeof(ChinookUnitOfWorkNH));
            //container.RegisterType(typeof(IChinookGenericRepository<>), typeof(ChinookGenericRepositoryNH<>));

            // RavenDB
            //container.RegisterType(typeof(IChinookUnitOfWork), typeof(ChinookUnitOfWorkRavenDB));
            //container.RegisterType(typeof(IChinookGenericRepository<>), typeof(ChinookGenericRepositoryRavenDB<>));

            // Redis
            //container.RegisterType(typeof(IChinookUnitOfWork), typeof(ChinookUnitOfWorkRedis));
            //container.RegisterType(typeof(IChinookGenericRepository<>), typeof(ChinookGenericRepositoryRedis<>));
        }
    }
}
```

#### Unit of Work & Repository

The Unit of Work & Repository (UW&R) is used to implement the Persistence Layer. Currently, the following technologies are supported by EasyLOB UW&R:

* ORM
  * Entity Framework
  * NHibernate
* Micro ORM
  * LINQ to DB
* NoSQL DBMS
  * MongoDB
  * RavenDB
  * Redis
* OData

Using UW&R gives EasyLOB the scalability to use almost any Persistence technology available, as far as it has:

* .NET Driver
* LINQ support
* Code or Fluent based configuration, instead of Data Annotations tags

### Design Practices

#### DRY - Do Not Repeat Yourself

EasyLOB is highly commited to DRY Design Practice. A good example are the Views of ASP.NET MVC Applications. There is just a single View for all Create, Read, Update and Delete operations for a single entity, including Single and Master Detail models. So if you want to change any code related to an Entity UI, there is just a single place to go.

### Unit Testing

Unit Testing is implemented using [xUnit](https://xunit.github.io). The **Chinook.UnitTest.xUnit**, from the **Chinook Demo Application**, implements some examples of Unit Tests:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Solution.UnitTest.png)

### FAQ

#### Why does an EasyLOB based Solution have so many Projects?

The reason to have so many project is code reuse. As each Class Library has a very well defined purpose you may use only those you really need, instead of including a lot of unnecessary code in your final application.

But remember that you, usually, need to create Projects just once during the Application Lifetime. So it is a very small price to pay for a better organized and scablable Solution.

