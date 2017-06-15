Defines the operations required to support encoding and decoding messages from objects to a string representation.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract interface IEncoder
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Deserialize(String,Type[])|Composes and returns a new object based on the provided string.|
|Serialize([IMessage](IMessage-Interface),Type[])|Decomposes the passed object into a string.|
|Decode(String)|Template method for deserializing and unboxing the interoperable types specified of the string representation into valid .NET primitive types.|
|Encode([IMessage](IMessage-Interface))|Template method for serializing and boxing the passed message into interoperable types specified as a string.|

<br/>

## See Also
[IMessage](IMessage-Interface)
<br/>


