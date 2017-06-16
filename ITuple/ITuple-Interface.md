Provides the primitives required to define a tuple.<br/>

## Inheritance Hierarchy
Object
<br/>

## Syntax
```cs
public abstract interface ITuple : IFields
```
<br/>

## Properties
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Size|Returns the size of the tuple.|
|Item[Int32]|Gets or sets the i'th element of the tuple.|

<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|Clone()|Returns a deep copy of the instance.|

<br/>

## Remarks
ITuple is the base interface of all tuples. 
<br/>

## Examples
The following example demonstrates the usage of ITuple, when fetching data from a tuple space.
```cs
    static void Main(string[] args)
    {
        FifoSpace ts = new FifoSpace();
        ts.Put("Hello world!");
        ITuple result = ts.Query(typeof(string));
        ts.Put(result);
        IEnumerable<ITuple> results = ts.QueryAll(typeof(string));

        foreach (ITuple tuple in results)
        {
            Console.WriteLine("{0}", tuple[0]);
        }
        Console.Read();
    }
    /*
    The following is printed to the console:
    Hello world!
    Hello world!
    */
```
<br/>

## See Also
[IFields](IFields-Interface)
<br/>


