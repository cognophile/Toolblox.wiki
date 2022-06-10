## Index
* [IsNull](#isnull)
* [IsNotNull](#isnotnull)
* [Clone](#clone)

---

### IsNull
Determines whether the object being called upon is null.

#### Arguments
* `subject` | `object` : The object upon which to assert the methods behaviour. 

#### Interfaces
```csharp
public string IsNull(object subject);
public static string IsNull(object subject);
public static string IsNull(this object subject);
```

### IsNotNull
Determines whether the object being called upon is not null.

#### Arguments
* `subject` | `object` : The object upon which to assert the methods behaviour. 

#### Interfaces
```csharp
public string IsNotNull(object subject);
public static string IsNotNull(object subject);
public static string IsNotNull(this object subject);
```

### Clone
Deep clone the called-upon object.

#### Arguments
* `subject` | `T` : The object upon which to assert the methods behaviour. 

#### Interfaces
```csharp
public string Clone<T>(T subject);
public static string Clone<T>(T subject);
public static string Clone<T>(this T subject);
```