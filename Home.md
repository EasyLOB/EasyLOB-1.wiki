![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/EasyLOB.Blue.512.121.png)

### **: EasyLOB 3 is DEPRECATED :** EasyLOB 3 Wiki is available at [EasyLOB 3 Wiki](https://github.com/EasyLOB/EasyLOB-3/wiki)

### **: EasyLOB 2 is DEPRECATED :** EasyLOB 2 Wiki is available at [EasyLOB 2 Wiki](https://github.com/EasyLOB/EasyLOB-2/wiki)

### **: EasyLOB 1 is DEPRECATED :** EasyLOB 1 Wiki is available at [EasyLOB 1 Wiki](https://github.com/EasyLOB/EasyLOB-1/wiki)

## Contents

1. [What is EasyLOB?](#what-is-easylob)
1. [GitHub Repositories](#github-repositories)
1. [Features](#features)
1. [What kind of problems does EasyLOB solve?](#what-kind-of-problems-does-easylob-solve)
1. [Open-Source MIT License](#open-source-mit-license)
1. [Contributing](#contributing)
1. [Acknowledgment](#acknowledgment)

### What is EasyLOB?

EasyLOB is a Data-Driven Design Archetype for developing Web based .NET Line of Business (LOB) Applications. An Archetype is a set of Libraries, Design Patterns, Design Practices, Code Generation Scripts and Guidelines. The goal is to build LOB Applications without worrying about "code plumbing": let EasyLOB take care of most of it for you and leave more time to worry about the real Business problems.

### GitHub Repositories

* [EasyLOB](https://github.com/EasyLOB/EasyLOB-1)  
* [EasyLOB CodeSmith Code Generation Scripts](https://github.com/EasyLOB/EasyLOB-CodeSmith-1)  
* [EasyLOB Chinook Application Demo](https://github.com/EasyLOB/EasyLOB-Chinook-1)  
* [EasyLOB Northwind Application Demo](https://github.com/EasyLOB/EasyLOB-Northwind-1)  
* [EasyLOB Extensions](https://github.com/EasyLOB/EasyLOB-Extensions-1)  
* [EasyLOB Tools](https://github.com/EasyLOB/EasyLOB-Tools-1)  

### Features

EasyLOB has many of the features necessary to build an ASP.NET MVC LOB Application and related Services:

* **Paradigms**
  * Layered Architecture: Presentation, Service, Application, Persistence and Core
  * Data-Driven (Database First) Code Generation with CodeSmith (Commercial) Software (Free) scripts
* **Presentation Layer**
  * Applications
    * ASP.NET MVC
    * ASP.NET Web API Client
    * ASP.NET Web API OData Client
    * Console Application
  * ASP.NET MVC Applications using Syncfusion (Free) Components Library
  * Dashboards using Syncfusion (Free, but using a commercial Dashboards Server) Components Library or PowerBI (Commercial)
  * RDL and RDLC (SQL Server Reporting Services) Reports using Syncfusion (Free) Components Library
  * Dependency Injection using Unity (Free) Library
  * Examples for Excel Files IO using Syncfusion (Free) Library
  * Examples for Text Files IO using FileHelpers (Free) Library
* **Service Layer**
  * Applications
    * ASP.NET Web API REST
    * ASP.NET Web API OData, including a Persistence OData Layer
    * ASP.NET Web Service
    * Windows Service
  * Jobs using Hangfire (Free) Library
  * Dependency Injection using Unity (Free) Library
* **Application Layer**
  * Generic SCRUD Repository with Data Model/DTO conversion, Transactions and Audit Trail
* **Persistence Layer**
  * Models:
    * Data Models
    * DTOs - Data Transfer Objects
    * View Models (Presentation Layer)
  * Unit of Work and Generic Repository Design Pattern
  * ORM SQL Databases Persistence with:
    * Entity Framework
    * NHibernate
  * Micro ORM SQL Databases Persistence with:
    * LINQ to DB
  * NoSQL Databases Persistence with:
    * MongoDB
    * RavenDB
    * Redis
  * OData (ASP.NET Web API)
* **Application Core**
  * Audit Trail
  * Log using NLog (Free) Library
  * Security
    * Authentication using ASP.NET Identity
    * Authorization using Activity Based Authorization
* **EasyLOB Core**
  * EasyLOB
  * EasyLOB Extensions
    * EDM for File Attachments
    * INI Files
    * Mail

_**Syncfusion is a Commercial Software, with a Community Version for a specific Customer scenario.**_

_**CodeSmith is a Commercial Software, but EasyLOB Libraries do not depend on it: it's just used to generate much, much faster, most of the source code.**_

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Solution.Chinook.png)

### What kind of problems does EasyLOB solve?

EasyLOB is usefull as a platform for building LOB Application much faster than trying to do all the "plumbing code" by yourself. There are many different scenarios where it could be very usefull:

* If you are a **Single Programmer** selling development services, you will be able to enhance your productivity, building better programas, faster, and getting more projects/clients.
* If you are a **Company** with a small team of Programmers, you will be able to define a development Archetype to be followed. Besides having the same advantages of the Single Programmer, you are protected against future changes in your team. If someone leaves, the knowledge about your applications won´t leave with him/her, as anyone with knowledge about EasyLOB will be able to keep your applications working.
* If you are an **Experienced User** in some Business Field with some programming skills and want to create a .NET application for new a Business opportunity, you may use EasyLOB as the foundation of your application.
* If you are a **Student** trying to start with .NET, EasyLOB is a nice example of many libraries, patterns and practices widely used with .NET Framework.
* If you are a **Geek** curious about how many different Microsoft and Third Party technologies work together, EasyLOB is a nice real world example.

### Open-Source MIT License

EasyLOB is licenced using MIT Licence, so you will be able to do whatever you want with it, including Commercial Application. The good way of understanting this licence is quoting GitHub:

[GitHub - MIT Licence](http://choosealicense.com/licenses/mit)

_"A permissive license that is short and to the point. It lets people do anything with your code with proper attribution and without warranty."_

In the page below you find a detailed explanation about MIT Licence fatures:

[Software Licenses in Plain English - MIT License](https://tldrlegal.com/license/mit-license)

:thumbsup: _**What you CAN?**_

**Commercial Use:** You may use the work commercially.  
**Modify:** You may make changes to the work.  
**Distribute:** You may distribute the compiled code and/or source.  
**Sublicense:** You may incorporate the work into something that has a more restrictive license.  
**Private Use:** You may use the work for private use.  

:thumbsdown: _**What you CANNOT?**_

**Hold Liable:** The work is provided "as is". You may not hold the author liable.  

:hand: _**What you MUST?**_

**Include Copyright:** You must include the copyright notice in all copies or substantial uses of the work.  
**Include License:** You must include the license notice in all copies or substantial uses of the work.  

So, you may use EasyLOB as you want, but just state clearly you are doing so and where it came from.

### Contributing

* Try it!
* Fork it!

### Acknowledgment

EasyLOB would not be possibly without a lot of other Open-Source, Free and Commercial Projects and Sites:

* Microsoft: .NET, C#, Visual Studio and PowerBI
* Syncfusion: Essential Studio and Dashboard Platform
* CodeSmith: CodeSmith Generator
* Softwares and Libraries: jQuery, Bootstrap, Newtnsoft.JSON, NLog and Unity, among many, many others, listed at [Bookmarks Page](https://github.com/EasyLOB/EasyLOB-1/wiki/Bookmarks)
* Sites: BLOGS, Discussion Lists and Tutorials available for free at Internet 

I made my best efforts to reference every significant piece of code from someone else I used in EasyLOB. If you find any code that is yours and I did not reference, please let me know and I will reference it correctly immediately.

Thank you very much for giving me the tools to create EasyLOB :clap:






