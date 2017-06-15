This interface specifies the operations required to support any given connection mode.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract interface IConnectionMode
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|ProcessRequest([IOperationMap](IOperationMap-Interface))|Method for processing requests by the SpaceRepository executing the requested action.|
|PerformRequest([IMessage](IMessage-Interface))|Method for executing a request by the RemoteSpace.|

<br/>

## See Also
[IOperationMap](IOperationMap-Interface), [IMessage](IMessage-Interface)
<br/>


