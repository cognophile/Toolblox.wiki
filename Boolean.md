## Index
* [ToTextual](#totextual)
* [IsFalse](#isfalse)
* [IsTrue](#istrue)

---

### ToTextual
Returns a textual representation of the boolean value.

#### Arguments
* `subject` | `bool`: The boolean upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public string ToTextual(bool subject);
public static string ToTextual(bool subject);
public static string ToTextual(this bool subject);
```

### IsFalse
Determines whether the boolean value is `false`.

#### Arguments
* `subject` | `bool`: The boolean upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public string IsFalse(bool subject);
public static string IsFalse(bool subject);
public static string IsFalse(this bool subject);
```

### IsTrue
Determines whether the boolean value is `true`.

#### Arguments
* `subject` | `bool`: The boolean upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public string IsTrue(bool subject);
public static string IsTrue(bool subject);
public static string IsTrue(this bool subject);
```