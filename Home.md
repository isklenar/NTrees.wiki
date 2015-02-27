# NTree wiki

## Introduction

NTree is a .NET library, written in C#, providing implementation of several tree-based data structures. At the moment, these data structures are suppported:

* Unbalanced binary search tree
* Balanced BST (implemented as Red-Black tree) **WIP**
* Priority Queue (binary heap)
* B-Tree **WIP**

Every data structure has both single and key-value pair variants and can be made read-only. Thread-safe version are planned.

## Time complexities

When dealing with data structures, knowing time complexities for every operation is crucial and often reason why one data structure is picked over another.

| Type of tree  | Insert | Remove | Contains |
| ------------- | ------------- | ------------- | ------------- |
| Unbalanced binary tree  | O(log(n))* | O(log(n))*| O(log(n))* |
| Red-Black Tree  | O(log(n))  | O(log(n))  | O(log(n))  | O(log(n))  |

|   | Add | PeekMax | ExtractMax |
| ------------- | ------------- | ------------- | ------------- |
| Priority Queue  | O(log(n))** | O(1)| O(log(n)) |

Please note that times marked with single asterisk mean O(n) complexity worst-case, and double asterisk means amortized complexity.