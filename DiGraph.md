**DiGraph Class**

This class represents an interface of a graph by using `dict` to apply some methods to the graph:

Method | Description | Complexity                  
------------ | -------------|----------                     
__init__()              |Constructor to create a new DiGraph Object| O(1)
nodeAsObj             |Setting the nodes as Objects| O(1)
v_size|Returns the amount of vertics in the graph| O(1)
e_size|Returns the amount of edges in the graph| O(1)
get_all_v            |Returns a dictonary of all the vertices in the graph in a format of key int value as object | O(1)
all_in_edges_of_node |Returns all the nodes that has edges in the vertices. | O(1)
all_out_edges_of_nodes | Retruns a dictotionary of nodes that are connected. | O(1)
get_mc |Returns the numbers of mode count in the graph | O(1)
add_edge | Adding an edge to the graph|O(1)
add_node| Adding an node to the graph | O(1)
remove_node | Removing node from the graph  | O(1)
remove_edge | Removing an edge from the graph  | O(1)
remove_node_from_neighbours  | removing a specific node from a connected vertices  | O(V)
advance_mc | Adding 1 to the mode counter  | O(1)
advance_e| Adding 1 to the amount of edges  | O(1)
get_node | Returns the node  | O(1)


**How to use the class:**

```
g = DiGraph()  # creates an empty directed graph
    for n in range(4):
        g.add_node(n)
    g.add_edge(0, 1, 1)
    g.add_edge(1, 0, 1.1)
    g.add_edge(1, 2, 1.3)
    g.add_edge(2, 3, 1.1)
    g.add_edge(1, 3, 1.9)
    g.remove_edge(1, 3)
    g.add_edge(1, 3, 10)
    print(g)  # prints the __repr__ (func output)
    print(g.get_all_v())  # prints a dict with all the graph's vertices.
    print(g.all_in_edges_of_node(1))
    print(g.all_out_edges_of_node(1))
    g_algo = GraphAlgo(g)
    print(g_algo.shortest_path(0, 3))

```

