# Graphs

A `graph` is a common data structure that consists of a finite set of `nodes` (or `vertices`) and a set of `edges` connecting them.

A `pair (x,y)` is referred to as an edge, which communicates that the `x vertex` connects to the `y vertex`.


## Types of nodes

* **Root node:** The root node is the ancestor of all other nodes in a graph. It does not have any ancestor. Each graph consists of exactly one root node. Generally, you must start traversing a graph from the root node.
* **Leaf nodes:** In a graph, leaf nodes represent the nodes that do not have any successors. These nodes only have ancestor nodes. They can have any number of incoming edges but they will not have any outgoing edges.

## Types of graphs

* **Undirected:** An undirected graph is a graph in which all the edges are bi-directional i.e. the edges do not point in any specific direction.***For example tree***.<br>
![](https://he-s3.s3.amazonaws.com/media/uploads/5069914.jpg)

* **Directed:** A directed graph is a graph in which all the edges are uni-directional i.e. the edges point in a single direction.<br>
![](https://he-s3.s3.amazonaws.com/media/uploads/59ec874.jpg)

* **Weighted:** In a weighted graph, each edge is assigned a weight or cost. Consider a graph of 4 nodes as in the diagram below. <br>
![](https://he-s3.s3.amazonaws.com/media/uploads/6fd9992.jpg)

* **Cyclic:** A graph is cyclic if the graph comprises a path that starts from a vertex and ends at the same vertex. That path is called a cycle. An acyclic graph is a graph that has no cycle.<br>


## Types of Graph Representations:

### 1. Adjacency List:
To create an Adjacency list, an array of lists is used. The size of the array is equal to the number of nodes.<br>
A single index, array[i] represents the list of nodes adjacent to the ith node.
![]()

### 2. Adjacency Matrix:
An Adjacency Matrix is a 2D array of size V x V where V is the number of nodes in a graph. A slot matrix[i][j] = 1 indicates that there is an edge from node i to node j.<br>
![]()


