# Digraph Class
After we finish our 'Node' we could build a bigger class relying on Node, 
## Main Structure:
In order to make a comfortable structure for every vertex we initialized some parameters for our use:
* **Graph_DW** - our main Dictionary containing all graph's nodes.
* **num_vertices** - an integer used for counting each graph's Nodes.
* **edge_size** - a dictionary containing data about edges coming out of every node.
* **Mc** - an integer for counting the number of moves recorded since Graph was built.

## basic methods for DirectedGraph
* **init** - a Builder for Digraph object.
* **get_vertex** - method to find a node in the graph by it's id.
* **add_edge** - method to add edge (inside graph data structure) between 2 given nodes.
* **get_all_v** - returns a sorted dictionary of all nodes inside the graph
* **add_node** - add 1 node object to our graph.
* **remove_edge** - remove a chosen edge (if exists)
* **get_mc** - returns the Move Counter value (moves since graph was created)
* **all_in_edges_of_node** - a method to show nodes which have directed edges into current node.
* **all_out_edges_of_node** - a method to show nodes which current node have edge .
* **get_vertex_list** - a method to get a list of all nodes inside the graph.
* **remove_node** - a metho to remove 1 node from the graph (if exists) and also remove all connected edges for that node.

* **contains** - a method to add node to Out_Ni dictionary.

* **eq** - a method for comparing between Nodes!

### Example of a Directed Weighted Graph object in our Graphical Plot
![Nodes](https://github.com/KobiSaada/DirectedWeightedGraph-PY/blob/main/ResultsTest/myplot-graph.png?raw=true)