# Usage
Base class for all trees is class `Tree<T>`, which inherits from `ICollection<T>`. In order to trees to function properly, `T` has to implement `IComparable` interface.

## Trees
There are 3 implementations you can use: `BinarySearchTree<T>`, `RBTree<T>` and `BTree<T>(order)`.

All of them inherit from `Tree<T>`, with `BinarySearchTree<T>` and `RBTree<T>` inheriting from `BinaryTree<T>` as well. All of them can be used as single value and key-value pair version, e.g. `RBTree<K, V>`, where K has to implement `IComparable` interface.

### Sample usage for single-value trees
    var myRBTree = new RBTree<Person>();
    
    myRBTree.Add(new Person("Tim"));
    myRBTree.Contains(new Person("Tim")); // true
    myRBTree.Delete(new Person("Bob")); // false

### Sample usage for key-value trees
    var myBTree = new BTree<int, Person>(5);'// BTree of order 5
    
    myBTree.Add(10, new Person("Tim"));
    myBTree.Add(19, new Person("Bob"));
    myBTree.Contains(19); // true
    var person = myBTree.GetValue(10); // returns Tim
    
### Sample usage for priority queue
Priority queue is implemented as min binary heap, least element is at the top.

    var queue = new PriorityQueue<int, Person>();
    queue.Add(10, new Person("Tim"));
    queue.Add(6, new Person("Bob"));
    queue.PeekTop(); // returns Bob
    queue.ExtractTop(); // returns Bob, Tim is not at the top