# Graphs

There is no out of the box JavaScript graph class. Graph classes are implemented to fit their use case. However, there are properties of graphs that can help classify and describe graphs.

# Graph Vocab:
`Vertex`, or `Node` - a basic element that holds data in a graph. The data stored in a node can be anything, including another graph or node.
`Edge` - A link between two nodes
`Neighbor` - a node that is accessible in 1 hop from the node in question
`self loop` - an edge from one node back to the same node, in 1 hop

Properties of graphs:
`Undirected` Graphs
  * edges are all 2-way, or are mixed 1-way and 2-way
`Directed` or `digraph` Graphs
  * all edges are 1-way. A `digraph` can still be built to have 2 edges between 2 nodes, going opposite directions to effectively give a 2-way link between those nodes.

`connected` - a graph that allows any node to reach any other node
`disconnected` - a graph that does not allow all nodes to reach every other node, in any number of steps. Note that nodes can be gotten to, but not from and still be disconnected.
`complete` - a graph that has all nodes connected in 1 step

`acyclic` - a graph that as no possibilities of ending up on the same node
`cyclic`- a graph that has a series of moves that allows ending up on the same node, a loop


`Adjacency Matrix` - a 2d matrix of a graph, where each edge is represented with a weight or a 1 or a 0. Note that this can enable matrix operations.
`Adjacency List` - a representation of a graph, giving each node, and a list of the neighbors of that node

`weighted` - a weighted graph is a graph that can have weights to represent a "cost" of traveling from one node to the next
`weight matrix` - a 2d matrix representing the cost of these nodes

`unweighted` - a graph that has no weights

`breadth first` - a traversal in which the neighbors of each node are searched in the order that they are added to a queue. This could be envisioned as visiting all the closest nodes first.
`depth first` - a traversal in which the first encountered nodes are always searched first, equivalent to adding each newly found node to a stack. This could be envisioned as traveling as far in one direction as possible and then doubling back to the next furthest away.

