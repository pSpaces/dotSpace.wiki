Entity containing the minimal properties of any request type message.<br/>

## Inheritance Hierarchy
Object > [MessageBase](MessageBase-Class)
<br/>

## Syntax
```cs
public class BasicRequest : MessageBase, IMessage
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

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|BasicRequest()|Initializes a new instances of the BasicRequest class.|
|BasicRequest([ActionType](ActionType-Enum),String,String,String)|Initializes a new instances of the BasicRequest class.|

<br/>

## See Also
[MessageBase](MessageBase-Class), [IMessage](IMessage-Interface), [ActionType](ActionType-Enum)
<br/>


