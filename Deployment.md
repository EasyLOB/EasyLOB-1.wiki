## Contents

1. [Publish](#publish)
1. [Publish Syncfusion Dashboards](#publish-syncfusion-dashboards)
1. [Hosting](#hosting)
1. [Roslyn .NET Compiler](#roslyn-.net-compiler)

### Publish

You may publish an EasyLOB Application using the normal Visual Studio Build + Publish option. Chinook Demo Application has four Publish Profiles already defined:

* Chinook Debug
* Chinook Release
* Chinook AJAX Debug
* Chinook AJAX Release

This profiles publish the Application in the  "C:\IIS" directory:

```
C:\IIS
    Chinook
    ChinookAJAX
```

After publishing the application, just create an IIS Application in you local IIS:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/IIS.png)

### Publish Syncfusion Dashboards

To publish Syncfusion Dashboards you need to install the Dashboard Server Service under IIS running the following program:

```
%LOCALAPPDATA%\Syncfusion\Dashboard\Samples\Common\DashboardServiceInstaller\SyncfusionDashboardServiceInstaller-IIS.exe
```

Also be sure that WCF is installed in IIS:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/IIS.WCF.png)

Finally, set the value of "Dashboard.SyncfusionUrl" to the IIS URL and to the Port you defined during installation:

```xml
<configuration>
  <appSettings>
    <!-- !!! EasyLOB Dashboards Syncfusion -->
    <add key="Dashboard.SyncfusionDirectory" value="~/Dashboards/Syncfusion" />
    <!-- <add key="Dashboard.SyncfusionUrl" value="" /> -->
    <add key="Dashboard.SyncfusionUrl" value="http://localhost:8181/DashboardService.svc" />
  </appSettings>
</configuration>
```

### Hosting

Hosting your application in a Production Server usually requires some changes in your "Web.config" file. Below you find the changes necessary for **GoDaddy** Hosting:

:warning:
**"connectionStrings" must be changed according to your installation**  

```xml
<configuration>
  <connectionStrings>
    <!-- !!! GoDaddy Hosting -->
    <add name="Chinook" connectionString="Data Source=.;Initial Catalog=Chinook;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
    <add name="AuditTrail" connectionString="Data Source=.;Initial Catalog=AuditTrail;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
    <add name="Identity" connectionString="Data Source=.;Initial Catalog=SecurityIdentity;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
    <add name="Security" connectionString="Data Source=.;Initial Catalog=SecurityIdentity;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
  </connectionStrings>
  <system.web>
    <!-- GoDaddy Hosting -->
    <customErrors mode="Off" />
    <trust level="Full" />
  </system.web>
  <!-- GoDaddy Hosting
  <system.codedom>
    <compilers>
      <compiler language="c#;cs;csharp" extension=".cs" type="Microsoft.CodeDom.Providers.DotNetCompilerPlatform.CSharpCodeProvider, Microsoft.CodeDom.Providers.DotNetCompilerPlatform, Version=1.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35" warningLevel="4" compilerOptions="/langversion:6 /nowarn:1659;1699;1701"/>
      <compiler language="vb;vbs;visualbasic;vbscript" extension=".vb" type="Microsoft.CodeDom.Providers.DotNetCompilerPlatform.VBCodeProvider, Microsoft.CodeDom.Providers.DotNetCompilerPlatform, Version=1.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35" warningLevel="4" compilerOptions="/langversion:14 /nowarn:41008 /define:_MYTYPE=\&quot;Web\&quot; /optionInfer+"/>
    </compilers>
  </system.codedom>
  -->
</configuration>
```

### Roslyn .NET Compiler

[Roslyn](https://github.com/dotnet/roslyn) is the new Cross-Platform .NET Compiler. Should you keep Roslyn compiler enabled in the "Web.config" above, inside the "compiler" tag, you would get an error message like this:

**This program is blocked by group policy. For more information, contact your system administrator  
"...\httpdocs\ChinookAJAX\bin\roslyn\csc.exe"**  

But even disabled the 13.8 MB of binaries are still Published with your site in the following director:

```
C:\IIS\ChinookAJAX\bin\roslyn
```

If you do not have interest in C# 6.0, Cross-Platform development or better compiler performance, you may remove Roslyn from your project, before Publishing:

_Uninstall-Package Microsoft.CodeDom.Providers.DotNetCompilerPlatform  
Uninstall-Package Microsoft.Net.Compilers_  

