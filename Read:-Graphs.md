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




