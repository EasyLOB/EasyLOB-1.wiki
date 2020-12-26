## :package: DBMS Contents

EasyLOB supports the **DBMSs (Database Management System)** supported by the Persistence APIs implemented by EasyLOB. **Entity Framework**, **NHibernate** and **LINQ to DB** support the main **SQL DBMSs** in the market. **NoSQL DBMSs** are supported by their own APIs.

1. SQL DBMSs
    - [SQLServer](https://github.com/EasyLOB/EasyLOB-1/wiki/DBMS-SQLServer)  
    - [MySQL](https://github.com/EasyLOB/EasyLOB-1/wiki/DBMS-MySQL)  
    - [SQLite](https://github.com/EasyLOB/EasyLOB-1/wiki/DBMS-SQLite)
1. NoSQL DBMSs
    - [MongoDB](https://github.com/EasyLOB/EasyLOB-1/wiki/DBMS-MongoDB)  
    - [RavenDB](https://github.com/EasyLOB/EasyLOB-1/wiki/DBMS-RavenDB) 
    - [Redis](https://github.com/EasyLOB/EasyLOB-1/wiki/DBMS-Redis)  
1. [FAQ](#faq)
    - [How to move a database from SQL to NoSQL DBMS?](#how-to-move-a-database-from-sql-to-nosql-dbms)

### FAQ

#### How to move a database from SQL to NoSQL DBMS?

Moving a legacy database from a SQL DBMS to a NoSQL DBMS, using exactly the same schema is not something you will normally do. SQL and NoSQL databases are different and a database would require a new data model, considering, for instance, NoSQL DBMSs do not enforce a schema and do not perform server-side joins.

The Chinook Demo Application has migration code from **SQL Server** to **MongoDB**, **RavenDB** and **Redis**, just as a "proof-of-concept": a way of use the same DEMO generated code with different DBMS. You will find this code in the **Chinook.Shell** directory.