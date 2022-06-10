## Index
* [IsParsable](#isparsable)
* [Serialize](#serialize)
* [Deserialize](#deserialize)
    * [Overload (1/2)](#overload-12)
    * [Overload (2/2)](#overload-22)

---

### IsParsable
Determine whether a given string contains valid JSON.

#### Arguments
* `subject` | `string` : The string upon which to assert the methods behaviour. 

#### Interfaces
```csharp
public string IsParsable(string subject);
public static string IsParsable(string subject);
public static string IsParsable(this string subject);
```

### Serialize
Serialize an object to JSON.

#### Arguments
* `subject` | `T` : The `Type` upon which to assert the methods behaviour. 
* `pascalCase` | `bool` [`true`] : Serialize the provided object property keys to pascal case.

#### Interfaces
```csharp
public string Serialize(T subject, bool pascalCase = true);
public static string Serialize(T subject, bool pascalCase = true);
public static string Serialize(this T subject, bool pascalCase = true);
```

### Deserialize
#### Overload (1/2)
Deserialize a JSON string to the given object type.

#### Arguments
* `json` | `string` : The JSON string upon which to assert the methods behaviour. 
* `caseInsensitive` | `bool` [`true`] : Deserialize the provided JSON with case-sensitive property parsing.

#### Interfaces
```csharp
public string Deserialize(string json, bool caseInsensitive = true) where T : new();
public static string Deserialize(string json, bool caseInsensitive = true) where T : new();
public static string Deserialize(this string json, bool caseInsensitive = true) where T : new();
```

#### Overload (2/2)
Deserialize a JSON string to the given object type.

#### Arguments
* `json` | `JsonElement` : The JSON element upon which to assert the methods behaviour. 
* `caseInsensitive` | `bool` [`true`] : Deserialize the provided JSON with case-sensitive property parsing.

#### Interfaces
```csharp
public string Deserialize(JsonElement json, bool caseInsensitive = true) where T : new();
public static string Deserialize(JsonElement json, bool caseInsensitive = true) where T : new();
public static string Deserialize(this JsonElement json, bool caseInsensitive = true) where T : new();
```