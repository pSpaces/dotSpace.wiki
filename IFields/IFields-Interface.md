Defines a set of values.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract interface IFields
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Fields|Gets or sets the underlying array of values.|

<br/>

## Remarks
IPattern is the base interface of all patterns. 
<br/>

## Examples
The following example demonstrates the usage of IPattern for fetching data from a tuple space.
```cs
    static void Main(string[] args)
    {
        Space fridge = new Space();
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


