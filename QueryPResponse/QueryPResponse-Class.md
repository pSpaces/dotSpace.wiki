Entity representing a message of a QueryP response.<br/>

## Inheritance Hierarchy
Object > [MessageBase](MessageBase-Class) > [BasicResponse](BasicResponse-Class)
<br/>

## Syntax
```cs
public sealed class QueryPResponse : BasicResponse, IMessage, IResult
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Result|Gets or sets the underlying array of values constituting the tuple values.|
|Code|Gets or sets the status code representing the reponse.|
|Message|Gets or sets the status message as a textual representation of the status code.|
|Source|Gets or sets the identify of the original requester.|
|Session|Gets or sets the unique session identifier used by the source to distinguish requests.|
|Target|Gets or sets the global identifier that identifies the target space.|
|Actiontype|Gets or sets the action to be executed by the remote space.|
|Action|See Actiontype. Specified due to json.|

<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|QueryPResponse()|Initializes a new instances of the QueryPResponse class.|
|QueryPResponse(String,String,String,Object[],[StatusCode](StatusCode-Enum),String)|Initializes a new instances of the QueryPResponse class.|

<br/>

## See Also
[MessageBase](MessageBase-Class), [BasicResponse](BasicResponse-Class), [IMessage](IMessage-Interface), [IResult](IResult-Interface), [StatusCode](StatusCode-Enum)
<br/>


