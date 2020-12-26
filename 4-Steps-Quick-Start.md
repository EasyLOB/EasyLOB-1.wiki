## Contents

* [Step 1 - Clone GitHub EasyLOB Repositories](#step-1---clone-github-easylob-repositories)
* [Step 2 - Create SQL Server Databases](#step-2---create-sql-server-databases)
* [Step 3 - Install Syncfusion Essential Studio - Community License](#step-3---install-syncfusion-essential-studio---community-license)
* [Step 4 - Run Chinook Demo Application](#step-4---run-chinook-demo-application)

Below you find the 4 steps necessary to run the EasyLOB Chinook Demo Applications: it's the easier way to start with EasyLOB.

### Step 1 - Clone GitHub EasyLOB Repositories
The minium installation for EasyLOB Chinook Demo requires two GitHub repositories:

_EasyLOB: https://github.com/EasyLOB/EasyLOB  
EasyLOB Chinook Demo: https://github.com/EasyLOB/EasyLOB-Chinook_

Just clone both repositories under the same local disk directory, for instance, "GitHub":

```
\GitHub
    \EasyLOB
    \EasyLOB-Chinook
```

### Step 2 - Create SQL Server Databases
The EasyLOB Chinook Demo may use up to three different databases:

_Chinook  
EasyLOBAuditTrail  
EasyLOBSecurity_  

The **EasyLOBAuditTrail** and the **EasyLOBSecurity** databases may be created inside the **Chinook** database. If you do so, just change the connection strings below and run all scripts inside the same **Chinook** database. These databases are referenced in the "Web.config" or "App.config" files of the Applications:

```xml
<connectionStrings>
  <!-- !!! SQL Server -->
  <add name="Chinook" connectionString="Data Source=.;Initial Catalog=Chinook;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
  <add name="AuditTrail" connectionString="Data Source=.;Initial Catalog=EasyLOBAuditTrail;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
  <add name="Security" connectionString="Data Source=.;Initial Catalog=EasyLOBSecurity;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=True;Persist Security Info=True;" providerName="System.Data.SqlClient" />
</connectionStrings>
```

The **Chinook** database script is available at the following site:

[Chinook Database](https://chinookdatabase.codeplex.com)

Just execute the "Chinook_SqlServer_AutoIncrementPKs.sql" script. Execute the script below to create the **CustomerDocument** table used to demonstrate EDM features:

```
\GitHub\EasyLOB-Chinook\sql\SQLServer\Chinook.CREATE.CustomerDocument.sql
```

The **EasyLOBAuditTrail** database script is available in the following directory:

```
\GitHub\EasyLOB\sql\SQLServer\AuditTrail.CREATE.sql
```

The **EasyLOBSecurity** database scripts are available in the following directory, and must be executed in the order below:

```
\GitHub\EasyLOB\sql\SQLServer\Security.CREATE.Identity.sql
\GitHub\EasyLOB\sql\SQLServer\Security.CREATE.Activity.sql
\GitHub\EasyLOB\sql\SQLServer\Security.INSERT.sql
```

Roles, Users and Activities are created:

```
Role: Administrators
User Name: administrator
Password: P@ssw0rd  
e-mail: administrator@gmail.com

Role: Users
User Name: user
Password: P@ssw0rd  
e-mail: user@gmail.com
```

Don't worry about Authorizations if you log as "administrator", because you will have full access to the whole application.

### Step 3 - Install Syncfusion Essential Studio - Community License

The Syncfusion Essential Studio is required to run EasyLOB. In January/2015 Syncfusion released a Community Edition, available for free under certain conditions (similar to Visual Studio Community conditions):

[Syncfusion Essential Studio Community Edition](http://www.syncfusion.com/products/communitylicense)

Once you register in Syncfusion site, for free, you get access to the Licence Keys and the Downloads:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Syncfusion.Licence.png)

### Step 4 - Run Chinook Demo Application

:warning:  
**It's important to follow the order below to get NuGet packages in the right place.**

**First**  
Open the **EasyLOB** Solution, download NugetPackages (it may take some time...) and compile.

**Second**  
Open the **EasyLOB-Chinook** Solution, download the NuGet Packages (it may take some time...), compile and run the "Chinook.Mvc" or "Chinook.Mvc.AJAX" applications.
