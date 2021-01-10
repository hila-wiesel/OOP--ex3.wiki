
This class implements the abstract class GraphInterface, which represents a directed weighted graph.

## Fields:
Each object created in this class has private fields:
* nodes 
* v_sise
* e_size.
* ModeCount - keeps the number of changes that happened in the graph.

## Functions:
* #### get_node() - 
   returns the node_data by the node_id,
* #### get_edge() - 
   returns the data of the edge (src,dest), null if none.
* #### addNode() - 
   adds a new node to the graph with the given node_data.
* #### add_edge() -
    Connects an edge with weight w between node src to node dest.
* #### get_all_v() -
   This method returns a pointer (shallow copy) for the collection representing all the nodes in the graph.
* #### all_in_edges_of_node() -
   This method returns a pointer (shallow copy) for the dict representing all the edges getting out of the given node (all the edges starting (source) at the given node).
* #### all_out_edges_of_node() -
    This method returns a pointer (shallow copy) for the dict representing all the edges getting in to the given node (all the edges end (dest) at the given node).
* #### add_node() -
    Add new node to this graph, with the given key.
* #### remove_node() -
   Deletes the node (with the given ID) from the graph and removes all edges which start or end at this node.
* #### remove_edge() -
   Deletes the edge from the graph
* #### has_edge() -
    Return whether there is an edge from src node to dest node.
* #### v_size() -
   Returns the number of vertices (nodes) in the graph
* #### e_size() -
   Returns the number of edges (assume directional graph).
* #### get_mc() -
   Returns the Mode Count - for testing changes in the graph.
 