This classes represents a wrapper for a UDP socket, allowing it to encode and decode the stringbased messages using a provided encoder.            This class has not been fully implemented and as such UDP is not supported.<br/>

## Inheritance Hierarchy
Object > [ProtocolBase](ProtocolBase-Class)
<br/>

## Syntax
```cs
internal sealed class Udp : ProtocolBase, IProtocol
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Udp(String,Int32)|Initializes a new instances of the Udp class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Receive([IEncoder](IEncoder-Interface))|This method has not been fully completed.            Reads a single stringbased message from the underlying Tcpclient, and returns the decoded message.|
|Send([IMessage](IMessage-Interface),[IEncoder](IEncoder-Interface))|This method has not been fully completed.            Encodes the message and writes it to the underlying tcpclient as a stringbased message.|
|Close()|Closes the underlying udp socket.|

<br/>

## See Also
[ProtocolBase](ProtocolBase-Class), [IProtocol](IProtocol-Interface), [IEncoder](IEncoder-Interface), [IMessage](IMessage-Interface)
<br/>


