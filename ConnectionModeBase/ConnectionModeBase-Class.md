Provides basic functionality for supporting multiple connectionschemes, and validating messages. This is an abstract class.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract class ConnectionModeBase : IConnectionMode
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|ConnectionModeBase([IProtocol](IProtocol-Interface),[IEncoder](IEncoder-Interface))|Initializes a new instance of the ConnectionModeBase class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|ProcessRequest([IOperationMap](IOperationMap-Interface))|Template method for processing requests by the SpaceRepository executing the requested action.|
|PerformRequest([IMessage](IMessage-Interface))|Template method for executing a request by the RemoteSpace.|
|ValidateResponse([IMessage](IMessage-Interface))|Validates the passed response. If the message is a response and the response code is OK the message is returned; otherwise an exception is thrown.|
|ValidateRequest([IMessage](IMessage-Interface))|Validates the passed Request. If the message is a request the message is returned; otherwise an exception is thrown.|

<br/>

## See Also
[IConnectionMode](IConnectionMode-Interface), [IProtocol](IProtocol-Interface), [IEncoder](IEncoder-Interface), [IOperationMap](IOperationMap-Interface), [IMessage](IMessage-Interface)
<br/>


