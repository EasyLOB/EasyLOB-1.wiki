## Contents

* [Firefox does not show some images](#firefox-does-not-show-some-images)
* [NHibernate ASP.NET Identity does not work](#nhibernate-asp.net-identity-does-not-work)
* [Ok Button moves up after submitting AJAX](#ok-button-moves-up-after-submitting-ajax)

<hr />

### Firefox does not some images

Firefox shows the "Alternate Text" of some images instead of the image itself, but Chrome and Internet Explorer show it perfectly.
See the "Backward Button" and globalization "Flag" icons in the images below: 

**Chrome**  
![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/KnownIssues/Image.Chrome.png)

**Firefox**  
![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/KnownIssues/Image.Firefox.png)

The only way to show the icon is including "display: block;" in style, but then the "Ok" icon is shown below the "Cancel", not beside.

**PROBLEM: Why ?**  

<hr />

###  NHibernate ASP.NET Identity does not work

EasyLOB has two implementations for ASP.NET Identity Persistence: Entity Framework anf NHibernate. NHibernate is based on [ASP.NET Identity NHibernate NuGet Package](https://www.nuget.org/packages/NHibernate.AspNet.Identity), but is still not working. To use NHibernate you have to:
* remove the reference to **"EasyLOB.IdentityEntityFramework"**
* add a reference to **"EasyLOB.IdentityNHibernate"**
* install the package **"NHibernate.AspNet.Identity"**

When you run as application using NHibernate ASP.NET Identity, on top a database schema created by Entity Framework ASP.NET Identity, you will get the following error:

_** Name of column 'applicationuser_key' is invalid **_

**PROBLEM: NHibernate seems to need a different schema ! Where can I find it ?**

<hr />

### Ok Button moves up after submitting AJAX

After submitting any AJAX Form for the first time, the "Ok Button" moves the image up when the mouse is not over it:

![](https://github.com/EasyLOB/EasyLOB-1/wiki/Media/KnownIssues/ButtonOk.png)

**PROBLEM: Why ?**
