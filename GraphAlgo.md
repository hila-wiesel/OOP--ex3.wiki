This class implements the abstract class GraphAlgoInterface, and represents graph algorithms.

## Fields:
Each object that created in this class has private field:
* graph - that the object can do changes on it.

## Fanctions:

### Main fanctions:

* #### getGraph() -  
   Return the underlying graph of which this class works
.
 
* #### shortestPathDist() -  
   This function return the length of the shortest path from src node to dest node, using the helper function- Dijkstra to get the distance from src to dest.
    return -1 if there is no path between the two.

* #### shortest_path() -  
   This function returns the tuple - (distance, the path).
 The path from the src node to dest node, using the helper function- Dijkstra to get the previous node from each node that in the shortest path back from dest to src.
Distance - the path length.

* #### save_to_json() -  
   This function saves the graph in JSON format to a new file in the given string name file.

* #### load_from_json() -  
   This function loads the details from the given file (JSON file) and creates a new graph in accordance with it, and init the graph to the WGraph_Algo.

* #### connected_component() - 
   Finds the Strongly Connected Component(SCC) that node id1 is a part of. Return a list.

* #### connected_components() -
    Return all the Strongly Connected Component(SCC) in this graph. Return list of list.

* #### plot_graph() -
    Draw the graph.

### Helper fanctions:

* #### dijkstra-   
   This function use in this class for help an other algorithms get the shortest path between two nodes and the shortest path length, by moving from the src node to its neighbors and set their tag (that save distance from src) in accordance to the weight between them, and then moving to each of their neighbors and set their tag accordance to the weight between them plus their "parents" tag cetera. at the same time dijkstra saves the parent (previously node) for each node, for using in in other function.

* #### bfs() - 
    this function used in this class to help other algorithms get the Strongly Connected Component of the nodes.
        by moving from the src node to its neighbors and set its arrive field to True, and then moving to each of their neighbors and set arrive field to True and et cetera. In this function there is no restart to arrive field because we will use this information. The restart will be in the algorithms that use it.

* #### restart -   
   restart the info - necessary before using the Dijkstra algorithm (that change info) 

