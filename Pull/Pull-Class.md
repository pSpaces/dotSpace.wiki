Implements the mechanisms to support the PULL connection scheme.            This connection mode is incomplete, and is thus not supported.<br/>

## Inheritance Hierarchy
Object > [ConnectionModeBase](ConnectionModeBase-Class)
<br/>

## Syntax
```cs
public sealed class Pull : ConnectionModeBase, IConnectionMode
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Pull([IProtocol](IProtocol-Interface),[IEncoder](IEncoder-Interface))|Initializes a new instance of the Pull class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|ProcessRequest([IOperationMap](IOperationMap-Interface))|Not implemented.|
|PerformRequest([IMessage](IMessage-Interface))|Not implemented.|
|ValidateResponse([IMessage](IMessage-Interface))|Validates the passed response. If the message is a response and the response code is OK the message is returned; otherwise an exception is thrown.|
|ValidateRequest([IMessage](IMessage-Interface))|Validates the passed Request. If the message is a request the message is returned; otherwise an exception is thrown.|

<br/>

## See Also
[ConnectionModeBase](ConnectionModeBase-Class), [IConnectionMode](IConnectionMode-Interface), [IProtocol](IProtocol-Interface), [IEncoder](IEncoder-Interface), [IOperationMap](IOperationMap-Interface), [IMessage](IMessage-Interface)
<br/>


