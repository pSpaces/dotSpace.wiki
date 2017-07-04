This section will give a brief walkthrough on the basics of dotSpace.
*Follow the links (below, or to the right in the Overview) for a detailed overview of the classes.*

<br/>

## Space
DotSpace supports three concrete implementations tuple space datastructures:
* [FifoSpace](FifoSpace-Class)
* [LifoSpace](LifoSpace-Class)
* [RandomSpace](RandomSpace-Class)

Each of the above tuple space implementations function function in the same way, and offer the same operations. The only difference is the ordering of the tuple's within the datastructure.
All concrete implementations of tuple spaces support *Put*, *Get*, *GetP*, *GetAll*, *Query*, *QueryP* and *QueryAll*.

<br/>**Example of creating a new space:**
```cs
    FifoSpace space = new FifoSpace();
```

<br/> 

## Tuple
The default [Tuple](Tuple-Class) class is a mutable container of values much like arrays. While the values within the tuple can be modified, the size is fixed once instantiated.

<br/>**Example of using a declared pattern variable:**
```cs
    Tuple t1 = new Tuple("myvalue1",..., 1234);
    space.Put(t1);
```
The codesnippet above illustrates how to declare and instantiate a new tuple, and then store it inside a tuplespace. 
<br/>*Please note that the '...' represents a variable number of arguments*

<br/>

## Pattern
The [Pattern](Pattern-Class) class allows one to retrieve tuple's from a given space by matching either values or types.
Patterns can be declared either as variables or inline arguments of the respective space operation.

<br/>**Example of pattern declarations:**
```cs
    Pattern pattern1 = new Pattern(typeof(string),...,typeof(int));
    Pattern pattern2 = new Pattern("value1",...,1234);
    Pattern pattern3 = new Pattern(typeof(string),...,1234);
```
The above codesnippet illustrates how to declare patterns using either value or type bindings. As seen in the example, declaring a pattern is done by specifying a variable number of values or typedefinitions.

<br/>**Example of using a declared pattern variable:**
```cs
    Pattern pattern = new Pattern(typeof(string), typeof(float), typeof(int));
    Tuple t1 = space.Get(pattern);
```
The above code snippet illustrates how to use a declared pattern variable. Once *Get* completes, *t1* will be assigned to a tuple containing a string, a float and an int.

<br/>**Example of using inline patterns:**
```cs
    Tuple t1 = space.Get("value1",....,1234);
    Tuple t2 = space.Get(typeof(string),.....,typeof(int));
    Tuple t3 = space.Get(typeof(string),....,1234);
```
As seen from the above code snippet, the tuple's t1, t2, and t3 are assigned a value returned from the space's *Get* operation.
The pattern used is inlined, opposed to a declared pattern variable. The inline method allows one to directly specify the pattern with a variable number of parameters. 
