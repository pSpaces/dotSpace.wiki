Represents a strongly typed set of tuples that can be access through pattern matching. 

## Syntax
```cs
    public interface ITuple : IFields
```
<br/>

## Properties
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| Size   | Gets the cardinality of the ITuple. |
| Item[Int32]   | Gets or sets the field at the specified index. |
| [IFields](IFields-Interface).Fields   | Gets or sets the array of fields contained within the tuple. |

<br/>

## Remarks
ITuple is the base interface of all tuples. ISpace implementations are either adhering to FIFO or LIFO ordering of the tuples. Regardless of the implementation, locking mechanisms must be placed to ensure threadsafety.

<br/>

## Examples
The following example demonstrates the implementation of the ISpace interface to create a simple Space.
```cs
    
```

<br/>

## See Also
[IFields](IFields-Interface), [Tuple](Tuple-Class)