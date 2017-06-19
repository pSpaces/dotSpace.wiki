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

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Tuple(Object[])|Initializes a new instance of a Tuple class.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|ToString()|Returns a textual representation of the underlying tuple values.|

<br/>

## Remarks
The Tuple class is a reference type object. However, while typical datastructures allow manipulation of the stored items that are referenced based the Space doesn't. Each Tuple returned from a Space is a unique object.
<br/>

## Examples
The following example demonstrates the usage of an Tuple.
```cs
    static void Main(string[] args)
    {
        FifoSpace ts = new FifoSpace();
        Tuple myTuple = new Tuple("My first tuple");
        ts.Put(myTuple);
        System.Console.WriteLine(ts.Query(typeof(string)));
        System.Console.Read();
    }
    /*
    The following is printed to the console:
    <My first tuple>
    */
```
<br/>

## See Also
[ITuple](ITuple-Interface), [IFields](IFields-Interface)
<br/>


