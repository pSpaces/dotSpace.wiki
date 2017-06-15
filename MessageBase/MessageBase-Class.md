Toplevel entity containing the minimal properties any message contain. This is an abstract class.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract class MessageBase : IMessage
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Source|Gets or sets the identify of the original requester.|
|Session|Gets or sets the unique session identifier used by the source to distinguish requests.|
|Target|Gets or sets the global identifier that identifies the target space.|
|Actiontype|Gets or sets the action to be executed by the remote space.|
|Action|See Actiontype. Specified due to json.|

<br/>

## See Also
[IMessage](IMessage-Interface)
<br/>


