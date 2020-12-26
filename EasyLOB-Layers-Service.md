## Contents

**:books: [EasyLOB Layers](https://github.com/EasyLOB/EasyLOB-1/wiki/EasyLOB-Layers)**

1. [Jobs with Hangfire](#jobs-with-hangfire)

### Jobs with Hangfire

In LOB Application is very common have some long running tasks. This kind of task is a challenge for ASP.NET Applications with timeout limitations, when compared to classic Desktop Applications taht may run as long as they want.

To deal with this kind of task EasyLOB uses [Hangfire](http://hangfire.io). It is a wonderful tool to deal with one-time or recurrent tasks. Chinook Demo Application implements Hangfire in two different ways:

**Chinook.Console Project**, to be used as a Windows Task  
The method **"MainHangfire()"** is responsible for running Hangfire and wait for remote calls to execute, or schedule, tasks.

**Chinook.WindowsService Project**, to be used as a Windows Service  
The method **"OnStart(string[] args)"** is responsible for running Hangfire and waiting for remote calls to execute, or schedule, tasks.

**Chinook.Shell Project**, to be used as a Client  
The methods **"HangfireDemo()"** implements the Client calls for two Tasks:

1. Export Genre TXT
1. Export Genre XLSX

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Hangfire.Client.png)

**Chinook.Service Project**, to be used as the common Library  
It was created to contain the Tasks to be referenced by the two Server implementations and the Client implementation.

Once one of the Servers and a Client are running you may open the following address in your browser and see Hangfire running your Tasks:

**http://localhost:5000/hangfire**

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/Hangfire.Server.png)

Hangfire uses the **Hangfire** SQL Server database, with tables created automatically the first time you run it.
