Represents a strongly typed set of tuples that can be access through pattern matching. Provides methods to query and manipulate the set.

## Inheritance Hierarchy
System.Object

<br/>

## Syntax
```cs
    public class Space : ISpace
```
<br/>

## Constructors
| Name | Description |
|------|-------------|
|Space()| Initializes a new instance of the Space class that is empty.| 

<br/>

## Methods
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| Get([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the space, matching the specified pattern. The operation will block if no elements match. |
| Get(object[])           | Retrieves and removes  the first tuple from the space, matching the specified pattern. The operation will block if no elements match. |
| GetP([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetP(object[])   | Retrieves and removes the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| GetAll([IPattern](IPattern-Interface))   | Retrieves and removes all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| GetAll(object[])   | Retrieves and removes all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Query([IPattern](IPattern-Interface))   | Retrieves the first tuple from the space, matching the specified pattern. The operation will block if no elements match. |
| Query(object[])   | Retrieves the first tuple from the space, matching the specified pattern. The operation will block if no elements match. |
| QueryP([IPattern](IPattern-Interface))   | Retrieves the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryP(object[])   | Retrieves the first tuple from the space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| QueryAll([IPattern](IPattern-Interface))   | Retrieves all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| QueryAll(object[])   | Retrieves all tuples from the space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| Put([ITuple](ITuple-Interface))   | Inserts the tuple passed as argument into the set. |
| Put(object[])           | Inserts the tuple passed as argument into the set. |

<br/>

## Explicit Interface Implementations
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|:------|:-------------|
| [ISpace](ISpace-Interface).Get([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| [ISpace](ISpace-Interface).Get(object[])           | Retrieves and removes  the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| [ISpace](ISpace-Interface).GetP([IPattern](IPattern-Interface))   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| [ISpace](ISpace-Interface).GetP(object[])   | Retrieves and removes the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| [ISpace](ISpace-Interface).GetAll([IPattern](IPattern-Interface))   | Retrieves and removes all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| [ISpace](ISpace-Interface).GetAll(object[])   | Retrieves and removes all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| [ISpace](ISpace-Interface).Query([IPattern](IPattern-Interface))   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| [ISpace](ISpace-Interface).Query(object[])   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation will block if no elements match. |
| [ISpace](ISpace-Interface).QueryP([IPattern](IPattern-Interface))   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| [ISpace](ISpace-Interface).QueryP(object[])   | Retrieves the first tuple from the [ISpace](ISpace-Interface), matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match. |
| [ISpace](ISpace-Interface).QueryAll([IPattern](IPattern-Interface))   | Retrieves all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| [ISpace](ISpace-Interface).QueryAll(object[])   | Retrieves all tuples from the [ISpace](ISpace-Interface) matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match. |
| [ISpace](ISpace-Interface).Put([ITuple](ITuple-Interface))   | Inserts the tuple passed as argument into the [ISpace](ISpace-Interface). |
| [ISpace](ISpace-Interface).Put(object[])           | Inserts the tuple passed as argument into the [ISpace](ISpace-Interface). |

<br/>

## Remarks
The Space class is a threadsafe data structure. It implements the [ISpace](ISpace-Interface) interface. 
<br/><br/>You can add tuples to a Space by using the **Put** methods. Conversely, tuples can be fetched through **Query**,**QueryP**, **QueryAll**, **Get**, **GetP** and **GetAll**. The tuples are inserted using FIFO ordering with respect to pattern matching. 
<br/><br/>Please note that all variants of the **Get** operations not only fetches the tuple(s), but also removes them from the space.

### Performance Considerations
The Space class utilizes an internal hashmap for partitioning. Upon insertion of a [Tuple](Tuple-Class), the hashvalue of the tuple is computed by the tuple signature. The tuple is then placed in a partition matching the hashvalue. This means that for each unique tuple signature, a partition is created. Subsequently, the searching time is reduced to the partition size. 
When fetching tuples, the underlying parition in the tuple space is searched linearly. The worstcase runtime is thus O(n) where *n* is number of elements in the partition.
<br/><br/>
The Space class utilizes a Readers-Writer-locking mechanism. This means that the multiple concurrent **Query** operations is possible. Furthermore, because the underlying set is partitioned, multiple **Get** and **Put** are possible, as long they are performed on seperate partitions.

<br/>

## Examples
```cs
    public class Student : AgentBase
    {
        public Student(string name, ISpace space) : base(name, space)
        {
        }

        protected override void DoWork()
        {
            ITuple tuple = this.ts.Get(typeof(string));
            Console.WriteLine(tuple[0]);
            this.ts.Put(this.name, "02148");
        }
    }

    static void Main(string[] args)
    {
        Space dtu = new Space();
        dtu.Put("Hello world!");
        AgentBase student = new Student("sxxxxxx", dtu);
        student.Start();
        ITuple tuple = dtu.Get(typeof(string), typeof(string));
        Console.WriteLine(string.Format("{0} is attending course {1}", tuple[0], tuple[1]));
        Console.Read();
    }
```

<br/>

## See Also
[ISpace](ISpace-Interface)