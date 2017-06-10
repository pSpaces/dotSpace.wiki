Represents a strongly typed set of tuples that can be access through pattern matching. 

## Syntax
```cs
    public interface IRepository
```
<br/>

## Methods
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| Get([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| Get(object[])           | Retrieves and removes  the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| GetP([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetP(object[])   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetAll([IPattern](IPattern-Interface))   | Retrieves and removes all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| GetAll(object[])   | Retrieves and removes all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Query([IPattern](IPattern-Interface))   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| Query(object[])   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| QueryP([IPattern](IPattern-Interface))   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryP(object[])   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryAll([IPattern](IPattern-Interface))   | Retrieves all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| QueryAll(object[])   | Retrieves all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Put([ITuple](ITuple-Interface))   | Inserts the tuple passed as argument into the [ISpace](ISpace-Interface). |
| Put(object[])           | Inserts the tuple passed as argument into the [ISpace](ISpace-Interface). |

<br/>

## Remarks
ISpace is the base interface of all spaces. ISpace implementations are either adhering to FIFO or LIFO ordering of the tuples. Regardless of the implementation, locking mechanisms must be placed to ensure threadsafety.

<br/>

## Examples
The following example demonstrates the implementation of the ISpace interface to create a simple Space.
```cs

```

<br/>

## See Also
[Space](Space-Class), [IPattern](IPattern-Interface), [ITuple](ITuple-Interface), [Tuple](Tuple-Class)