## Index
* [IsPast](#ispast)
* [IsToday](#istoday)
* [IsFuture](#isfuture)
* [IsBefore](#isbefore)
* [IsAfter](#isafter)
* [IsEqual](#isequal)
* [IsUnix](#isunix)
* [FormatAs](#formatas)

---

### IsPast
Determines whether the subject is a date in the past.

#### Arguments
* `subject` | `DateTime` : The date object upon which to assert the methods behaviour. 

#### Interfaces
```csharp
public string IsPast(DateTime subject);
public static string IsPast(DateTime subject);
public static string IsPast(this DateTime subject);
```

### IsToday
Determines whether the subject is is equal to today's date.

#### Arguments
* `subject` | `DateTime` : The date object upon which to assert the methods behaviour. 

#### Interfaces
```csharp
public string IsToday(DateTime subject);
public static string IsToday(DateTime subject);
public static string IsToday(this DateTime subject);
```

### IsFuture
Determines whether the subject is a date in the future.

#### Arguments
* `subject` | `DateTime` : The date object upon which to assert the methods behaviour. 

#### Interfaces
```csharp
public string IsFuture(DateTime subject);
public static string IsFuture(DateTime subject);
public static string IsFuture(this DateTime subject);
```

### IsBefore
Determines whether the subject came before the given comparitor.

#### Arguments
* `subject` | `DateTime` : The date object upon which to assert the methods behaviour. 
* `comparitor` | `DateTime` : The date object to compare with the subject.

#### Interfaces
```csharp
public string IsBefore(DateTime subject,  DateTime comparitor);
public static string IsBefore(DateTime subject,  DateTime comparitor);
public static string IsBefore(this DateTime subject,  DateTime comparitor);
```

### IsEqual
Determines whether the subject is equal to the provided comparitor.

#### Arguments
* `subject` | `DateTime` : The date object upon which to assert the methods behaviour. 
* `comparitor` | `DateTime` : The date object to compare with the subject.

#### Interfaces
```csharp
public string IsEqual(DateTime subject,  DateTime comparitor);
public static string IsEqual(DateTime subject,  DateTime comparitor);
public static string IsEqual(this DateTime subject,  DateTime comparitor);
```

### ToUnix
Converts the subject to a unix timestamp.

#### Arguments
* `subject` | `DateTime` : The date object upon which to assert the methods behaviour. 

#### Interfaces
```csharp
public long ToUnix(DateTime subject);
public static long ToUnix(DateTime subject);
public static long ToUnix(this DateTime subject);
```

### FormatAs
Converts the subject to a unix timestamp.

#### Arguments
* `subject` | `DateTime` : The date object upon which to assert the methods behaviour. 
* `pattern` | `string` : The [.NET string format code](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.tostring?view=net-6.0) to format the date to.

#### Interfaces
```csharp
public string FormatAs(DateTime subject, string pattern);
public static string FormatAs(DateTime subject, string pattern);
public static string FormatAs(this DateTime subject, string pattern);
```