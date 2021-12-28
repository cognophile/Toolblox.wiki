This page details the interface and behavioural documentation for the Toolblox library. 

The documentation is broken down into the various `blocks` which form the suite of behaviour. Within each page, each method will be described with its variant interfaces - instance, static, and extension. 

### Toolblox
Access the suite of the functionality provided by the library via this class and its members. Alternative access to a select functionality set is also available via the Extensions namespace of the library. 

#### Members
The below members can be accessed statically via the `Toolblox` class, or upon an instance of said class. These encapsulate and provide the functionality of the library in a categorised manner. Documentation for their public members can be found in the right-hand sidebar.
 
```csharp
public static StringBlock Strings;
public static NumberBlock Numbers;
public static CollectionBlock Collections;
public static ObjectBlock Objects;
public static DateBlock Dates;
public static JsonBlock Json;
public static ValidationBlock Validation;
public static MvcBlock Mvc;
public static GuardBlock Guards;
public static TestBlock Tests;
```

#### Interfaces
##### Instances
```csharp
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
```csharp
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
```csharp
using Cognophile.Toolblox.Extensions;
...

public static void DoSomething(string myString)
{
    ...
    var result = myString.IsNull();
    ...
}
```

