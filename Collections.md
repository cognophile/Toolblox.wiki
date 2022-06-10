## Index
* [IsEmpty](#isempty)
* [GetByPropertyMin](#getbypropertymin)
* [GetByPropertyMax](#getbypropertymax)
* [PartitionBy](#partitionby)

---

### IsEmpty
Determines whether the subject called upon is empty.

#### Arguments
* `T` : The type of entity contained within the collection.
* `collection` | `IEnumerable<T>` : The collection of entities to assert the methods behaviour upon.

#### Interfaces
```csharp
public string IsEmpty<T>(IEnumerable<T> collection);
public static string IsEmpty<T>(IEnumerable<T> collection);
public static string IsEmpty<T>(this IEnumerable<T> collection);
```

### GetByPropertyMin
Retrieves the element of the collection with the lowest value for the given property.

#### Arguments
* `T` : The type of entity contained within the collection.
* `P` : The property of the entity to apply the predicate function upon.
* `collection` | `IEnumerable<T>` : The collection of entities to assert the methods behaviour upon.
* `func` | `Func<T, P>` : Function to apply upon the collection-contained types.

#### Interfaces
```csharp
public string GetByPropertyMin<T, P>(IEnumerable<T> collection, Func<T, P> func) where P : IComparable;
public static string GetByPropertyMin<T, P>(IEnumerable<T> collection, Func<T, P> func) where P : IComparable;
public static string GetByPropertyMin<T, P>(this IEnumerable<T> collection, Func<T, P> func) where P : IComparable;
```

### GetByPropertyMax
Retrieves the element of the collection with the highest value for the given property.

#### Arguments
* `T` : The type of entity contained within the collection.
* `P` : The property of the entity to apply the predicate function upon.
* `collection` | `IEnumerable<T>` : The collection of entities to assert the methods behaviour upon.
* `func` | `Func<T, P>` : Function to apply upon the collection-contained types.

#### Interfaces
```csharp
public string GetByPropertyMax<T, P>(IEnumerable<T> collection, Func<T, P> func) where P : IComparable;
public static string GetByPropertyMax<T, P>(IEnumerable<T> collection, Func<T, P> func) where P : IComparable;
public static string GetByPropertyMax<T, P>(this IEnumerable<T> collection, Func<T, P> func) where P : IComparable;
```

### PartitionBy
Partitions the source by the given predicate.

#### Arguments
* `T` : The type of entity contained within the collection.
* `collection` | `IEnumerable<T>` : The collection of entities to assert the methods behaviour upon.
* `func` | `Func<T, bool>` : Function to apply upon the collection-contained types.

#### Interfaces
```csharp
public string PartitionBy<T>(IEnumerable<T> collection, Func<T, bool> func);
public static string PartitionBy<T>(IEnumerable<T> collection, Func<T, bool> func);
public static string PartitionBy<T>(this IEnumerable<T> collection, Func<T, bool> func) ;
```