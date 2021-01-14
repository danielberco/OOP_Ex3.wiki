Welcome to the OOP_Ex3 wiki!

**Project's api and classes:**



________________________

**DiGraph functions and complexity:**

This class is implented by using the following keys:
* nodes that the key is int and the value is tuple of int and float.
* nodes_obj that represnts the connected nodes .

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


**GraphAlgo functions and complexity:**

Method | Description | Complexity                  
------------ | -------------|----------                     
__init__()              |Intiliaize the DiGraph class to the GraphAlgo to use all of the class methods| O(1)
get_graph| Returns the graph that is DiGraph implemetns | O(1)
load_from_json | Loads a DiGraph by usig json file format | O(V+E)
save_to_json | Saves a DiGraph to a json file format | O(V+E)
change_key_to_int | Adjusting the graph in to a dictoniary | O(V)
shortest_path | Returns the shortest path between two connected nodes | O(V+E)
connected_component | Returns a list of the SCC with a given vertex | O(V*(V+E))
connected_components | Returns a list of all the lists thats contains SCC with a given graph |O(V*(V+E))
plot_graph | Ploting the graph by using MatPlot | O(V+E)
Dijkstra | A function that implements Dijkstra algorithem to find the shortest path | O(V+E)
Kosaraju | A function that implements Kosaraju algorithem |  O(V*(V+E))






