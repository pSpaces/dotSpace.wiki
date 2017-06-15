Defines the functionality for communication primitives.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract interface IProtocol
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Receive([IEncoder](IEncoder-Interface))|Defines a mechanism to return a decoded message.|
|Send([IMessage](IMessage-Interface),[IEncoder](IEncoder-Interface))|Defines a mechanism to encode and send an message.|
|Close()|Defines a mechanism to close the communication with the endpoint.|

<br/>

## See Also
[IEncoder](IEncoder-Interface), [IMessage](IMessage-Interface)
<br/>


