## Strings
### Index
* [Deterministic Members](#deterministic-members)
    * [`IsNull(string subject)`](#isnull)
    * [`IsEmpty(string subject)`](#isempty)
    * [`IsWhitespace(string subject)`](#iswhitespace)
    * [`IsNullOrEmpty(string subject)`](#isnullorempty)
    * [`IsNullOrWhitespace(string subject)`](#isnullorwhitespace)
    * [`IsTitlecase(string subject)`](#istitlecase)
    * [`IsCapitalised(string subject)`](#iscapitalised)
    * [`IsAlpha(string subject)`](#isalpha)
    * [`IsNumeric(string subject)`](#isnumeric)
    * [`IsAlphaNumeric(string subject)`](#isalphanumeric)
    * [`Matches(string subject, string pattern)`](#matches)
* [Fetching Members](#fetching-members)
    * [`Between(string subject, string left, string right)`](#between)
* [Mutative Members](#mutative-members)
    * [`Explode(string subject, char[] separators)`](#explode)
    * [`Implode(char separator, ICollection<string> substrings)`](#implode)
    * [`Titlecase(string subject)`](#titlecase)
    * [`Capitalise(string subject)`](#capitalise)

# Deterministic Members
### IsNull
Determines whether the given subject is `null`.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public bool IsNull(string subject);
public static bool IsNull(string subject);
public static bool IsNull(this string subject);
```

### IsEmpty
Determines whether the given subject is empty.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public bool IsEmpty(string subject);
public static bool IsEmpty(string subject);
public static bool IsEmpty(this string subject);
```

### IsWhitespace
Determines whether the given subject is whitespace.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public bool IsWhitespace(string subject);
public static bool IsWhitespace(string subject);
public static bool IsWhitespace(this string subject);
```

### IsNullOrEmpty
Determines whether the given subject is `null` or `empty`.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public bool IsNullOrEmpty(string subject);
public static bool IsNullOrEmpty(string subject);
public static bool IsNullOrEmpty(this string subject);
```

### IsNullOrWhitespace
Determines whether the given subject is `null`, `empty`, or `whitespace`.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public bool IsNullOrWhitespace(string subject);
public static bool IsNullOrWhitespace(string subject);
public static bool IsNullOrWhitespace(this string subject);
```

### IsTitlecase
Determines whether the given subject has title casing.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.

#### Interfaces
```csharp
public bool IsTitlecase(string subject);
public static bool IsTitlecase(string subject);
public static bool IsTitlecase(this string subject);
```

### IsCapitalised
Determines whether the given string features a capitalised first word. 

#### Arguments
* `subject` | `string`: The string upon which the method should operate.

#### Interfaces
```csharp
public bool IsCapitalised(string subject);
public static bool IsCapitalised(string subject);
public static bool IsCapitalised(this string subject);
```

### IsAlpha
Determines whether the given subject is formed of alpha-only characters.

#### Arguments
* `subject` | `string`: The string upon which the method should operate.

#### Interfaces
```csharp
public bool IsAlpha(string subject);
public static bool IsAlpha(string subject);
public static bool IsAlpha(this string subject);
```

### IsNumeric
Determines whether the given subject is formed of numeric-only characters.

#### Arguments
* `subject` | `string`: The string upon which the method should operate.

#### Interfaces
```csharp
public bool IsNumeric(string subject);
public static bool IsNumeric(string subject);
public static bool IsNumeric(this string subject);
```

### IsAlphaNumeric
Determines whether the given subject is formed of alphanumeric characters.

#### Arguments
* `subject` | `string`: The string upon which the method should operate.

#### Interfaces
```csharp
public bool IsAlphaNumeric(string subject);
public static bool IsAlphaNumeric(string subject);
public static bool IsAlphaNumeric(this string subject);
```

### Matches
Determines whether the given subject matches the given regex pattern.

#### Arguments
* `subject` | `string`: The string upon which to assert the behaviour of the method.
* `pattern` | `string`: The Regex pattern to inspect the string against.

#### Interfaces
```csharp
public bool Matches(string subject, string pattern);
public static bool Matches(string subject, string pattern);
public static bool Matches(this string subject, string pattern);
```

# Fetching Members
### Between
Retrieves the section of the string located between the given bookends.

#### Arguments
* `subject` | `string`: The string upon which the method should operate.
* `left` | `string`: The string to start the subsection at.
* `right` | `string`: The string to end the subsection at.

#### Interfaces
```csharp
public string Between(string subject string left, string right);
public static string Between(string subject string left, string right);
public static string Between(this string subject string left, string right);
```

# Mutative Members
### Explode
Explode the given string into a collection, delimited by the given separator(s).

#### Arguments
* `subject` | `string`: The string upon which the method should operate.
* `separators` | `string`: The array of separators to split the string by.

#### Interfaces
```csharp
public ICollection<string> Explode(string subject, char[] separators);
public static ICollection<string> Explode(string subject, char[] separators);
public static ICollection<string> Explode(this string subject, char[] separators);
```

### Implode
Implode the given collection of strings to a single string using the given separator.

#### Arguments
* `separator` | `char`: The delimiter character to join the strings by.
* `substrings` | `ICollection<string>`: The substrings to be joined together.

#### Interfaces
```csharp
public string Implode(char separator, ICollection<string> substrings);
public static string Implode(char separator, ICollection<string> substrings);
```

### Titlecase
Convert the given string to title case.

#### Arguments
* `subject` | `string`: The string upon which the method should operate.

#### Interfaces
```csharp
public string Titlecase(string subject);
public static string Titlecase(string subject);
public static string Titlecase(this string subject);
```
### Capitalise
Convert the given string to have one with a capitalised first word.

#### Arguments
* `subject` | `string`: The string upon which the method should operate.

#### Interfaces
```csharp
public string Capitalise(string subject);
public static string Capitalise(string subject);
public static string Capitalise(this string subject);
```