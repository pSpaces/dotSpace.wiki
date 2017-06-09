Represents a strongly typed set of tuples that can be accessed through pattern matching. Provides methods to query and manipulate the set.
<br/>
## Inheritance Hierarchy
System.Object

<br/>
## Syntax
```cs
    public class Space : ISpace
```
<br/><br/>
## Constructors
| Name | Description |
|------|-------------|
|Space()| Initializes a new instance of the Space class that is empty.|

<br/><br/>
## Methods
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| Get([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the space, matching the specified pattern. The operation will block if no elements match. |
| Get(object[])           | Retrieves and removes  the first tuple from the space, matching the specified pattern. The operation will block if no elements match. |
| GetP([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetP(object[])   | Retrieves and removes the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetAll([IPattern](IPattern-Interface))   | Retrieves and removes all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| GetAll(object[])   | Retrieves and removes all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Query([IPattern](IPattern-Interface))   | Retrieves the first tuple from the space, matching the specified pattern. The operation will block if no elements match. |
| QueryP([IPattern](IPattern-Interface))   | Retrieves the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryAll([IPattern](IPattern-Interface))   | Retrieves all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| QueryAll(object[])   | Retrieves all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Put([ITuple](ITuple-Interface))   | Inserts the tuple passed as argument into the set. |
| Put(object[])           | Inserts the tuple passed as argument into the set. |

<br/><br/>

## Explicit Interface Implementations
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| [ISpace](ISpace-Interface).Get([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| [ISpace](ISpace-Interface).Get(object[])           | Retrieves and removes  the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| [ISpace](ISpace-Interface).GetP([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| [ISpace](ISpace-Interface).GetP(object[])   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| [ISpace](ISpace-Interface).GetAll([IPattern](IPattern-Interface))   | Retrieves and removes all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| [ISpace](ISpace-Interface).GetAll(object[])   | Retrieves and removes all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| [ISpace](ISpace-Interface).Query([IPattern](IPattern-Interface))   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| [ISpace](ISpace-Interface).QueryP([IPattern](IPattern-Interface))   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| [ISpace](ISpace-Interface).QueryAll([IPattern](IPattern-Interface))   | Retrieves all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| [ISpace](ISpace-Interface).QueryAll(object[])   | Retrieves all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| [ISpace](ISpace-Interface).Put([ITuple](ITuple-Interface))   | Inserts the tuple passed as argument into the [ISpace](ISpace-Interface). |
| [ISpace](ISpace-Interface).Put(object[])           | Inserts the tuple passed as argument into the [ISpace](ISpace-Interface). |

<br/><br/>
## Remarks
The Space class is a threadsafe data structure. It implements the [ISpace](ISpace-Interface) interface. 
<br/><br/>You can add tuples to a Space by using the **Put** methods. Conversely, tuples can be fetched through **Query**,**QueryP**, **QueryAll**, **Get**, **GetP** and **GetAll**. The tuples are inserted using FIFO ordering with respect to pattern matching. 
<br/><br/>Please note that all variants of the **Get** operations not only fetches the tuple(s), but also removes them from the space.

### Performance Considerations


<br/><br/>
## Examples
```cs
    public Space()
    {
        this.buckets = new Dictionary<ulong, List<ITuple>>();
        this.bucketLocks = new Dictionary<ulong, ReaderWriterLockSlim>();
        this.bucketAccess = new object();
    }
```

<br/><br/>
## See Also
[ISpace](ISpace-Interface)