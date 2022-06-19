This page details the interface and behavioural documentation for the Toolblox library. 

The documentation is broken down into the various `Blocks` which form the suite of behaviour. Within each page, each method will be described with its variant interfaces - instance, static, and extension. 

### Toolblox
Access the suite of the functionality provided by the library via this class and its members. Alternative access to a select functionality set is also available via the Extensions namespace of the library. 

#### Implements
* `IToolblox` : Provides contractual assurance of instance properties on the implementor. 

#### Members
The below members can be accessed statically via the `Toolblox` class, or upon an instance of said class. These encapsulate and provide the functionality of the library in a categorised manner. Documentation for their public members can be found in the right-hand sidebar.

##### Static
```csharp
public static StringBlock Strings { get; } = new();
public static BooleanBlock Boolean { get; } = new();
public static CollectionBlock Collections { get; } = new();
public static DateBlock Dates { get; } = new();
public static JsonBlock Json { get; } = new();
public static NumberBlock Numbers { get; } = new();
public static ObjectBlock Objects { get; } = new();
```

##### Instance
```csharp
public StringBlock StringBlock { get; } = new();
public BooleanBlock BooleanBlock { get; } = new();
public CollectionBlock CollectionBlock { get; } = new();
public DateBlock DateBlock { get; } = new();
public JsonBlock JsonBlock { get; } = new();
public NumberBlock NumberBlock { get; } = new();
public ObjectBlock ObjectBlock { get; } = new();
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

