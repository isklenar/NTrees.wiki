# Usage
Base class for all trees is class `Tree<T>`, which inherits from `ICollection<T>`. In order to trees to function properly, `T` has to implement `IComparable` interface.

## Sample usage for single-value trees
    var myRBTree = new RBTree<Person>();
    
    myRBTree.Add(new Person("Tim"));
    myRBTree.Contains(new Person("Tim")); //true
    myRBTree.Delete(new Person("Bob")); //false
