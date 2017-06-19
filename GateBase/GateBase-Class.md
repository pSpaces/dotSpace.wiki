Provides basic functionality for defining the typical behavior of a Gate. This is an abstract class.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract class GateBase : IGate
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|GateBase([IEncoder](IEncoder-Interface),[ConnectionString](ConnectionString-Class))|Initializes a new instances of the GateBase class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Start(Action<[IConnectionMode](IConnectionMode-Interface)>)|Starts the process controlling the gate. If a connection is received the passed callback            function is executed.|
|Stop()|Stops the gate from reacting on incoming connections.|
|GetMode([ConnectionMode](ConnectionMode-Enum),[IProtocol](IProtocol-Interface))|Factorymethod returning a connectionmode object based on the specified parameters.|

<br/>

## See Also
[IGate](IGate-Interface), [IEncoder](IEncoder-Interface), [ConnectionString](ConnectionString-Class), [IConnectionMode](IConnectionMode-Interface), [ConnectionMode](ConnectionMode-Enum), [IProtocol](IProtocol-Interface)
<br/>


