Represents a strongly typed set of tuples that can be access through pattern matching. 

## Syntax
```cs
    public interface IRepository
```
<br/>

## Methods
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| Get(string, [IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| Get(string, object[])           | Retrieves and removes  the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| GetP([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetP(string, object[])   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetAll(string, [IPattern](IPattern-Interface))   | Retrieves and removes all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| GetAll(string, object[])   | Retrieves and removes all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Query(string, [IPattern](IPattern-Interface))   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| Query(object[])   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| QueryP(string, [IPattern](IPattern-Interface))   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryP(string, object[])   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryAll(string, [IPattern](IPattern-Interface))   | Retrieves all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| QueryAll(object[])   | Retrieves all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Put(string, [ITuple](ITuple-Interface))   | Inserts the tuple passed as argument into the [ISpace](ISpace-Interface). |
| Put(string, object[])           | Inserts the tuple passed as argument into the [ISpace](ISpace-Interface). |

<br/>

## Remarks
IRepository is the base interface of all repositories. 

<br/>

## See Also
[Space](Space-Class), [IPattern](IPattern-Interface), [ITuple](ITuple-Interface), [Tuple](Tuple-Class)