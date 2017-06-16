Concrete implementation of a tuple.            Provides the primitives required to define a tuple.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public sealed class Tuple : ITuple, IFields
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Fields|Gets or sets the underlying array of values representing the tuple.|
|Size|Returns the size of the tuple.|
|Item[Int32]|Gets or sets the i'th element of the tuple.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|ToString()|Returns a textual representation of the underlying tuple values.|
|Clone()|Returns a deep copy of the Tuple.|

<br/>

## See Also
[ITuple](ITuple-Interface), [IFields](IFields-Interface)
<br/>


