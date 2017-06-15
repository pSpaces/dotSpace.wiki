Provides a basic template for communication primitives. This is an abstract class.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract class ProtocolBase : IProtocol
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Receive([IEncoder](IEncoder-Interface))|Template method returning a decoded message.|
|Send([IMessage](IMessage-Interface),[IEncoder](IEncoder-Interface))|Template method for sending an encoded message.|
|Close()|Closes the communication with the endpoint.|

<br/>

## See Also
[IProtocol](IProtocol-Interface), [IEncoder](IEncoder-Interface), [IMessage](IMessage-Interface)
<br/>


