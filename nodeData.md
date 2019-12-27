this class implemens node_data interface.  

**Object variables:**  
* private Point3D location - represent the location of the nodeData(vertex);
* private int key - represent the number of the vertex;
* private int tag -use in functions in Graph-Algo, represent ?? ;
* private double weight - use in functions in Graph-Algo, represent the weight of the nodeData(vertex);  
* private String info -  use in functions in Graph-Algo, represent the path from source vertex to this nodeData(vertex);    

**constructors**:  
* public nodeData(Point3D location)- create a new nodeData(vertex) with given location.  
* public nodeData(node_data other)- copy constructor.  

**mathods**:

* public Point3D getLocation() - return the location of the nodeData(vertex).  
* public void setLocation(Point3D p) - set the location to the given location.   
* public double getWeight() - return the weight of the nodeData(vertex).     
* public void setWeight(double w) - set the weight to the given weight.  
* public String getInfo() - return the info of the nodeData(vertex).   
* public void setInfo(String s) -  set the info to the given info.    
* public int getTag() - return the tag of the nodeData(vertex).   
* public void setTag(int t) - set the tag to the given tag.    