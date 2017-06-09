Represents a strongly typed set of tuples that can be access through pattern matching. Provides methods to query and manipulate the set.

## Syntax
```cs
    public interface ISpace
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
The Space class is a threadsafe data structure. It implements the [ISpace](ISpace-Interface) interface. 
<br/><br/>You can add tuples to a Space by using the **Put** methods. Conversely, tuples can be fetched through **Query**,**QueryP**, **QueryAll**, **Get**, **GetP** and **GetAll**.  
<br/><br/>Please note that all variants of the **Get** operations not only fetches the tuple(s), but also removes them from the space.

<br/>

## Examples
```cs

```

<br/>

## See Also
[ISpace](ISpace-Interface), [IPattern](IPattern-Interface), [ITuple](ITuple-Interface), [Tuple](Tuple-Class)