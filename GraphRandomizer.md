## GraphRandomizer

GraphRandomizer randomly generates a Graph.

To begin, you have to include
```c++
#include "tcrand/graph.hpp"
```
This will enable GraphRandomizer and Graph class. Next, you can create your randomizer object as follow:

```c++
tcrand::GraphRandomizer graph_rand;
```
### Setting Parameters
You may set some parameters for your GraphRandomizer, by calling methods below:
* **node_count(_N_)** - generated graph will have _N_ nodes
* **edge_count(_E_)** - generated graph will have _E_ edges. If you did not set this, _E_ will be equal to _N_ * 1.1
* **directed()** - The generated graph will be constructed by assuming it is directed. 
* **self_loop()** - enables a [self loop](https://en.wikipedia.org/wiki/Loop_(graph_theory)). 
* **component_count(_C_)** - generated graph will have _C_ [components](https://en.wikipedia.org/wiki/Connected_component_(graph_theory)). The number of component is 1 by default.
* **scc_count(_C_)** - generated graph will have exactly _C_ [strongly connected components(https://en.wikipedia.org/wiki/Strongly_connected_component). This is only applicable on directed graph. If this parameter is not set, the number of scc can be any.
* **multigraph()** - enable [multigraph](https://en.wikipedia.org/wiki/Multigraph). i.e. multiple edges with same end nodes.
* **index_base(b)** - set your index base to b. Default is 0

You can chain and combine all parameters above as you like, for example:
```c++
graph_rand.node_count(10).edge_count(20).directed();
Graph g = graph_rand.next();
```

### Setting Property
You may additionally set a property of your graph. Different from the parameter, you can only set at maximum one property. You may combine property with some parameters, but be cautious as some properties will ignore certain parameter(s).

* **dag()** - this will generate a [directed acyclic graph](https://en.wikipedia.org/wiki/Directed_acyclic_graph). By setting this, the graph will always be directed.

## Graph

Graph is a special class that holds the result of GraphRandomizer. 

You may call methods below:
* **node_count() : int** - this will return an integer N, the number of nodes in your graph.
* **edge_count() : int** - this will return an integer E, the number of edges in your graph.
* **edges() : pair<vector<int>,vector<int>>** - this will return your graph edges

### Example

```c++
	GraphRandomizer gr;
	Graph g = gr.node_count(10)
				.edge_count(15)
				.self_loop()
				.next();

	vector<int> p1, p2;
	p1 = g.edges().first;
	p2 = g.edges().second;
	
	for (int i=0;i<g.edge_count();i++){
		cout<<p1[i] <<" "<<p2[i]<<endl;
	}
```