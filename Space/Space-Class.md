Represents a strongly typed set of tuples that can be access through pattern matching. Provides methods to query and manipulate the set.

## Inheritance Hierarchy
System.Object

## Syntax
public class Space : ISpace

## Constructors
| Name | Description |
|------|-------------|
|Space()| Initializes a new instance of the Space class that is empty.|


## Methods
| Name | Description |
|------|-------------|
|Get([IPattern](IPattern-Interface))| Retrives the first tuple from the space, matching the specified pattern.|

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