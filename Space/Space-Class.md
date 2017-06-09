Represents a strongly typed set of tuples that can be access through pattern matching. Provides methods to query and manipulate the set.

## Inheritance Hierarchy
System.Object

## Syntax
```cs
    public class Space : ISpace
```
## Constructors
| Name | Description |
|------|-------------|
|Space()| Initializes a new instance of the Space class that is empty.|


## Methods
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| Get([IPattern](IPattern-Interface))   | Retrives and removes the first tuple from the space, matching the specified pattern. The operation will block if not elements match. |
| Get(object[])           | Retrives and removes  the first tuple from the space, matching the specified pattern. The operation will block if no elements match. |
| GetP([IPattern](IPattern-Interface))   | Retrives and removes  the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetP(object[])   | Retrives and removes the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetAll([IPattern](IPattern-Interface))   | Retrives and removes all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| GetAll(object[])   | Retrives and removes all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |



## Explicit Interface Implementations

## Remarks

## Examples
```cs
    public Space()
    {
        this.buckets = new Dictionary<ulong, List<ITuple>>();
        this.bucketLocks = new Dictionary<ulong, ReaderWriterLockSlim>();
        this.bucketAccess = new object();
    }
```

## See Also
[ISpace](ISpace-Interface)