## Index
* [Integers](#integers)
    * [IsZero](#iszero-int)
    * [IsPositive](#ispositive-int)
    * [IsNegative](#isnegative-int)
    * [IsLessThan](#islessthan-int)
    * [IsGreaterThan](#isgreaterthan-int)
    * [IsDivisibleBy](#isdivisubleby-int)
    * [IsMultipleOf](#ismultipleof-int)
    * [AsCurrency](#ascurrency-int)
* [Doubles](#doubles)
    * [IsZero](#iszero-double)
    * [IsPositive](#ispositive-double)
    * [IsNegative](#isnegative-double)
    * [IsLessThan](#islessthan-double)
    * [IsGreaterThan](#isgreaterthan-double)
    * [AsCurrency](#ascurrency-double)
* [Decimals](#decimals)
    * [IsZero](#iszero-decimal)
    * [IsPositive](#ispositive-decimal)
    * [IsNegative](#isnegative-decimal)
    * [IsLessThan](#islessthan-decimal)
    * [IsGreaterThan](#isgreaterthan-decimal)
    * [AsCurrency](#ascurrency-decimal)

---

### Integers
#### IsZero (int)
Determines whether the subject called upon has a zero value.

#### Arguments
* `subject` | `int` : The integer-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsZero(int subject);
public static boolean IsZero(int subject);
public static boolean IsZero(this int subject);
```

#### IsPositive (int)
Determines whether the subject called upon has a positive numeric value.

#### Arguments
* `subject` | `int` : The integer-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsPositive(int subject);
public static boolean IsPositive(int subject);
public static boolean IsPositive(this int subject);
```

#### IsNegative (int)
Determines whether the subject called upon has a negative numeric value.

#### Arguments
* `subject` | `int` : The integer-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsNegative(int subject);
public static boolean IsNegative(int subject);
public static boolean IsNegative(this int subject);
```

#### IsLessThan (int)
Determines whether the subject called upon has a numeric value lower than the specified threshold.

#### Arguments
* `subject` | `int` : The integer-typed variable to assert the methods behaviour upon.
* `threshold` | `int` : The integer-typed variable to compare the subject against.

#### Interfaces
```csharp
public boolean IsLessThan(int subject, int threshold);
public static boolean IsLessThan(int subject, int threshold);
public static boolean IsLessThan(this int subject, int threshold);
```

#### IsGreaterThan (int)
Determines whether the subject called upon has a numeric value greater than the specified threshold.

#### Arguments
* `subject` | `int` : The integer-typed variable to assert the methods behaviour upon.
* `threshold` | `int` : The integer-typed variable to compare the subject against.

#### Interfaces
```csharp
public boolean IsGreaterThan(int subject, int threshold);
public static boolean IsGreaterThan(int subject, int threshold);
public static boolean IsGreaterThan(this int subject, int threshold);
```

#### IsDivisibleBy (int)
Determines whether the subject called upon has a numeric value that is divisible by the specified divisor.

#### Arguments
* `subject` | `int` : The integer-typed variable to assert the methods behaviour upon.
* `divisor` | `int` : The integer-typed variable to determine the divisible state of the subject against.

#### Interfaces
```csharp
public boolean IsDivisibleBy(int subject, int divisor);
public static boolean IsDivisibleBy(int subject, int divisor);
public static boolean IsDivisibleBy(this int subject, int divisor);
```

#### IsMultipleOf (int)
Determines whether the subject called upon has a numeric value that is a multiple of the specified multiplier.

#### Arguments
* `subject` | `int` : The integer-typed variable to assert the methods behaviour upon.
* `multiplier` | `int` : The integer-typed variable to determine the multiplicity state of the subject against.

#### Interfaces
```csharp
public boolean IsMultipleOf(int subject, int multiplier);
public static boolean IsMultipleOf(int subject, int multiplier);
public static boolean IsMultipleOf(this int subject, int multiplier);
```

#### AsCurrency (int)
Format the subject's numeric value to a culture-responsive currency string. 

#### Arguments
* `subject` | `int` : The integer-typed variable to convert to a culture-specific currency string.
* `culture` | `string` : The culture code to format with [defaults to the current `Thread` culture, when null]

#### Interfaces
```csharp
public string AsCurrency(int subject, string culture = null);
public static string AsCurrency(int subject, string culture = null);
public static string AsCurrency(this int subject, string culture = null);
```


---




### Doubles
#### IsZero (double)
Determines whether the subject called upon has a zero value.

#### Arguments
* `subject` | `double` : The double-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsZero(double subject);
public static boolean IsZero(double subject);
public static boolean IsZero(this double subject);
```

#### IsPositive (double)
Determines whether the subject called upon has a positive numeric value.

#### Arguments
* `subject` | `double` : The double-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsPositive(double subject);
public static boolean IsPositive(double subject);
public static boolean IsPositive(this double subject);
```

#### IsNegative (double)
Determines whether the subject called upon has a negative numeric value.

#### Arguments
* `subject` | `double` : The double-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsNegative(double subject);
public static boolean IsNegative(double subject);
public static boolean IsNegative(this double subject);
```

#### IsLessThan (double)
Determines whether the subject called upon has a numeric value lower than the specified threshold.

#### Arguments
* `subject` | `double` : The double-typed variable to assert the methods behaviour upon.
* `threshold` | `double` : The double-typed variable to compare the subject against.

#### Interfaces
```csharp
public boolean IsLessThan(double subject, double threshold);
public static boolean IsLessThan(double subject, double threshold);
public static boolean IsLessThan(this double subject, double threshold);
```

#### IsGreaterThan (double)
Determines whether the subject called upon has a numeric value greater than the specified threshold.

#### Arguments
* `subject` | `double` : The double-typed variable to assert the methods behaviour upon.
* `threshold` | `double` : The double-typed variable to compare the subject against.

#### Interfaces
```csharp
public boolean IsGreaterThan(double subject, double threshold);
public static boolean IsGreaterThan(double subject, double threshold);
public static boolean IsGreaterThan(this double subject, double threshold);
```

#### AsCurrency (double)
Format the subject's numeric value to a culture-responsive currency string. 

#### Arguments
* `subject` | `double` : The double-typed variable to convert to a culture-specific currency string.
* `culture` | `string` : The culture code to format with [defaults to the current `Thread` culture, when null]

#### Interfaces
```csharp
public string AsCurrency(double subject, string culture = null);
public static string AsCurrency(double subject, string culture = null);
public static string AsCurrency(this double subject, string culture = null);
```


---




### Decimals
#### IsZero (decimal)
Determines whether the subject called upon has a zero value.

#### Arguments
* `subject` | `decimal` : The decimal-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsZero(decimal subject);
public static boolean IsZero(decimal subject);
public static boolean IsZero(this decimal subject);
```

#### IsPositive (decimal)
Determines whether the subject called upon has a positive numeric value.

#### Arguments
* `subject` | `decimal` : The decimal-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsPositive(decimal subject);
public static boolean IsPositive(decimal subject);
public static boolean IsPositive(this decimal subject);
```

#### IsNegative (decimal)
Determines whether the subject called upon has a negative numeric value.

#### Arguments
* `subject` | `decimal` : The decimal-typed variable to assert the methods behaviour upon.

#### Interfaces
```csharp
public boolean IsNegative(decimal subject);
public static boolean IsNegative(decimal subject);
public static boolean IsNegative(this decimal subject);
```

#### IsLessThan (decimal)
Determines whether the subject called upon has a numeric value lower than the specified threshold.

#### Arguments
* `subject` | `decimal` : The decimal-typed variable to assert the methods behaviour upon.
* `threshold` | `decimal` : The decimal-typed variable to compare the subject against.

#### Interfaces
```csharp
public boolean IsLessThan(decimal subject, decimal threshold);
public static boolean IsLessThan(decimal subject, decimal threshold);
public static boolean IsLessThan(this decimal subject, decimal threshold);
```

#### IsGreaterThan (decimal)
Determines whether the subject called upon has a numeric value greater than the specified threshold.

#### Arguments
* `subject` | `decimal` : The decimal-typed variable to assert the methods behaviour upon.
* `threshold` | `decimal` : The decimal-typed variable to compare the subject against.

#### Interfaces
```csharp
public boolean IsGreaterThan(decimal subject, decimal threshold);
public static boolean IsGreaterThan(decimal subject, decimal threshold);
public static boolean IsGreaterThan(this decimal subject, decimal threshold);
```

#### AsCurrency (decimal)
Format the subject's numeric value to a culture-responsive currency string. 

#### Arguments
* `subject` | `decimal` : The decimal-typed variable to convert to a culture-specific currency string.
* `culture` | `string` : The culture code to format with [defaults to the current `Thread` culture, when null]

#### Interfaces
```csharp
public string AsCurrency(decimal subject, string culture = null);
public static string AsCurrency(decimal subject, string culture = null);
public static string AsCurrency(this decimal subject, string culture = null);
```
