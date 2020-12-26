## Contents

1. [Line of Business Applications](#line-of-business-applications)
1. [LOB with EasyLOB](#lob-with-easylob)
1. [LOB with EasyLOB Archetype](#lob-with-easylob-archetype)

### Line of Business Applications (LOB)

Quoting Wikipedia, [Line of Business Applications](https://en.wikipedia.org/wiki/Line_of_business) are:

_"Line of Business is a general term which often refers to a set of one or more highly related products which serves a particular customer transaction or business need"_

The most common type of LOB is a SCRUD Application, devoted to Search, Create, Read, Update and Delete records, persisting data in a Database Management System (DBMS), usually a SQL DBMS. Once data is available you usually need to perform some kind of Task using it:

* Process data
* Export data
* Import data
* Generate Report
* Generate Dashboard
* etc

### LOB with EasyLOB

The kind of LOB EasyLOB will help you to build are applications that support daily tasks inside a Business, usually integrated with other Business Applications, like ERPs, CRMs and CMSs. Below you find a Mind Map with the most common elements to build a LOB Application, already supported by EasyLOB:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/MindMap.LOB.png)

[DOWNLOAD Mind Map (XMind)](https://dl.dropboxusercontent.com/u/17152288/EasyLOB/EasyLOB.xmind)

#### Technology

EasyLOB is based on Microsoft .NET Technology, using, as much as possible, ready technologies and libraries. An interesting guide to show you all the available Microsoft Technologies is:

[.NET Technology Guide for Business Applications](https://blogs.msdn.microsoft.com/microsoft_press/2013/11/13/free-ebook-net-technology-guide-for-business-applications)

EasyLOB uses the following Application Technologies:

* ASP.NET MVC and MVC AJAX, with Code Generation
* ASP.NET Web API REST, with Code Generation
* ASP.NET Web API OData, with Code Generation
* ASP.NET Web Services
* Console
* Windows Services

#### Tasks

**SCRUD** Tasks are devoted to Search, Create, Read, Update and Delete records. Probably is the most common feature of LOB Applications. It's a very high time consuming work to develop all the SCRUD Models, View and Controllers for an Application. **So, * uses Code Generation to generate all the files, and, usually, just minor adjustmentes or customizations are necessary**.

**IO** Tasks are devoted to Export and Import data, usually managed by SCRUD Tasks. The most commom type of file formats for export/import are Excel (.xlsx) and Text (.txt). EasyLOB uses third-party libraries to deal with these files.

**BI** Tasks are devoted to generate Reports and Dashboards. An EasyLOB design principle is that Reports and Dasboards must be Ad-hoc: no code compiling is necessary to create or include any of them in an application. Both Reports and Dashboards are created using third-party Designers, and included in the Menu without the need to recompile the application. Currently, EasyLOB supports the following technologies:

* RDLC Reports, using Syncfusion Designer and Viewer
* RDL Reports, using SQL Server Reporting Services Designer (SQL Server Data Tools) and Syncfusion Viewer

* Syncfusion Dashboards, using Syncfusion Designer and Viewer

Other technologies like **Crystal Reports** and **FastReport.Net** have already been tested and work as well.

**Core** Tasks are devoted to support EasyLOB Core Libraries, like Audit Trail SCRUD and Security SCRUD.

#### Core

"Core" means EasyLOB Core Libraries, containing all the libraries necessary to support EasyLOB Applications. EasyLOB Core is devided in Standard (mandatory), normal features, and Extensions (not mandatory), extended features.

### LOB with EasyLOB Archetype

Below you find a detailed Mind Map of the LOB Archetype implemented by EasyLOB, devided by Layer:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/MindMap.EasyLOB.png)

[DOWNLOAD Mind Map (XMind)](https://dl.dropboxusercontent.com/u/17152288/EasyLOB/EasyLOB.xmind)

All the features shown in the Mind Map are described in the following chapters of this documentation.
