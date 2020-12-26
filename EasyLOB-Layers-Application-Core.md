## Contents

**:books: [EasyLOB Layers](https://github.com/EasyLOB/EasyLOB-1/wiki/EasyLOB-Layers)**

1. [FAQ](#faq)
    - [How to initialize a property?](#how-to-initialize-a-property)

### FAQ

#### How to initialize a property?

The best place to initilize a property is in the Application Core Layer Models. If you do so, any code, in any layer, will use this initialized value. It is a real bad idea to initialize a property in the Persistence Layer because this value will not be available, for instance, it you create an entity instance in the Application Layer.

The Chinook Demo Application has a nice example on how to initialize the property "Quantity" of entity "InvoiceLine":

```csharp
// InvoiceLine.cs

public partial class InvoiceLine : ZDataBase
{
    public InvoiceLine()
    {
        InvoiceLineId = LibraryDefaults.Default_Int32;
        InvoiceId = LibraryDefaults.Default_Int32;
        TrackId = LibraryDefaults.Default_Int32;
        UnitPrice = LibraryDefaults.Default_Decimal;
        Quantity = LibraryDefaults.Default_Int32;

        // !!!
        Quantity = 1;
    }
}
```

```csharp
// InvoiceLineViewModel.cs

public partial class InvoiceLineViewModel : ZViewBase<InvoiceLineViewModel, InvoiceLineDTO, InvoiceLine>
{
    public InvoiceLineViewModel()
    {
        // !!!
        Quantity = 1;
    }
}
```
