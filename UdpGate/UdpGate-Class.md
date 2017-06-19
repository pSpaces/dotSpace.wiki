Provides mechanisms for listening of incoming UDP messages, and delegates the clientinformation back through a callback function.            This class has not been fully implemented and as such UDP is not supported.<br/>

## Inheritance Hierarchy
Object > [GateBase](GateBase-Class)
<br/>

## Syntax
```cs
internal sealed class UdpGate : GateBase, IGate
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|UdpGate([IEncoder](IEncoder-Interface),[ConnectionString](ConnectionString-Class))|Initializes a new instances of the UdpGate class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Start(Action<[IConnectionMode](IConnectionMode-Interface)>)|Initializes a udpclient with the specified host and port. The callback function is then invoked with the initialized client.|
|Stop()|Allows the udp gate to reinitialize.|
|GetMode([ConnectionMode](ConnectionMode-Enum),[IProtocol](IProtocol-Interface))|Factorymethod returning a connectionmode object based on the specified parameters.|

<br/>

## See Also
[GateBase](GateBase-Class), [IGate](IGate-Interface), [IEncoder](IEncoder-Interface), [ConnectionString](ConnectionString-Class), [IConnectionMode](IConnectionMode-Interface), [ConnectionMode](ConnectionMode-Enum), [IProtocol](IProtocol-Interface)
<br/>


