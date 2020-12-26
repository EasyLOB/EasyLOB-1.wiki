## Contents

**:shoe: [Step-by-Step Northwind Contents](https://github.com/EasyLOB/EasyLOB-1/wiki/Step-by-Step)**

1. [Solution](#1-solution)
1. [Projects](#2-projects)
    - [2.1. Class Libraries](#21-class-libraries)
    - [2.2. Visual Studio projects](#22-visual-studio-projects)

### 1. Solution

- CREATE a Directory for Northwind Solution

:warning:  
**Northwind directory must at the same level of EasyLOB directory.**

```
\GitHub
    \EasyLOB
    \Northwind
```

- COPY "Chinook.sln" from EasyLOB Chinook Demo Application and rename to "Northwind.sln"

```
\Northwind\Nortwind.sln
```

- OPEN "Northwind.sln", with a text editor, and REPLACE "Chinook" with "Northwind"
- OPEN "Northwind.sln" Solution, with Visual Studio
- REMOVE "Chinook" Projects, but keep ALL Solution folders and "Z - EasyLOB Core" Projects

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Solution.Northwind.1.png)

### 2. Projects

:warning:  
**"Install-Package" commands include the "-Version" option.  
Please, update the version numbers to the same used by the latest EasyLOB Chinook Demo Application.  
You may find them inside the directory:**

```
\GitHub\EasyLOB-Chinook\packages
```

### 2.1. Class Libraries

For every Class Library Project shown in Step-by-Step do:

- CREATE a standard Class Library Project
- CHANGE the "Target Framework" to ".NET Framework 4.6"
- DELETE "\Class1.cs"
- REMOVE all References, except "System"
- INSTALL Nuget packages
- REFERENCE Class Libraries
- GENERATE files with CodeSmith, if necessary

### 2.2. Visual Studio Projects

For every Visual Studio Project shown in Step-by-Step do:

- CREATE a Visual Studio Project
- CHANGE the "Target Framework" to ".NET Framework 4.6"
- INSTALL Nuget packages
- REFERENCE Class Libraries
- GENERATE files with CodeSmith, if necessary
