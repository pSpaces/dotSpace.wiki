Defines a mechanism for controlling the flow of Gate events.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract interface IGate
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Start(Action<[IConnectionMode](IConnectionMode-Interface)>)|Starts the gate, and the callback function is executed when an incoming connection is established|
|Stop()|Stops the gate from reacting on incoming connections.|

<br/>

## See Also
[IConnectionMode](IConnectionMode-Interface)
<br/>


