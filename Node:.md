# Node Class
## Main Structure:
In order to make a comfortable structure for every vertex we initialized some parameters for our use:
* **id** - every vertex is being recognized by it's id number.
* **position** - a location data for plotting the vertices. (automatically generated when needed)
* **Ni_node_out** - a dictionary containing data about edges coming out of every node.
* **Ni_node_in** - a dictionary containing data about edges coming from other nodes to current node.
* **visited** - Boolean, for later use when running algorithms.
* **dist** - Int, for later use when running algorithms.
* **info** - String, for later use when running algorithms.
* **toWeight** - float, for later use when running algorithms.

## basic methods for Node
* **init** - a Builder for Node object.
* **str** - To make node data more readable when printing or debugging.
* **get_id** - method to check the ID of a node.
* **deleteNi_in** - delete a node from any node's in neighbors list.
* **deleteNi_out** - delete a node from any node's out neighbors list.
* **getVisited** - check if visited. (Retrurn True/False)
* **setVisited** - set node's visited boolean to True/False.
* **setPosition** - Set a given position into a node.
* **getPosition** - a method to get the position of a node.
* **add_in_Ni** - a method to add node to in_Ni dictionary.
* **add_out_Ni** - a method to add node to Out_Ni dictionary.
* **eq** - a method for comparing between Nodes!

### Example of Node object in our Graphical Plot
![Nodes](https://github.com/KobiSaada/DirectedWeightedGraph-PY/blob/main/ResultsTest/myplot.png?raw=true)