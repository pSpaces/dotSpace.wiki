Provides basic functionality for serializing and deserializing responses as json string.             Furthermore, the underlying values are boxed and unboxed thereby supporting language independent types.<br/>

## Inheritance Hierarchy
Object > [EncoderBase](EncoderBase-Class)
<br/>

## Syntax
```cs
public sealed class ResponseEncoder : EncoderBase, IEncoder
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Decode(String)|Unboxes and deserializes the passed json string containing interoperable types to a message containine .NET primitive types.|
|Deserialize(String,Type[])|Composes and returns a new object based on the provided json string.|
|Serialize([IMessage](IMessage-Interface),Type[])|Decomposes the passed object into a json string.|
|Encode([IMessage](IMessage-Interface))|Boxes and serializes the passed message into interoperable types specified as a json string.|

<br/>

## See Also
[EncoderBase](EncoderBase-Class), [IEncoder](IEncoder-Interface), [IMessage](IMessage-Interface)
<br/>


