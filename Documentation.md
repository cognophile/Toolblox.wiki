This page details the interface and behavioural documentation for the Toolblox library. 

The documentation is broken down into the various `blocks` which form the suite of behaviour. Within each page, each method will be described with its variant interfaces - instance, static, and extension. 

### Toolblox
Access the suite of the functionality provided by the library via this class and its members. Alternative access to a select functionality set is also available via the Extensions namespace of the library. 

#### Members
The below members can be accessed statically via the `Toolblox` class, or upon an instance of said class. These encapsulate and provide the functionality of the library in a categorised manner. Documentation for their public members can be found in the right-hand sidebar.

##### Static
```csharp
public static StringBlock Strings;
public static BooleanBlock Boolean;
public static CollectionBlock Collections;
public static DateBlock Dates;
public static JsonBlock Json;
public static NumberBlock Numbers;
public static ObjectBlock Objects;
```

##### Instance
```csharp
public StringBlock StringBlock;
public BooleanBlock BooleanBlock;
public CollectionBlock CollectionBlock;
public DateBlock DateBlock;
public JsonBlock JsonBlock;
public NumberBlock NumberBlock;
public ObjectBlock ObjectBlock;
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
    bool result = blox.StringBlock.IsNull(myString);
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
using Cognophile.Toolblox.Blocks.Extensions.Strings;
...

public static void DoSomething(string myString)
{
    ...
    var result = myString.IsNull();
    ...
}
```

