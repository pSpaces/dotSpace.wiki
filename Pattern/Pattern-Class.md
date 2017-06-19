Concrete implementation of a pattern.            Provides the primitives required to define a pattern.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public sealed class Pattern : IPattern, IFields
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Fields|Gets or sets the underlying array of values representing the pattern.|
|Size|Returns the size of the pattern.|
|Item[Int32]|Gets or sets the i'th element of the pattern.|

<br/>

## Constructors
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Pattern(Object[])|Initializes a new instance of the Pattern class.|

<br/>

## Remarks
Pattern is the concretization of IPattern. While dotSpace allow one to directly specify the pattern, one also have the option of instantiating a Pattern object.
This is usefull if the pattern is used at multiple occasions, as it provides better clarity for the read of the code.
<br/>

## Examples
The following example demonstrates the usage of Pattern for fetching data from a tuple space.
```cs
    static void Main(string[] args)
    {
        FifoSpace fridge = new FifoSpace();
        fridge.Put("Milk", 3);
        Pattern pattern = new Pattern("Milk", typeof(int));
        ITuple result = fridge.Query(pattern);
        Console.WriteLine("The fridge has {0} bottles of {1}", result[1], result[0]);
        Console.Read();
    }
    /*
    The following is printed to the console:
    The fridge has 3 bottles of Milk
    */
```
<br/>

## See Also
[IPattern](IPattern-Interface), [IFields](IFields-Interface)
<br/>


