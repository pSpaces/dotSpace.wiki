Concrete implementation of a tuplespace datastructure.            Represents a strongly typed set of tuples that can be access through pattern matching. Provides methods to query and manipulate the set.            This class imposes lifo ordering on the underlying tuples.<br/>

## Inheritance Hierarchy
Object > [SpaceBase](SpaceBase-Class)
<br/>

## Syntax
```cs
public sealed class LifoSpace : SpaceBase, ISpace
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|GetIndex(Int32)|Returns the last index contained within the space to force lifo ordering.|
|Get([IPattern](IPattern-Interface))|Retrieves and removes the first tuple from the Space, matching the specified pattern. The operation will block if no elements match.|
|Get(Object[])|Retrieves and removes the first tuple from the Space, matching the specified pattern. The operation will block if no elements match.|
|GetP([IPattern](IPattern-Interface))|Retrieves and removes the first tuple from the Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|GetP(Object[])|Retrieves and removes the first tuple from the Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|GetAll([IPattern](IPattern-Interface))|Retrieves and removes all tuples from the Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|GetAll(Object[])|Retrieves and removes all tuples from the Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|Query([IPattern](IPattern-Interface))|Retrieves the first tuple from the Space, matching the specified pattern. The operation will block if no elements match.|
|Query(Object[])|Retrieves the first tuple from the Space, matching the specified pattern. The operation will block if no elements match.|
|QueryP([IPattern](IPattern-Interface))|Retrieves the first tuple from the Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|QueryP(Object[])|Retrieves the first tuple from the Space, matching the specified pattern.The operation is non-blocking.The operation will return null if no elements match.|
|QueryAll([IPattern](IPattern-Interface))|Retrieves all tuples from the Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|QueryAll(Object[])|Retrieves all tuples from the Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|Put([ITuple](ITuple-Interface))|Inserts the tuple passed as argument into the Space.|
|Put(Object[])|Inserts the tuple passed as argument into the Space.|

<br/>

## See Also
[SpaceBase](SpaceBase-Class), [ISpace](ISpace-Interface), [IPattern](IPattern-Interface), [ITuple](ITuple-Interface)
<br/>


