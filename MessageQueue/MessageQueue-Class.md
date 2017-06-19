A threadsafe data structure that facilitates message parsing.            It allows threads to wait and signal through querying specific messages similar to that of the             tuplespace datastructure.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
internal sealed class MessageQueue
```
<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|MessageQueue()|Initializes a new instance of the MessageQueue class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Get(String)|Blocks the calling thread until a message arrives with a matching sessions id.            The message is returned once it arrives.            If the message already exists, the message is dequeued and returned.|
|Put([IMessage](IMessage-Interface))|Inserts a message into the underlying set, thereby awaking any waiting threads.|

<br/>

## See Also
[IMessage](IMessage-Interface)
<br/>


