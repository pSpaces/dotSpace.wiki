Provides mechanisms for listening of incoming TCP connections, and delegates the connection back through a callback function.<br/>

## Inheritance Hierarchy
Object > [GateBase](GateBase-Class)
<br/>

## Syntax
```cs
internal sealed class TcpGate : GateBase, IGate
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|TcpGate([IEncoder](IEncoder-Interface),[ConnectionString](ConnectionString-Class))|Initializes a new instances of the TcpGate class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Start(Action<[IConnectionMode](IConnectionMode-Interface)>)|Starts the process of listening concurrently on the specified host and port.|
|Stop()|Stops the listening process.|
|GetMode([ConnectionMode](ConnectionMode-Enum),[IProtocol](IProtocol-Interface))|Factorymethod returning a connectionmode object based on the specified parameters.|

<br/>

## See Also
[GateBase](GateBase-Class), [IGate](IGate-Interface), [IEncoder](IEncoder-Interface), [ConnectionString](ConnectionString-Class), [IConnectionMode](IConnectionMode-Interface), [ConnectionMode](ConnectionMode-Enum), [IProtocol](IProtocol-Interface)
<br/>


