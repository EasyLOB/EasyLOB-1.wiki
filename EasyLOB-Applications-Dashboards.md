## Contents

**:computer: [EasyLOB Applications](https://github.com/EasyLOB/EasyLOB-1/wiki/easylob-applications)**

1. [Syncfusion Dashboards](#syncfusion-dashboards)
1. [PowerBI Dashboards](#powerbi-dashboards)

### Syncfusion Dashboards

Dasboards need the installation of **Syncfusion Dashboard Platform** "Dashboard Platform SDK" and "Dashboard Designer". To support Dashboards the EasyLOB should include the following files:

```
%PROGRAMFILES(X86)%\Syncfusion\Dashboard Platform SDK\assets\fonts
%PROGRAMFILES(X86)%\Syncfusion\Dashboard Platform SDK\assets\themes
%PROGRAMFILES(X86)%\Syncfusion\Dashboard Platform SDK\assets\scripts

\Content
    \ej
        \dashboard
            \fonts
                *
            \themes
                *
\Scripts
    \ej
        \dashboard
            *
```

The dashboards created for Chinook Demo Application are available in the following directory:

```
C:\GitHub\EasyLOB-Chinook\Chinook.Mvc\Dashboards\Syncfusion
```

### PowerBI Dashboards

PowerBI is the Microsoft cloud platform for Dashboards.

The dashboards created for Chinook Demo Application are available in the following directory:

```
C:\GitHub\EasyLOB-Chinook\Chinook.Mvc\Dashboards\PowerBI
```

Once you create a Dashboard just publish it in your account and get the embed code, like the example below:

```
<iframe width="933" height="700" src="https://app.powerbi.com/view?r=eyJrIjoiYTRjOWRiMGEtNzEzMS00ZGE1LTkwZGItODQ0OGYxZGM3ZmFmIiwidCI6IjIyZmY3NWIyLTViYjItNGFlYy1iNDIyLWE3NjAyYWFmMzk0NSJ9" frameborder="0" allowFullScreen="true"></iframe>
```
