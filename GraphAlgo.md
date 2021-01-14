This class represents an interface of a graph algorithems by using a DiGraph to apply some methods to the graph and adjusting it in order.
This class is using several but with some changes to the algortihems, such as Dijkstra's algorithm to find the shortest path in the graph and  Kosaraju algorithm to find the amount of SCC there are in the graph.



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


**How to use this class**

```
def check1():
    """
       This function tests the naming (main methods of the GraphAlgo class, as defined in GraphAlgoInterface.
    :return:
    """
    g_algo = GraphAlgo()        # init an empty graph - for the GraphAlgo
    file = "../data/T0.json"
    g_algo.load_from_json(file) # init a GraphAlgo from a json file
    print(g_algo.connected_components())
    print(g_algo.shortest_path(0, 3))
    print(g_algo.shortest_path(3, 1))
    g_algo.save_to_json(file+'_saved')
    g_algo.plot_graph()

```