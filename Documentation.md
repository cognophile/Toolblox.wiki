This page details the interface and behavioural documentation for the Toolblox library. 

The documentation is broken down into the various `blocks` which form the suite of behaviour. Within each page, each method will be described with its variant interfaces - instance, static, and extension. 

### Toolblox
Access the suite of the functionality provided by the library via this class and its members. Alternative access to a select functionality set is also available via the Extensions namespace of the library. 

#### Members
```csharp

```

#### Interfaces
##### Instances
```
using Cognophile.Toolblox;
...

public static void DoSomething(string myString)
{
    ...
    Toolblox blox = new();
    bool result = blox.Strings.IsNull(myString);
    ...
}
```

##### Statically
```
using Cognophile.Toolblox;
...

public static void DoSomething(string myString)
{
    ...
    var result = Toolblox.Strings.IsNull(myString);
    ...
}
```

##### Extensions
```
using Cognophile.Toolblox.Extensions;
...

public static void DoSomething(string myString)
{
    ...
    var result = myString.IsNull();
    ...
}
```

