# Usage
Base class for all trees is class `Tree<T>`, which inherits from `ICollection<T>`. In order for trees to function properly, `T` has to implement `IComparable` interface. 

`Tree<K,V>` does not inherit from `ICollection<>`, but provides the exact same methods. In key-value trees, only key is required to implement `IComparable`.

## Trees
There are 3 implementations you can use: `BinarySearchTree<T>`, `RBTree<T>` and `BTree<T>(order)`.

All of them inherit from `Tree<T>`, with `BinarySearchTree<T>` and `RBTree<T>` inheriting from `BinaryTree<T>` as well. All of them can be used as single value and key-value pair version, e.g. `RBTree<K, V>`, where K has to implement `IComparable` interface.

Inserting element which already exists in the tree will not modify the tree. **Trees are sets.**

## Enumerator
Enumerator for trees is in-order enumerator, meaning the values will be sorted by their ordering.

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
    
## Priority queue
Priority queue is implemented as min binary heap, least element is at the top.

### Sample

    var queue = new PriorityQueue<int, Person>();
    queue.Add(10, new Person("Tim"));
    queue.Add(6, new Person("Bob"));
    queue.PeekTop(); // returns Bob
    queue.ExtractTop(); // returns Bob, Tim is now at the top