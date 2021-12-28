## Index
* [Deterministic Members](#deterministicmembers)
    * [`IsNull(string subject)`](#isnull)
    * [`IsNullOrEmpty(string subject)`](#isnullorempty)
    * [`IsNullOrWhitespace(string subject)`](#isnullorwhitespace)

* [Fetching Members](#fetchingmembers)
* [Mutative Members](#mutativemembers)

# Deterministic Members
### IsNull
Determines whether the given subject is `null`.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public static bool IsNull(string subject);
public static bool IsNull(this string subject);
```

### IsNullOrEmpty
Determines whether the given subject is `null` or `empty`.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public static bool IsNullOrEmpty(string subject);
public static bool IsNullOrEmpty(this string subject);
```

### IsNullOrWhitespace
Determines whether the given subject is `null`, `empty`, or `whitespace`.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public static bool IsNullOrWhitespace(string subject);
public static bool IsNullOrWhitespace(this string subject);
```

# Fetching Members
# Mutative Members
