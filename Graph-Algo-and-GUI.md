## **Graph-Algo**
 this class implements graph-algorithems interface.

**Object variables**:
* final int INFINITE = Integer.MAX_VALUE - represent infinite number.
* private graph Dgraph - represent a greph in type DGraph.

**Constructors**:  
* public Graph_Algo() - empty constructor.  
* public Graph_Algo(graph g) - initiate graph algo.  

**Methods**:  
* public void init(graph g) - init this set of algorithms on the parameter - graph.  
* public graph copy() - compute a deep copy of this graph.  
* public void init(String file_name) - init a graph from file with given file_name(the path to the file).  
* public void save(String file_name) - saves the graph to a file with given file_name(the path to the file).  
* public boolean isConnected() - returns true if and only if there is a valid path from EVREY node to each.  
* public double shortestPathDist(int src, int dest) - returns the length of the shortest path between src (start node) to dest (end node).  
* public List<node_data> shortestPath(int src, int dest) -  returns arrayList with the shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest.  
* public List<node_data> TSP(List<Integer> targets) - computes a relatively short path which visit each node in the targets List, can visit a node more than once.  
We implemented with a greedy algorithm,
The algorithm searches for the shortest path between two vertices from the list, and from there searches the shortest path from the same vertex to another vertex in the list and so on.  
This problem does not have a safe solution, since the algorithm can repeat the vertex several times, there are infinite options for where to go, in particular, you can not find a solution in polynomial time, so we chose a greedy algorithm.    
* public int firstIterationTSP(List<Integer> targets) - find the shortest path in the first iteration.  
* public List<Integer> remove(List<Integer> targets, int dest) - remove the target from the list after we went through it.  
* public List<node_data> copyPath(List<node_data> res, List<node_data> tmp) - copy the path between this nodes to the final result.  



## **GUI**
 displays a graph, saves it, init , add/remove vertex, add/remove edge and runs algorithms on it.  

**Object variables**:
* private graph Dgraph - represent a greph in type DGraph.  
* private Graph_Algo g - represent a Graph-Algo.  

**constructors**:
* public GUI(graph Dg) - initiate the Dgraph with the given graph and initiate the Graph-Algo with the Dgraph.   

**methods**:  
* private void initGUI() - initiate the menu bar.
* public void actionPerformed(ActionEvent e) - the action of the menu bar.
* private void saveGraphGui() - initiate save Graph.
* private void initGraphGui() -  initiate load Graph.
* private void addVertexGUI() - initiate add vertex.
* private void addEdgeGUI() - initiate add edge.
* private void removeVertexGUI() - initiate remove Vertex.
* private void removeEdgeGUI() - initiate remove edge.
* private void isConnectedGUI() - initiate is connected.
* private void shortestPathGUI() - initiate short path.
* private void TSPGUI() - initiate TSP.
* public void drawGraph() - draws the graph according to the vertices and the edge, above each vertex write is ID and above each edge write is weight.  
* public void setScale()- set X and Y scales.
* public double equasionY(int x0, int x1, int y0, int y1) - find Y point.
* public double equasionWeight(int x0, int x1, int y0, int y1) - find weight point to write
* public void shortPathDraw(int src, int dest) - draw short path
* public void TSPDraw(List<Integer> targets) - draw TSP path.

**Note- after each change, the graph should be redrawed
