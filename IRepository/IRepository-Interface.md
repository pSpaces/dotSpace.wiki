Represents a strongly typed set of tuples that can be access through pattern matching. 

## Syntax
```cs
    public interface IRepository
```
<br/>

## Methods
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| Get(string, [IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the target space matching the specified pattern. The operation will block if no elements match. |
| Get(string, object[])           | Retrieves and removes the first tuple from the target space matching the specified pattern. The operation will block if no elements match. |
| GetP(string, [IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the target space matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetP(string, object[])   | Retrieves and removes the first tuple from the target space matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetAll(string, [IPattern](IPattern-Interface))   | Retrieves and removes all tuples from the target space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| GetAll(string, object[])   | Retrieves and removes all tuples from the target space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Query(string, [IPattern](IPattern-Interface))   | Retrieves the first tuple from the target space matching the specified pattern. The operation will block if no elements match. |
| Query(string, object[])   | Retrieves the first tuple from the target space matching the specified pattern. The operation will block if no elements match. |
| QueryP(string, [IPattern](IPattern-Interface))   | Retrieves the first tuple from the target space matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryP(string, object[])   | Retrieves the first tuple from the target space matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryAll(string, [IPattern](IPattern-Interface))   | Retrieves all tuples from the target space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| QueryAll(string, object[])   | Retrieves all tuples from the target space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Put(string, [ITuple](ITuple-Interface))   | Inserts the tuple passed as argument into the target space. |
| Put(string, object[])           | Inserts the tuple passed as argument into the target space. |

<br/>

## Remarks
IRepository is the base interface of all repositories. 

<br/>

## See Also
[Space](Space-Class), [IPattern](IPattern-Interface), [ITuple](ITuple-Interface), [Tuple](Tuple-Class)