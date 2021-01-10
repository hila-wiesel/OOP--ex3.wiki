
This class is an inner class to the class DiGraph, represent a single node inside a graph.

## Fields:
Each object created in this class has private fields:
* key
* edge_in
* edge_out
* info
* tag
* visited

### fuctions:
* #### get_key() -
   Returns the key (id) associated with this node.
* #### get_pos() -
   Returns the location of this node, if none return null.
* #### set_pos() -
   Allows changing this node's location.
* #### get_info() -     
   Returns the remark (meta data) associated with this node
* #### set_info() -    
   Allows changing the remark (meta data) associated with this node.
* #### get_tag() -      
   Temporal data (aka color: e,g, white, gray, black) which can be used by algorithms
* #### set_tag() -      
   Allows setting the "tag" value for temporal marking an node - common practice for marking by algorithms.
* #### get_edge_in() - 
   Return comming edges, ny dict: <src id, weight>.
* #### set_edge_in() -
   Allows setting the edge_in.
* #### get_edge_out
   Return out edges, ny dict: <dest id, weight>.
* #### set_edge_out() - 
   Allows setting the edge_out.
* #### has_ni_out() -
   Return whather this node has edge out to the other node
* #### has_ni_in() -
   Return whather this node has edge in from the other node
* #### add_ni_out()
   Allow adding edge to this node from the other
* #### add_ni_in() -
   Allow adding edge from this node to the other
* #### remove_ni_in() - 
   Remove the edge from the other node to this node
* #### remove_ni_out() -
   Remove the edge from the this node to other node






