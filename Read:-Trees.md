# Terminology
* Node: the individual items/data that make up the data structure tree
* Root: the first/top Node in a tree
* Left Child: the node that is positioned to the left of the root
* Right Child: the node that is positioned to the right of the root
* Edge: the link between two nodes
* Leaf: a node that does not contain children
* Height: the number of edges from the root to the furthest node

## Traversals
1. Depth First: traverse the entire height of a branch before other paths
* Preorder (Root, Left, Right)
* Inorder (Left, Root, Right)
* Postorder (Left, Right, Root)
The most common/elegant way to traverse a tree with DFS is through recursion.

2. Breadth First: traverse the nodes closest to the root before increasing depth
* Uses a queue to order which nodes to visit next

## Binary Trees
* Contain at most 2 children
* Insert/Search: O(n) time, O(w) space ('w' = largest width)

## Binary Search Trees
* All values smaller than the root -> left children
* All values larger than the root -> right children
* Insert/Search: O(h) time (best case: O(logn), worst case: O(n)); O(1) space