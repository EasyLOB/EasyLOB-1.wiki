## Contents

**:shoe: [Step-by-Step Northwind Contents](https://github.com/EasyLOB/EasyLOB-1/wiki/Step-by-Step)**

1. [Presentation Layer](#1-presentation-layer)
    - [1.1. Northwind.Mvc.AJAX](#11-northwindmvcajax)
    - [1.2. Northwind.Mvc.AJAX Code Generation](#12-northwindmvcajax-code-generation)
    - [1.3. Northwind.Mvc.AJAX Directories](#13-northwindmvcajax-directories)
    - [1.4. Northwind.Mvc.AJAX Files](#14-northwindmvcajax-files)
1. [FAQ](#2-faq)
    - [2.1. How to remove Application Insights?](#21-how-to-remove-application-insights)
    - [2.2. How to remove Authentication?](#22-how-to-remove-authentication)
    - [2.3. How to remove Roslyn .NET Compiler?](#23-how-to-remove-roslyn-net-compiler)

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Solution.Northwind.2.png)

### 1. Presentation Layer

#### 1.1. Northwind.Mvc.AJAX

- CREATE a standard ASP.NET MVC Project, without Authentication  

**Uncheck "[ ] Add Application Insight to project** :warning:  
**Change Authentication to "No Authentication"** :warning:  

```
\Northwind\Nortwind.Mvc.AJAX\Nortwind.Mvc.AJAX.csproj
```
    
- CHANGE "Target Framework" to ".NET Framework 4.6"  
- **CHANGE "Default Namespace" to "Northwind.Mvc"** :warning:
- **CHANGE "Inherits="Northwind.Mvc.AJAX.MvcApplication"" with "Inherits="Northwind.Mvc.MvcApplication"" in "Global.asax"** :warning:
- OPEN "Global.asax.cs"** and REPLACE "Northwind.Mvc.AJAX" with "Northwind.Mvc" :warning:  
- REMOVE directory "\App_Data"
- INSTALL the following Nuget packages (in this order):

:warning:  
**You may install as many Persistence APIs NuGet Packages as you want.  
Dependency Injection defines the Persistence Layer used by your application.**

_Uninstall-Package Microsoft.CodeDom.Providers.DotNetCompilerPlatform
Uninstall-Package Microsoft.Net.Compilers_

_Update-Package Antlr -Version 3.5.0.2  
Update-Package bootstrap -Version 3.0.3  
Update-Package WebGrease -Version 1.6.0_

_Install-Package CommonServiceLocator -Version 1.3  
Install-Package Newtonsoft.Json -Version 8.0.3  
Install-Package NLog -Version 4.3.0  
Install-Package NLog.Config -Version 4.3.0  
Install-Package Unity -Version 4.0.1  
Install-Package Unity.Mvc5 -Version 1.2.3_

Install-Package EntityFramework -Version 6.1.3  
Install-Package FluentValidationNA -Version 1.2.16  

{ Any other Persistence APIs NuGet Packages }

_Install-Package Microsoft.Owin.Security -Version 3.0.1  
Install-Package Microsoft.Owin.Security.Cookies -Version 3.0.1  
Install-Package Microsoft.Owin.Security.OAuth -Version 3.0.1_  

_Install-Package Microsoft.Owin.Host.SystemWeb -Version 3.0.1  
Install-Package Microsoft.AspNet.Identity.Owin -Version 2.2.1  
Install-Package Microsoft.AspNet.Identity.EntityFramework -Version 2.2.1_

_Install-Package Microsoft.AspNet.WebApi.Client -Version 5.2.3  
Install-Package Microsoft.AspNet.WebApi.Core -Version 5.2.3  
Install-Package Microsoft.AspNet.WebApi.WebHost -Version 5.2.3_

_Update-Package jQuery.Validation -Version 1.14.0  
Update-Package Modernizr -Version 2.8.3  
Update-Package Respond -Version 1.4.2_

_Install-Package jQuery.Easing -Version 1.3.0.1  
Install-Package jquery-globalize -Version 0.1.3_    
 
_Install-Package jQuery.FileUpload -Version 9.12.3  
{ jQuery.UI.Combined 1.9.0 is installed with jquery.FileUpload }  
Install-Package Microsoft.jQuery.Unobtrusive.Ajax -Version 3.2.3_  

- REFERENCE the following Class Libraries:

:warning:  
**You may reference as many "Chinook.Persistence&#42;" / "EasyLOB.Persistence&#42;" Persistence APIs Class Libraries as you want.  
Dependency Injection defines the Persistence Layer used by your application.**

_EasyLOB.Activity  
EasyLOB.Application  
EasyLOB.AuditTrail  
EasyLOB.AuditTrail.Application  
EasyLOB.AuditTrail.Data  
EasyLOB.AuditTrail.Persistence  
EasyLOB.AuditTrail.PersistenceEntityFramework  
{ EasyLOB.AuditTrail.PersistenceNHibernate }  
EasyLOB.AuditTrailManager  
EasyLOB.Data  
EasyLOB.Identity  
**EasyLOB.IdentityEntityFramework &nbsp;&nbsp;OR &nbsp;&nbsp; EasyLOB.IdentityNHibernate**  
EasyLOB.Library  
EasyLOB.Library.Mvc  
EasyLOB.Library.Syncfusion  
EasyLOB.Log  
EasyLOB.LogManager  
EasyLOB.Persistence  
EasyLOB.PersistenceEntityFramework  
{ EasyLOB.PersistenceLINQ2DB }  
{ EasyLOB.PersistenceMongoDB }  
{ EasyLOB.PersistenceNHibernate }  
{ EasyLOB.PersistenceRavenDB }  
{ EasyLOB.PersistenceRedis }  
EasyLOB.Security  
EasyLOB.Security.Application  
EasyLOB.Security.Data  
EasyLOB.Security.Persistence  
EasyLOB.Security.PersistenceEntityFramework  
EasyLOB.SecurityManager  
{ EasyLOB.Security.PersistenceNHibernate }  
Northwind.Application  
Northwind.Data  
Northwind.Persistence  
Northwind.PersistenceEntityFramework  
{ Northwind.PersistenceLINQ2DB }  
{ Northwind.PersistenceMongoDB }  
{ Northwind.PersistenceNHibernate }  
{ Northwind.PersistenceRavenDB }  
{ Northwind.PersistenceRedis }_  

_Syncfusion.CompressionBase 14.2460.0.41  
Syncfusion.Core 14.2460.0.41  
Syncfusion.DocIO.Base 14.2460.0.41  
Syncfusion.EJ 14.2460.0.41  
Syncfusion.EJ.Export 14.2460.0.41  
Syncfusion.EJ.Mvc 14.2500.0.41  
Syncfusion.EJ.3Viewer 14.2460.0.41  
Syncfusion.Linq.Base 14.2460.0.41  
Syncfusion.Pdf.Base 14.2460.0.41  
Syncfusion.XlsIO.Base 14.2460.0.41_  

#### 1.2. Northwind.Mvc.AJAX Code Generation

- GENERATE the following files with CodeSmith:

_Generate.Presentation.MVC.AJAX.cst_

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

#### 1.3. Northwind.Mvc.AJAX Directories

```
\Northwind.Mvc.AJAX
    \App_GlobalResources
    \Content
    \Controllers
    \EasyLOB
    \EasyLOB-*
    \Images
    \Models
    \Views
    \Resources
    \Scripts
```

**1.3.1. \App_GlobalResources**

- COPY "\App_GlobalResources\*.resx" directories from EasyLOB Chinook Demo Application

- INCLUDE "\Resources\*.resx" in the Project

```
\Northwind.Mvc.AJAX
    \App_GlobalResources
        *.resx
```

**1.3.2. \App_Start**

- COPY "\App_Start" directories from EasyLOB Chinook Demo Application

- OPEN "BundleConfig.cs" and REPLACE "Chinook" with "Northwind"

- OPEN "FilterConfig.cs" and REPLACE "Chinook" with "Northwind"

- OPEN "RouteConfig.cs" and REPLACE "Chinook" with "Northwind"

- OPEN "UnityConfig.cs" and REPLACE "Chinook" with "Northwind"

- OPEN "WebApiConfig.cs" and REPLACE "Chinook" with "Northwind"

- REMOVE the following line from "UnityConfig.cs":

```csharp
UnityHelperEDM.RegisterMappings(container);
```

```
\Northwind.Mvc.AJAX
    \App_Start
        AccountConfig.cs
        BundleConfig.cs
        FilterConfig.cs
        RouteConfig.cs
        UnityConfig.cs
        WebApiConfig.cs
```

**1.3.3. \Content**

- RENAME "Site.css" to "site.css"

- COPY "\Content" directories from EasyLOB Chinook Demo Application:

```
\Northwind.Mvc.AJAX
    \Content
        \easylob
            easylob.css
        \ej
            *
        site.css
```

**1.3.4. \Controllers**

- COPY selected "\Controllers" directories and files from EasyLOB Chinook Demo Application (see below)  

- CHANGE "HomeController.cs" namespace to "Northwind.AJAX

- INCLUDE "[Authorize]" Data Annotation in "HomeController.cs"   

- OPEN "ReportRDLApiController.cs" and REPLACE "string connectionName = "Chinook";" with "string connectionName = "Northwind";"  

```
\Northwind.Mvc.AJAX
    \Controllers
        \AuditTrail
            *
        \Identity
            *
        \Reports
            *
        \Security
            *
        BaseController.cs
        BaseControllerReport.cs
        BaseControllerSCRUD.cs
        BaseControllerSCRUDApplication.cs
        BaseControllerSCRUDPersistence.cs
        BaseControllerTask.cs
        GlobalizationController.cs
```

**1.3.5. \EasyLOB**

- COPY "\EasyLOB\*" files from EasyLOB Chinook Demo Application

- DELETE "\Northwind.Mvc.AJAX\EasyLOB\Syncfusion\Dashboard\*"

- RENAME "\EasyLOB\UnityHelperChinook.cs" to "UnityHelperNorthwind.cs"

- OPEN "UnityHelperNorthwind.cs" and REPLACE "Chinook" by "Northwind"

- OPEN "AppDefaults.cs" and REPLACE "Chinook" with "Northwind"

- REMOVE the following line from "UnityHelperNorthwind.cs":

```csharp
container.RegisterType(typeof(INorthwindApplication), typeof(NorthwindApplication));
```

```
\Northwind.Mvc.AJAX
    \EasyLOB
        \Mvc
            CustomRazorViewEngine.cs
        \Syncfusion
            XlsIoExtensions.cs
            XlsResult.cs
        \Unity
            UnityHelperAuditTrail.cs
            UnityHelperLog.cs
            UnityHelperNorthwind.cs
            UnityHelperSecurity.cs
        AppDefaults.cs
        AppHelper.cs
```

**1.3.6. \EasyLOB-&#42;**

- CREATE \EasyLOB-Export
- CREATE \EasyLOB-Import
- CREATE \EasyLOB-Template

```
    \EasyLOB-Export  
    \EasyLOB-Import  
    \EasyLOB-Template  
```

**1.3.7. \Images**

- COPY "\Images\*" files from EasyLOB Chinook Demo Application

**1.3.8. \Models**

- COPY selected "\Models" directories and files from EasyLOB Chinook Demo Application (see below)  

```
\Northwind.Mvc.AJAX
    \Models
        \AuditTrail
            *
        \Identity
            *
        \Reports
            *
        \Security
            *
```

**1.3.9. \Resources**

- COPY "\Resources\*.resx" files from EasyLOB Chinook Demo Application- INCLUDE "\Resources\*.resx" in the Project

- SELECT "AccountResources.*.resx" and "ManageResources.*.resx" and define **"Custom Tool Namespace"** as **"EasyLOB.Identity"**

- SELECT all the Resources files and define **"Custom Tool"** as **"PublicResXFileCodeGenerator"**

- DELETE "\Resources\Tasks\*"

```
\Resources
    AccountResources.pt-BR.resx
    AccountResources.resx
    AppResources.pt-BR.resx
    AppResources.resx
    ManageResources.pt-BR.resx
    ManageResources.resx
    MenuResources.pt-BR.resx
    MenuResources.resx
```

**1.3.10. \Reports**

- CREATE Reports directory, to save .RDLC reports created with Syncfusion Reports Designer (see EasyLOb-Tools\Reports\Syncfusion)

**It is NOT NECESSARY to include this directory in the Solution** :warning:  

```
\Reports
    \RDLC
```

**1.3.11. \Scripts**

- COPY the following JavaScript and JSON files from EasyLOB Chinook Demo Application:

```
\Scripts
    \easylob
        easylob.globalize.js
        easylob.js
    \ej
        *
    \syncfusion
        *
```

**1.3.12. \Views**

- COPY selected "\Views" directories and files from EasyLOB Chinook Demo Application (see below)  

- UPDATE "Web.config", searching for comments with "!!!" in EasyLOB Chinook Demo Application "Web.config"  
- REPLACE "Chinook" with "Northwind" in "Web.config"
- REMOVE "add namespace=Northwind.Mvc.Resources.Tasks" from "Web.config"

- COPY "Views\Shared\\_Layout.cshtml" from EasyLOB Chinook Demo Application  
- UPDATE "\_Layout.cshtml" with Menu generated using CodeSmith script:

```
\EasyLOB-CodeSmith\Presentation\_Presentation_.Menu.cshtml
```

```
\Northwind.Mvc.AJAX
    \Views
        \AuditTrail
            *
        \Identity
            *
        \Reports
            *
        \Security
            *
        \Shared
            _Layout.cshtml
            OperationResult.cshtml
```

#### 1.4. Northwind.Mvc.AJAX Files

**1.4.1. \Global.asax.cs**

- COPY "Global.asax.cs" from EasyLOB Chinook Demo Application

- OPEN "Global.asax.cs" and REPLACE "Chinook" with "Northwind"

**1.4.2. \NLog.config**

- COPY "NLog.config" from EasyLOB Chinook Demo Application

**1.4.3. \Web.config**

- COPY "Web.config" from EasyLOB Chinook Demo Application

- REPLACE "Chinook" with "Northwind" 

- UPDATE "Web.config", searching for comments with "!!!" in EasyLOB Chinook Demo Application "Web.config"

- Except for "configSections" all other "Web.config" tags are reordered in alphabetic order

#### 2. FAQ

#### 2.1. How to remove Application Insights?

If you forget to uncheck "Uncheck "[ ] Add Application Insight to project" you have to:

- REMOVE the folowing packages:

_Uninstall-Package Microsoft.ApplicationInsights.Web -RemoveDependencies  
Uninstall-Package Microsoft.ApplicationInsights.JavaScript -RemoveDependencies_

- DELETE file "ApplicationInsights.config"

#### 2.2. How to remove Authentication?

If you forget to change Authentication to "No Authentication" you have to:

- REMOVE "Account" and "Manage" directories and files:

```
\Northwind.Mvc.AJAX
    \Controllers
        AccountController.cs
         ManageController.cs
    \Models
        AccountViewModels.cs
        IdentityViewModels.cs
        ManageViewModels.cs
    \Views
        \Account
            *.cshtml
        \Manage
            *.cshtml
```

- Instead of INSTALLING Nuget packages, you have to UPDATE them:

_Update-Package Microsoft.Owin.Security -Version 3.0.1  
Update-Package Microsoft.Owin.Security.Cookies -Version 3.0.1  
Update-Package Microsoft.Owin.Security.OAuth -Version 3.0.1_  

#### 2.3. How to remove Roslyn .NET Compiler?

- REMOVE the folowing packages:

_Uninstall-Package Microsoft.CodeDom.Providers.DotNetCompilerPlatform -Version 1.0.1  
Uninstall-Package Microsoft.Net.Compilers -Version 1.2.1_  
