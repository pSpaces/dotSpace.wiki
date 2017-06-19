Concrete implementation of the IOperationMap interface.            Provides basic functionality to map requests with operations on a space repository.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
internal sealed class OperationMap : IOperationMap
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|OperationMap([IRepository](IRepository-Interface))|Initializes a new instances of the OperationMap class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Execute([IMessage](IMessage-Interface))|Executes an operation defined within the request. Followingly, the response is returned.|

<br/>

## See Also
[IOperationMap](IOperationMap-Interface), [IRepository](IRepository-Interface), [IMessage](IMessage-Interface)
<br/>


