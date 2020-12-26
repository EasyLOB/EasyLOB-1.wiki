## Contents

1. [Enterprise Document Management - EDM](#enterprise-document-management---edm)
1. [INI](#ini)
1. [Mail](#mail)

#### Enterprise Document Management EDM

"EDM Library" implements **File Attachments Feature** of EDM Technology. There are two technologies available for Dependency Injection:

* **File System** to save files directly to disk.
* **FTP** to save files to a FTP Server.

Configuration for EDM is defined in the Web.config or App.config files in the root application:

```xml
<configuration>
  <appSettings>
    <!-- !!! EasyLOB Extensions EDM -->
    <add key="EDM.FileSystemDirectory" value="C:/EDM" />
    <add key="EDM.FTPServer" value="www.easylob.com" />
    <add key="EDM.FTPPort" value="21" />
    <add key="EDM.FTPUser" value="user" />
    <add key="EDM.FTPPassword" value="password" />
    <add key="EDM.FTPRoot" value="EDM" />
  </appSettings>
</configuration>
```

Files are always related (attached) to a single record of an Entity. There are two ways of defining the final location and name of the file:

* The library defines the location and name based on the Entity name and the Primary Key of record. 
* You define the location and name.

Below you find an example of methods for this two options:

```csharp
/// <summary>
/// Write file.
/// </summary>
/// <param name="entityName">File entity name</param>
/// <param name="key">File key</param>
/// <param name="fileType">File type</param>
/// <param name="file">File</param>
/// <returns>Ok ?</returns>
bool WriteFile(string entityName, int key, ZFileTypes fileType, byte[] file);

/// <summary>
/// Write file.
/// </summary>
/// <param name="edmFilePath"></param>
/// <param name="file">File</param>
/// <returns>Ok ?</returns>
bool WriteFile(string edmFilePath, byte[] file);
```

Below you find an example of the directories and files for the first option. It is devided in directories, created for every 100 files, to make it easier to manage the files: this feature may be changed in the source-code.

```
\EDM
    \CustomerDocument
        \000000000
            \000000001.png
            \000000002.pdf
            \...
            \000000100.png
        \000000100
            \000000001.jpg
            \...
```

As an example of EDM the Chinook Demo Application implements the "CustomerDocument" table to attach dicuments to "Customers". You find the SQL script used to create this table (not part of Chinook database) in the following directory:

```
\EasyLOB-Chinook\sql\SQLServer\Chinook.CREATE.CustomerDocument.sql
```

#### INI

**INI Library** implements an INI Files Manager using [INI Parser](https://www.nuget.org/packages/ini-parser) third-party Library. It is important to enable Ad-hoc menu changes based on resources in (interpreted) .INI files, instead of (compiled) .RESX files.

#### Mail

**Mail Library** implements an Mail Manager using standard .NET libraries. It requires the following settings, of a valid e-mail account, in "Web.config" or "App.config" files:

```xml
<system.net>
  <mailSettings>
    <smtp from="email@gmail.com">
      <network enableSsl="true" host="smtp.gmail.com" port="587" userName="email@gmail.com" password="password" defaultCredentials="false"/>
    </smtp>
  </mailSettings>
</system.net>
```
