## Contents

**:books: [EasyLOB Layers](https://github.com/EasyLOB/EasyLOB-1/wiki/EasyLOB-Layers)**

1. [Navigation](#navigation)
1. [FAQ](#faq)
    - [How to get more than one property value from Lookup?](#how-to-get-more-than-one-property-value-from-lookup)
    - [How to make a property Invisible?](#how-to-make-a-property-invisible)
    - [How to make a property Read-Only?](#how-to-make-a-property-read-only)

### Navigation

EasyLOB creates just one "Collection View" and one "Edit View" for every entity, following the DRY Design Principle. For instance, below you find the Album and Artist Views:

```
Album
    MASTER Album Collection View (Grid)
        Album Item View
Artist
    MASTER Artist Collection View (Grid)
        Artist Item View
            DETAIL Album Collection View (Grid)
                Album Item View
```

As you can see, the "Album Item View" is called from "Album Collection View" and from "Artist Item View". To return to the correct URL, after calling the "Item View", EasyLOB creates a Dictionary to keep the URL it must return to, saving it to the Browser Session. The code is a little bit different depending if you are using or not AJAX:

```csharp
// ASP.NET MVC

public class AlbumController : BaseControllerSCRUDApplication<AlbumDTO, Album>
{
    public ActionResult Index(int? masterArtistId = null)
    {
        ClearUrlDictionary();        
        ...
    }

    public ActionResult Search(string masterControllerAction = null, int? masterArtistId = null)
    {
        WriteUrlDictionary();        
        ...
    }

    public ActionResult Create(AlbumItemModel albumItemModel)
    {
        ...        
        return RedirectToUrlDictionary();        
        ...
    }

    public ActionResult Update(AlbumItemModel albumItemModel)
    {
        ...        
        return RedirectToUrlDictionary();
        ...
    }

    public ActionResult Delete(AlbumItemModel albumItemModel)
    {
        ...
        return RedirectToUrlDictionary();        
        ...
    }

}
```

```csharp
// ASP.NET MVC AJAX

public class AlbumController : BaseControllerSCRUDApplication<AlbumDTO, Album>
{
    public ActionResult Index(int? masterArtistId = null)
    {
        ClearUrlDictionary();
        ...
    }

    public ActionResult Search(string masterUrl = null, string masterControllerAction = null, int? masterArtistId = null)
    {
        WriteUrlDictionary(masterUrl);
        ...
    }

    public ActionResult Create(AlbumItemModel albumItemModel)
    {
        ...
        return JsonResultSuccess(new { uri = ReadUrlDictionary() });
        ...
    }

    public ActionResult Update(AlbumItemModel albumItemModel)
    {
        ...
        return JsonResultSuccess(new { uri = ReadUrlDictionary() });
        ...
    }

    public ActionResult Delete(AlbumItemModel albumItemModel)
    {
        ...
        return JsonResultSuccess(new { uri = ReadUrlDictionary() });
        ...
    }
}
```

```csharp
public class BaseController : Controller
{
    protected void ClearUrlDictionary()
    {
        HttpContext.Session[MvcDefaults.UrlDictionarySessionName] = null;
    }

    protected void WriteUrlDictionary(string uri = null)
    {
        MvcHelper.WriteUrlDictionary(HttpContext, ControllerContext.RouteData.Values["controller"].ToString(), uri);
    }

    protected string ReadUrlDictionary()
    {
        return MvcHelper.ReadUrlDictionary(HttpContext, ControllerContext.RouteData.Values["controller"].ToString());
    }

    protected ActionResult RedirectToUrlDictionary()
    {
        return Redirect(ReadUrlDictionary());
    }
}
```

The URL Dictionary is implemented in the **MVCHelper** Class of the **EasyLOB.Library.Mvc** Project:

```csharp
public static partial class MvcHelper
{
    public static void ClearUrlDictionary(HttpContextBase httpContext)
    {
        httpContext.Session[MvcDefaults.UrlDictionarySessionName] = null;
    }

    private static void SetUrlDictionary(HttpContextBase httpContext, Dictionary<string, string> dictionary)
    {
        httpContext.Session[MvcDefaults.UrlDictionarySessionName] = dictionary;
    }

    private static Dictionary<string, string> GetUrlDictionary(HttpContextBase httpContext)
    {
        if (httpContext.Session[MvcDefaults.UrlDictionarySessionName] == null)
        {
            httpContext.Session[MvcDefaults.UrlDictionarySessionName] = new Dictionary<string, string>();
        }

        return (Dictionary<string, string>)httpContext.Session[MvcDefaults.UrlDictionarySessionName];
    }

    public static void WriteUrlDictionary(HttpContextBase httpContext, string controller, string url = null)
    {
        url = String.IsNullOrEmpty(url) ? httpContext.Request.Url.AbsoluteUri : url;

        Dictionary<string, string> dictionary = GetUrlDictionary(httpContext);

        if (!dictionary.ContainsKey(controller))
        {
            dictionary.Add(controller, url);
        }
        else
        {
            dictionary[controller] = url;
        }

        SetUrlDictionary(httpContext, dictionary);
    }

    public static string ReadUrlDictionary(HttpContextBase httpContext, string controller)
    {
        string result = "";

        Dictionary<string, string> dictionary = GetUrlDictionary(httpContext);
        if (dictionary.ContainsKey(controller))
        {
            result = (string)dictionary[controller];
        }

        return result;
    }

    public static string RenderUrlDictionary(HttpContextBase httpContext)
    {
        string result = "";

        Dictionary<string, string> urlDictionary = GetUrlDictionary(httpContext);
        int dictionaryIndex = 0;
        foreach (KeyValuePair<string, string> pair in urlDictionary)
        {
            result += ("[ " + dictionaryIndex++.ToString() + " ][ " + pair.Key + " ] => " + pair.Value + "<br />");
        }

        return (String.IsNullOrEmpty(result) ? result : "<br >" + result);
    }
}
```

If you want to see the current state of the URL Dictionary just uncomment the follwing line in the "_Layout.cshtml" file:

```html
<div class="container body-content">
    @*
    @Html.Raw(ZLibrary.Mvc.MvcHelper.RenderUrlDictionary(Context))
    *@
</div>
```

### FAQ

#### How to get more than one property value from Lookup?

The "Lookup View" is responsible for getting an Entity Key and Description in an "Item View". Normally, the "Lookup View" returns just the values for these two properties, but you may include other properties. Below you find the code responsible for bringing the "Unit Price" from "Track Lookup" in the "Invoice Line Item View":

```html
<div id="Group_InvoiceLine_TrackId" class="@AppDefaults.CssClassGroup col-md-6">
    @Html.Label(@TrackResources.EntitySingular, new { @class = AppDefaults.CssClassLabelRequired })
    @Html.EditorFor(model => model.InvoiceLine.TrackId, new { id = "InvoiceLine_TrackId", htmlAttributes = new { @class = AppDefaults.CssClassEditor } })                    
    @Html.Action("Lookup", "Track", new
    {
        Text = trackText,
        ValueId = "InvoiceLine_TrackId",
        Elements = new List<LookupModelElement>() {
            new LookupModelElement("InvoiceLine_UnitPrice", "UnitPrice")
        }
    })
    @Html.ValidationMessageFor(model => model.InvoiceLine.TrackId, "", new { @class = AppDefaults.CssClassValidator })
</div>

<div id="Group_InvoiceLine_UnitPrice" class="@AppDefaults.CssClassGroup col-md-2">
    @Html.LabelFor(model => model.InvoiceLine.UnitPrice, new { @class = AppDefaults.CssClassLabelRequired })
    @Html.EditorFor(model => model.InvoiceLine.UnitPrice, new { id = "InvoiceLine_UnitPrice", htmlAttributes = new { @class = AppDefaults.CssClassEditor } })
    @Html.ValidationMessageFor(model => model.InvoiceLine.UnitPrice, "", new { @class = AppDefaults.CssClassValidator })
</div>
```

#### How to make a property Invisible?

To make a property from an "Item View" invisible you have two options: JavaScript or HTML.

Using JavaScript you can modify the jQuery "ready()" function as shown in the code below:

```html
<div id="Group_Invoice_InvoiceId" class="@AppDefaults.CssClassGroup col-md-2">
    @Html.LabelFor(model => model.Invoice.InvoiceId, new { @class = AppDefaults.CssClassLabelRequired })
    @Html.EditorFor(model => model.Invoice.InvoiceId, new { id = "Invoice_InvoiceId", htmlAttributes = new { @class = AppDefaults.CssClassEditor } })
    @Html.ValidationMessageFor(model => model.Invoice.InvoiceId, "", new { @class = AppDefaults.CssClassValidator })
</div>
```

```javascript
$(function () {
    ...
    $("#Group_Invoice_CustomerId").hide();
});
```

Using HTML you can create a HTML Hidden Control as shown in the code below:

```html
@Html.HiddenFor(model => model.ControllerAction)
```

#### How to make a property Read-Only?

To make a property from an "Item View" read-only you can modify the jQuery "ready()" function as shown in the code below:

```html
<div id="Group_Invoice_InvoiceDate" class="@AppDefaults.CssClassGroup col-md-2">
    @Html.LabelFor(model => model.Invoice.InvoiceDate, new { @class = AppDefaults.CssClassLabelRequired })
    @Html.EditorFor(model => model.Invoice.InvoiceDate, new { id = "Invoice_InvoiceDate", htmlAttributes = new { @class = AppDefaults.CssClassEditor } })
    @Html.ValidationMessageFor(model => model.Invoice.InvoiceDate, "", new { @class = AppDefaults.CssClassValidator })
</div>
```

```javascript
$(function () {
    ...
    $("#Invoice_InvoiceDate").attr("readonly", true);
});
```