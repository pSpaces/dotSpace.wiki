Entity representing a message of a QueryAll response.<br/>

## Inheritance Hierarchy
Object > [MessageBase](MessageBase-Class) > [BasicResponse](BasicResponse-Class)
<br/>

## Syntax
```cs
public sealed class QueryAllResponse : BasicResponse, IMessage, IEnumerableResult
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Result|Gets or sets the enumerable set containing the results.|
|Code|Gets or sets the status code representing the reponse.|
|Message|Gets or sets the status message as a textual representation of the status code.|
|Source|Gets or sets the identify of the original requester.|
|Session|Gets or sets the unique session identifier used by the source to distinguish requests.|
|Target|Gets or sets the global identifier that identifies the target space.|
|Actiontype|Gets or sets the action to be executed by the remote space.|
|Action|See Actiontype. Specified due to json.|

<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|QueryAllResponse()|Initializes a new instances of the QueryAllResponse class.|
|QueryAllResponse(String,String,String,IEnumerable<Object[]>,[StatusCode](StatusCode-Enum),String)|Initializes a new instances of the QueryAllResponse class.|

<br/>

## See Also
[MessageBase](MessageBase-Class), [BasicResponse](BasicResponse-Class), [IMessage](IMessage-Interface), [IEnumerableResult](IEnumerableResult-Interface), [StatusCode](StatusCode-Enum)
<br/>


