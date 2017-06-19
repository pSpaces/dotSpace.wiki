Entity representing a message of a Put request.<br/>

## Inheritance Hierarchy
Object > [MessageBase](MessageBase-Class) > [BasicRequest](BasicRequest-Class)
<br/>

## Syntax
```cs
public sealed class PutRequest : BasicRequest, IMessage, IWriteRequest
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Tuple|Gets or sets the underlying array of values constituting the tuple values.|
|Source|Gets or sets the identify of the original requester.|
|Session|Gets or sets the unique session identifier used by the source to distinguish requests.|
|Target|Gets or sets the global identifier that identifies the target space.|
|Actiontype|Gets or sets the action to be executed by the remote space.|
|Action|See Actiontype. Specified due to json.|

<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|PutRequest()|Initializes a new instances of the PutRequest class.|
|PutRequest(String,String,String,Object[])|Initializes a new instances of the PutRequest class.|

<br/>

## See Also
[MessageBase](MessageBase-Class), [BasicRequest](BasicRequest-Class), [IMessage](IMessage-Interface), [IWriteRequest](IWriteRequest-Interface)
<br/>


