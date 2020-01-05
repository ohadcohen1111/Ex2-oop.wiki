 this class implemens graph interface.  

**Object variables**:  
* private HashMap<Integer, node_data> Vertex - represent the collection of the vertex.  
* private HashMap<Integer, HashMap<Integer, edge_data>> Neib - represent the collection of the edges.
* private int mc - counting the number of the changes in the graph.  

**constructor**: 
* public DGraph()- initiate HashMap Vertex, HashMap Neib and mc to 0.  

**methods**:
* public node_data getNode(int key) - return the node_data by the node_id (key).  
* public edge_data getEdge(int src, int dest) - return the data of the edge (src,dest), if the edge does not exists return null.  
* public void addNode(node_data n) -  add a new node to the graph(add to HashMap vertex) with the given node_data.  
* public void connect(int src, int dest, double w) - connect an edge with weight w between node src to node dest(add to HashMap Neib).    
if the src and the dest are equals or src/dest not exist - throw exception.   
* public Collection<node_data> getV() - return a pointer (shallow copy) for the collection representing all the nodes in the graph.  
* public Collection<edge_data> getE(int node_id) - This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node, neighbors).  
* public node_data removeNode(int key) - delete the node (with the given key) from the graph and removes all edges which starts or ends at this node.(remove the node from HashMap vertex and the edge from HashMap Neib).    
if the node not exist - throw exception.     
* public edge_data removeEdge(int src, int dest) - delete the edge from the graph (remove from HashMap Neib).  
if the src or the dest not exist - throw exception. 
* public int nodeSize() - return the number of vertices (nodes) in the graph (the size of HashMap vertex).  
* public int edgeSize() - return the number of edges (assume directional graph) (the size of the inner HashMap in HashMap Neib).  
* public int getMC() - return the Mode Count - for testing changes in the graph. mc increases with every change in the graph.  


