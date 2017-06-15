Defines the methods that allow operations on multiple tuple spaces.            These methods are used for supporting networked tuple spaces.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract interface IRepository
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|AddGate(String)|Adds a new Gate to the repository based on the provided connectionstring.|
|AddSpace(String,[ISpace](ISpace-Interface))|Adds a new Space to the repository, identified by the specified parameter.|
|GetSpace(String)|Returns the local instance of the space identified by the parameter.|
|Get(String,[IPattern](IPattern-Interface))|Retrieves and removes the first tuple from the target Space, matching the specified pattern. The operation will block if no elements match.|
|Get(String,Object[])|Retrieves and removes the first tuple from the target Space, matching the specified pattern. The operation will block if no elements match.|
|GetP(String,[IPattern](IPattern-Interface))|Retrieves and removes the first tuple from the target Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|GetP(String,Object[])|Retrieves and removes the first tuple from the target Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|GetAll(String,[IPattern](IPattern-Interface))|Retrieves and removes all tuples from the target Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|GetAll(String,Object[])|Retrieves and removes all tuples from the target Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|Query(String,[IPattern](IPattern-Interface))|Retrieves the first tuple from the target Space, matching the specified pattern. The operation will block if no elements match.|
|Query(String,Object[])|Retrieves the first tuple from the target Space, matching the specified pattern. The operation will block if no elements match.|
|QueryP(String,[IPattern](IPattern-Interface))|Retrieves the first tuple from the target Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|QueryP(String,Object[])|Retrieves the first tuple from the target Space, matching the specified pattern.The operation is non-blocking.The operation will return null if no elements match.|
|QueryAll(String,[IPattern](IPattern-Interface))|Retrieves all tuples from the target Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|QueryAll(String,Object[])|Retrieves all tuples from the target Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|Put(String,[ITuple](ITuple-Interface))|Inserts the tuple passed as argument into the target Space.|
|Put(String,Object[])|Inserts the tuple passed as argument into the target Space.|

<br/>

## Remarks
IRepository is the base interface of all repositories. 
<br/>

## See Also
[ISpace](ISpace-Interface), [IPattern](IPattern-Interface), [ITuple](ITuple-Interface)
<br/>


