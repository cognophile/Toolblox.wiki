## Index
* [OperationResultState](#operationresultstate)
* [OperationResultBase](#operationresultbase)
* [OperationResult](#operationresult)
    * [HasSucceeded](#hassucceeded)
    * [HasFailed](#hasfailed)
    * [HasCode](#hascode)
    * [HasMessage](#hasmessage)
    * [HasException](#hasexception)
    * [HasContent](#hascontent)
    * [WithSuccess](#withsuccess)
    * [WithFailure](#withfailure)
    * [WithException](#withexception)
    * [WithContent](#withcontent)

---

**Namespace** : `Cognophile.Toolblox.Blocks.Results`

### OperationResultState
* `None` : Value representing no operation state.
* `Success` : Value representing a successful operation state.
* `Failure` : Value representing a failed operation state.
* `Exception` : Value representing whether the operation encountered an exception.

### OperationResultBase
* `T Content { get; set; }` : Property to contain the operation's result.
* `int? Code { get; set; }` : Property to contain the operation's result code.
* `bool? Success { get; set; }` : Property to contain the operation's result success or failure.
* `string Message { get; set; }` : Property to contain the operation's result message.
* `Exception Exception { get; set; }` : Property to contain the operation's result exception.
* `OperationResultState State` : Property to contain the operation's result state.

### OperationResult
A class providing a generalised structure for operation results, such as database or HTTP operations. 

#### Arguments
* `T` : The type of entity or data representing the result of an operation.
* `exception` | `Exception` : The exception representing a result of an operation. 
* `success` | `bool` : The indicator as to whether the operation succeeded or not. 
* `code` | `int` : A numeric indicator depicting the reason for success or failure. 
* `message` | `string` : A textual description of what succeeded or failed. 

### Implementations
* `IOperationResult<T>` : Interface providing a contract to provide the set of operation-centric behaviours. 
* `IOperationResultBase<T>` : Abstract class for providing properties and composing object state.  

#### Interfaces
```csharp
public OperationResult<T>();
public OperationResult<T>(Exception exception);
public OperationResult<T>(bool success, int code = 0, string message = null);
```

### HasSucceeded
Determines whether the operation succeeded. 

#### Interfaces
```csharp
public bool HasSucceeded();
```

### HasFailed
Determines whether the operation failed. 

#### Interfaces
```csharp
public bool HasFailed();
```

### HasCode
Determines whether the operation has a result code. 

#### Interfaces
```csharp
public bool HasCode();
```

### HasMessage
Determines whether the operation has a result message. 

#### Interfaces
```csharp
public bool HasMessage();
```

### HasException
Determines whether the operation encountered an exception. 

#### Interfaces
```csharp
public bool HasException();
```

### HasContent
Determines whether the operation result has non-null content.

#### Interfaces
```csharp
public bool HasContent();
```

### WithContent
Sets the operation's resulting content value of the specified type.

#### Interfaces
```csharp
public IOperationResult<T> WithContent(T content);
```

### WithException
Sets the operation's failed exception state with the exception details.

#### Interfaces
```csharp
public IOperationResult<T> WithException(Exception exception);
```

### WithSuccess
#### Overload (1/3)
Declares the operation result to have a succeeded state.

#### Interfaces
```csharp
public IOperationResult<T> WithSuccess();
```

#### Overload (2/3)
Declares the operation result to have a succeeded state, with result code.

#### Interfaces
```csharp
public IOperationResult<T> WithSuccess(int code);
```

#### Overload (3/3)
Declares the operation result to have a succeeded state, with result code and message.

#### Interfaces
```csharp
public IOperationResult<T> WithSuccess(int code, string message);
```

### WithFailure
#### Overload (1/3)
Declares the operation result to have a failed state.

#### Interfaces
```csharp
public IOperationResult<T> WithFailure();
```

#### Overload (2/3)
Declares the operation result to have a failed state, with result code.

#### Interfaces
```csharp
public IOperationResult<T> WithFailure(int code);
```

#### Overload (3/3)
Declares the operation result to have a failed state, with result code and message.

#### Interfaces
```csharp
public IOperationResult<T> WithFailure(int code, string message);
```