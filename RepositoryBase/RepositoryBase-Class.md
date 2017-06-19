Provides the basic functionality for supporting multiple distributed spaces. This is an abstract class.            The RepositoryBase class allows direct access to the contained spaces through their respective identifies.            Additionally, RepositoryBase facilitates distributed access to the underlying spaces through Gates.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract class RepositoryBase : IRepository
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|RepositoryBase()|Initializes a new instance of the RepositoryBase class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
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
|OnConnect([IConnectionMode](IConnectionMode-Interface))|Template method that is called when the repository receives an incoming connection.|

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
[IRepository](IRepository-Interface), [ISpace](ISpace-Interface), [IPattern](IPattern-Interface), [ITuple](ITuple-Interface), [IConnectionMode](IConnectionMode-Interface)
<br/>


