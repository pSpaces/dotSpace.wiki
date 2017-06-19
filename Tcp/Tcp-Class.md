This classes represents a wrapper for a TCP socket, allowing it to encode and decode the stringbased messages using a provided encoder.<br/>

## Inheritance Hierarchy
Object > [ProtocolBase](ProtocolBase-Class)
<br/>

## Syntax
```cs
internal sealed class Tcp : ProtocolBase, IProtocol
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Tcp(TcpClient)|Initializes a new instances of the Tcp class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Receive([IEncoder](IEncoder-Interface))|Reads a single stringbased message from the underlying Tcpclient, and returns the decoded message.|
|Send([IMessage](IMessage-Interface),[IEncoder](IEncoder-Interface))|Encodes the message and writes it to the underlying tcpclient as a stringbased message.|
|Close()|Closes the underlying tcpclient.|

<br/>

## See Also
[ProtocolBase](ProtocolBase-Class), [IProtocol](IProtocol-Interface), [IEncoder](IEncoder-Interface), [IMessage](IMessage-Interface)
<br/>


