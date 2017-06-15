Concrete implementation of a tuplespace datastructure.            Represents a strongly typed set of tuples that can be access through pattern matching. Provides methods to query and manipulate the set.            This class imposes fifo ordering on the underlying tuples.<br/>

## Inheritance Hierarchy
Object > [SpaceBase](SpaceBase-Class)
<br/>

## Syntax
```cs
public sealed class FifoSpace : SpaceBase, ISpace
```
<br/>

## Methods
|Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|
|:---|:---|
|GetIndex(Int32)|Returns the last index contained within the space to force fifo ordering.|
|Get([IPattern](IPattern-Interface))|Retrieves and removes the first tuple from the Space, matching the specified pattern. The operation will block if no elements match.|
|Get(Object[])|Retrieves and removes the first tuple from the Space, matching the specified pattern. The operation will block if no elements match.|
|GetP([IPattern](IPattern-Interface))|Retrieves and removes the first tuple from the Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|GetP(Object[])|Retrieves and removes the first tuple from the Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|GetAll([IPattern](IPattern-Interface))|Retrieves and removes all tuples from the Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|GetAll(Object[])|Retrieves and removes all tuples from the Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|Query([IPattern](IPattern-Interface))|Retrieves the first tuple from the Space, matching the specified pattern. The operation will block if no elements match.|
|Query(Object[])|Retrieves the first tuple from the Space, matching the specified pattern. The operation will block if no elements match.|
|QueryP([IPattern](IPattern-Interface))|Retrieves the first tuple from the Space, matching the specified pattern. The operation is non-blocking. The operation will return null if no elements match.|
|QueryP(Object[])|Retrieves the first tuple from the Space, matching the specified pattern.The operation is non-blocking.The operation will return null if no elements match.|
|QueryAll([IPattern](IPattern-Interface))|Retrieves all tuples from the Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|QueryAll(Object[])|Retrieves all tuples from the Space matching the specified pattern. The operation is non-blocking. The operation will return an empty set if no elements match.|
|Put([ITuple](ITuple-Interface))|Inserts the tuple passed as argument into the Space.|
|Put(Object[])|Inserts the tuple passed as argument into the Space.|

<br/>

## Remarks
The Space class is a threadsafe data structure. It implements the [ISpace](ISpace-Interface) interface. 
<br/><br/>You can add tuples to a Space by using the **Put** methods. Conversely, tuples can be fetched through **Query**,**QueryP**, **QueryAll**, **Get**, **GetP** and **GetAll**.  
<br/><br/>Please note that all variants of the **Get** operations not only fetches the tuple(s), but also removes them from the space.

**Performance Considerations**<br/>
The Space class utilizes an internal hashmap for partitioning. Upon insertion of a [Tuple](Tuple-Class), the hashvalue of the tuple is computed by the tuple signature. The tuple is then placed in a partition matching the hashvalue. This means that for each unique tuple signature, a partition is created. Subsequently, the searching time is reduced to the partition size. 
When fetching tuples, the underlying parition in the tuple space is searched linearly. The worstcase runtime is thus O(n) where *n* is number of elements in the partition.
<br/><br/>
The Space class utilizes a Readers-Writer-locking mechanism. This means that the multiple concurrent **Query** operations is possible. Furthermore, because the underlying set is partitioned, multiple **Get** and **Put** are possible, as long they are performed on seperate partitions.
<br/><br/>
Tuples are retrieved by FIFO ordering with respect to the underlying partitions.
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
        ISpace dtu = new FifoSpace();
        dtu.Put("Hello world!");
        AgentBase student = new Student("sxxxxxx", dtu);
        student.Start();
        ITuple tuple = dtu.Get(typeof(string), typeof(string));
        Console.WriteLine(string.Format("{0} is attending course {1}", tuple[0], tuple[1]));
        Console.Read();
    }

    /*
    The following is printed to the console:
    Hello world!
    sxxxxxx is attending course 02148
    */
```
<br/>

## See Also
[SpaceBase](SpaceBase-Class), [ISpace](ISpace-Interface), [IPattern](IPattern-Interface), [ITuple](ITuple-Interface)
<br/>


