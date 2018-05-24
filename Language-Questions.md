### What is a garbage collector?

In computer science, garbage collection is a form of automatic memory management. The garbage collector, or just collector, attempts to reclaim garbage, or memory occupied by objects that are no longer in use by the program. [Wikipedia](https://en.wikipedia.org/wiki/Garbage_collection_(computer_science))

[What is the garbage collector in Java?](https://stackoverflow.com/questions/3798424/what-is-the-garbage-collector-in-java)
> The garbage collector is a program which runs on the Java Virtual Machine which gets rid of objects which are not being used by a Java application anymore. It is a form of automatic memory management.

> When a typical Java application is running, it is creating new objects, such as Strings and Files, but after a certain time, those objects are not used anymore. 

### Commonly Used Collection Types
[commonly-used-collection-types](https://docs.microsoft.com/en-us/dotnet/standard/collections/commonly-used-collection-types)

> Collection types are the common variations of data collections, such as **hash tables, queues, stacks, bags, dictionaries, and lists**.

> Collections are based on the **ICollection** interface, the **IList** interface, the **IDictionary** interface, or their generic counterparts. The IList interface and the IDictionary interface are both derived from the ICollection interface; therefore, all collections are based on the ICollection interface either directly or indirectly. In collections based on the IList interface (such as **Array, ArrayList, or List<T>**) or directly on the ICollection interface (such as **Queue, ConcurrentQueue<T>, Stack, ConcurrentStack<T> or LinkedList<T>**), every element contains only a value. In collections based on the IDictionary interface (such as the **Hashtable and SortedList** classes, the Dictionary<TKey,TValue> and SortedList<TKey,TValue> generic classes), or the **ConcurrentDictionary<TKey,TValue>** classes, every element contains both a key and a value. The **KeyedCollection<TKey,TItem>** class is unique because it is a list of values with keys embedded within the values and, therefore, it behaves like a list and like a dictionary.

