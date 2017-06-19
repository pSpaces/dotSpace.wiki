Implements the mechanisms to support the KEEP connection scheme.<br/>

## Inheritance Hierarchy
Object > [ConnectionModeBase](ConnectionModeBase-Class)
<br/>

## Syntax
```cs
public sealed class Keep : ConnectionModeBase, IConnectionMode
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Keep([IProtocol](IProtocol-Interface),[IEncoder](IEncoder-Interface))|Initializes a new instance of the Keep class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|ProcessRequest([IOperationMap](IOperationMap-Interface))|Waits for an incoming message, then executes the corresponding operation concurrently.            Once the operation completes, it transmits a response back.|
|PerformRequest([IMessage](IMessage-Interface))|Sends a request, and waits for a response matching the session. This is a blocking operation.|
|ValidateResponse([IMessage](IMessage-Interface))|Validates the passed response. If the message is a response and the response code is OK the message is returned; otherwise an exception is thrown.|
|ValidateRequest([IMessage](IMessage-Interface))|Validates the passed Request. If the message is a request the message is returned; otherwise an exception is thrown.|

<br/>

## See Also
[ConnectionModeBase](ConnectionModeBase-Class), [IConnectionMode](IConnectionMode-Interface), [IProtocol](IProtocol-Interface), [IEncoder](IEncoder-Interface), [IOperationMap](IOperationMap-Interface), [IMessage](IMessage-Interface)
<br/>


