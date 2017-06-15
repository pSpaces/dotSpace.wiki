Provides basic functionality for serializing and deserializing json objects. This is an abstract class.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract class EncoderBase : IEncoder
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Deserialize(String,Type[])|Composes and returns a new object based on the provided json string.|
|Serialize([IMessage](IMessage-Interface),Type[])|Decomposes the passed object into a json string.|
|Encode([IMessage](IMessage-Interface))|Boxes and serializes the passed message into interoperable types specified as a json string.|
|Decode(String)|Template method for deserializing and unboxing the interoperable types specified in json into valid .NET primitive types.|

<br/>

## See Also
[IEncoder](IEncoder-Interface), [IMessage](IMessage-Interface)
<br/>


