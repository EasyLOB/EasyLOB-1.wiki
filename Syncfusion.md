## Contents

1. [Essential Studio](#essential-studio)
1. [Files and Version Update](#files-and-version-update)

### Essential Studio

The **Syncfusion Essential Studio** is required to run EasyLOB. In January/2015 Syncfusion released a Community Edition, available for free under certain conditions (equivalent to Visual Studio Community conditions):

[Syncfusion Essential Studio Community Edition](http://www.syncfusion.com/products/communitylicense)

Once you register in Syncfusion site, for free, you get access to the Licence Keys and the Downloads:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Syncfusion.Licence.png)

### Files and Version Update

Syncfusion delivers 4 Essential Studio Update Volumes per year, and each volume has between 1 and 3 Service Packs:

[Syncfusion Product Version History](https://www.syncfusion.com/downloads/version-history)

It offers a Visual Studio Extension to update your Project to the newer version:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Syncfusion.VSExtensions.png)

But you may also update it manually: below you find the settings that must be changed in **"*.cproj"** and **"Web.config"** files.

The version number of the libraries are related to the target .NET Framework or target ASP.NET MVC:

**Version**: 14.1.0.41  
**Class Libraries for .NET Framework 4.6**: 14.1460.0.41  
**MVC Class Libraries for ASP.NET MVC 5**: 14.1500.0.41  

So, if your are migration from version **13.4.0.63** to version **14.1.0.41** you just need to execute the following replaces in the files below or change the References using Visual Studio:

* replace **13.4460.0.63** by **14.1460.0.41**  
* replace **13.4500.0.63** by **14.1500.0.41**  

Below you find the setting for the Chinook Demo Application based on version **14.1460.0.41**:

**&#42;.csproj**

```
\EasyLOB-Chinook
    \Chinook.Application
        Chinook.Application.csproj
    \Chinook.Mvc
        Chinook.Mvc.csproj
    \Chinook.Mvc.AJAX
        Chinook.Mvc.AJAX.csproj
    \Chinook.UnitTest.xUnit
        Chinook.UnitTest.xUnit.csproj
```

```xml
<Project>
  <ItemGroup>
    <Reference Include="Syncfusion.Compression.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.Core, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=632609b4d040f6b4, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.DocIO.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.EJ, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.EJ.Export, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.EJ.MVC, Version=14.1500.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.EJ.ReportViewer, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.Linq.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.Pdf.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
    <Reference Include="Syncfusion.XlsIO.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89, processorArchitecture=MSIL" />
  </ItemGroup>
</Project>
```


**Web.config**

```
\EasyLOB-Chinook
    \Chinook.Mvc
        Web.config
    \Chinook.Mvc.AJAX
        Web.config
    \Chinook.UnitTest.xUnit
        Chinook.UnitTest.xUnit.csproj
```

```xml
<configuration>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">        
      <!-- Syncfusion -->
      <dependentAssembly>
        <assemblyIdentity name="Syncfusion.Compression.Base" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
	  </dependentAssembly>
	  <dependentAssembly>
        <assemblyIdentity name="Syncfusion.Core" publicKeyToken="632609B4D040F6B4" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
	  </dependentAssembly>
	  <dependentAssembly>
        <assemblyIdentity name="Syncfusion.DocIO.Base" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
	  </dependentAssembly>
	  <dependentAssembly>
        <assemblyIdentity name="Syncfusion.EJ" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
	  </dependentAssembly>
	  <dependentAssembly>
        <assemblyIdentity name="Syncfusion.EJ.Export" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
	  </dependentAssembly>
	  <dependentAssembly>
        <assemblyIdentity name="Syncfusion.EJ.Mvc" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1500.0.41" newVersion="14.1500.0.41" />
	  </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Syncfusion.EJ.ReportViewer" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Syncfusion.Linq.Base" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
	    </dependentAssembly>
	  <dependentAssembly>
        <assemblyIdentity name="Syncfusion.Pdf.Base" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
	  </dependentAssembly>
	  <dependentAssembly>
        <assemblyIdentity name="Syncfusion.XlsIO.Base" publicKeyToken="3d67ed1f87d44c89" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-14.1460.0.41" newVersion="14.1460.0.41" />
	  </dependentAssembly>
    </assemblyBinding>
  </runtime>  
  <system.web>
    <compilation debug="true" targetFramework="4.6">
      <assemblies>
        <!-- Syncfusion -->
        <add assembly="Syncfusion.Compression.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
        <add assembly="Syncfusion.Core, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=632609B4D040F6B4" />
        <add assembly="Syncfusion.DocIO.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
        <add assembly="Syncfusion.EJ, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
        <add assembly="Syncfusion.EJ.Export, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
        <add assembly="Syncfusion.EJ.Mvc, Version=14.1500.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
        <add assembly="Syncfusion.EJ.ReportViewer, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
        <add assembly="Syncfusion.Linq.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
        <add assembly="Syncfusion.Pdf.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
        <add assembly="Syncfusion.XlsIO.Base, Version=14.1460.0.41, Culture=neutral, PublicKeyToken=3d67ed1f87d44c89" />
    </compilation>
  </system.web>
</configuration>
```

Below you find the files that must be updated with files installed by Syncfusion:

```
%PROGRAMFILES(X86)%\Syncfusion\Essential Studio\14.1.0.41\JavaScript\assets\css\web  =>  *min.js
%PROGRAMFILES(X86)%\Syncfusion\Essential Studio\14.1.0.41\JavaScript\assets-src\css\web  =>  *.js

\Content
    \ej
        \web
            \bootstrap-theme
            \common-images
            \default-theme
            ej.widgets.core.bootstrap.css
            ej.widgets.core.bootstrap.less
            ej.widgets.core.bootstrap.min.css
            ej.widgets.core.css
            ej.widgets.core.less
            ej.widgets.core.min.css
            responsive-css
            ribbon-css
```

```
%PROGRAMFILES(X86)%\Syncfusion\Essential Studio\14.1.0.41\JavaScript\assets\scripts\web  =>  *.min.js
%PROGRAMFILES(X86)%\Syncfusion\Essential Studio\14.1.0.41\JavaScript\assets-src\scripts\web  =>  *.js

\Scripts
    \ej
        \cultures
        ej.globalize.js
        ej.globalize.min.js
        ej.unobtrusive.js
        ej.unobtrusive.min.js
        ej.web.all-vsdoc.js
        ej.web.all.js
        ej.web.all.min.intellisense.js
        ej.web.all.min.js
```

```
%PROGRAMFILES(X86)%\Syncfusion\Essential Studio\14.1.0.41\JavaScript\assets\scripts\i18n  =>  *.min.js
%PROGRAMFILES(X86)%\Syncfusion\Essential Studio\14.1.0.41\JavaScript\assets-src\scripts\i18n  =>  *.js

\Scripts
    \ej
        \cultures
            ej.culture.*.js
            ej.culture.*.min.js
```

```
%PROGRAMFILES(X86)%\Syncfusion\Essential Studio\14.1.0.41\JavaScript\assets-src\scripts\l10n\ej.localetexts.*.js  =>  *.js

\Scripts
    \ej
        \cultures
            ej.*.locale.*.js
```