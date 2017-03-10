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
* **node(_N_)** - generated graph will have _N_ nodes
* **edge(_E_)** - generated graph will have _E_ edges. If you did not set this, _E_ will be equal to _N_ * 1.1
* **directed(_b_)** - set _b_ to `false` to make the randomizer generate an undirected graph. this is true by default.
* **loop(_b_)** - set _b_ to `true` to enable [loop](https://en.wikipedia.org/wiki/Loop_(graph_theory)). This is false by default
* **component(_C_)** - generated graph will have _C_ [components](https://en.wikipedia.org/wiki/Connected_component_(graph_theory)). The number of component is 1 by default.
* **scc(_C_)** - generated graph will have exactly _C_ [strongly connected components] (https://en.wikipedia.org/wiki/Strongly_connected_component). This is only applicable on directed graph. If this parameter is not set, the number of scc can be any.

You can chain and combine all parameters above as you like, for example:
```c++
graph_rand.node(10).edge(20).directed(false);
Graph g = graph_rand.next();
```

### Setting Property
You may additionally set a property of your graph. Different from the parameter, you can only set at maximum one property. You may combine property with some parameters, but be cautious as some properties will ignore certain parameter(s).

* **dag()** - this will generate a [directed acyclic graph] (https://en.wikipedia.org/wiki/Directed_acyclic_graph). By setting this, the graph will always be directed.

## Graph

Graph is a special class that holds the result of GraphRandomizer. You may simply print your result to `file` by calling `print(file = stdout)` method. This will print a graph based on this format:
- First line is 2 integers _N_ and _E_, the number of nodes and edges respectively.
- The next E lines consist of 2 variable _path_from[i]_ and _path_to[i]_, meaning there is an edge from _path_from[i]_ to _path_to[i]_.

Additionally, you may call methods below:
* **node()** - this will return an integer N, the number of nodes in your graph.
* **edge()** - this will return an integer E, the number of edges in your graph.
* **path()** - this will return a `tuple<vector<int> , vector<int> >` that desribe the graph edge in _path_from_ and _path_to_.
* **pathTo()** - this will return a `vector<int>` that describe vector _path_from_
* **pathFrom()** - this will return a `vector<int>` that describe vector _path_to_
* **shufflePath()** - this will shuffle the path order

### Example

TBD