Provides the primitives required to define a pattern.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract interface IPattern : IFields
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Size|Returns the size of the pattern.|
|Item[Int32]|Gets or sets the i'th element of the pattern.|

<br/>

## Remarks
IPattern is the base interface of all patterns. 
<br/>

## Examples
The following example demonstrates the usage of IPattern for fetching data from a tuple space.
```cs
    static void Main(string[] args)
    {
        FifoSpace fridge = new FifoSpace();
        fridge.Put("Milk", 3);
        IPattern pattern = new Pattern("Milk", typeof(int));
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
[IFields](IFields-Interface)
<br/>


