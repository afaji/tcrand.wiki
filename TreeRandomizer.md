## TreeRandomizer

TreeRandomizer randomly generates a Tree.

To begin, you have to include
```
#include "tcrand/tree.hpp"
```
This will enable TreeRandomizer and Tree class. Next, you can create your randomizer object as follow:

```
tcrand::TreeRandomizer tree_rand;
```


### Setting Parameters
You may set some parameters for your TreeRandomizer, by calling methods below:
* **node(_N_)** - generated tree will have _N_ nodes
* **depth(_D_)** -  generated tree will have depth _D_
* **leaf(_Lmin_ , _Lmax_ )** - generated tree will have _Lmin_ to _Lmax_ leaves
* **child(_Cmin_ , _Cmax_)** - Every internal node will have has _Cmin_ to _Cmax_ childs
* **root(_R_)** - set your tree root to _R_. Your tree root is 0 by default
* **path_weight(_Wmin_ = 0, _Wmax_ = 100)** - gives random weights for each path. If not set, the weight will be from 0 to 100
* **node_weight(_Wmin_ = 0, _Wmax_ = 100)** - gives random weights for each node. If not set, the weight will be from 0 to 100
* **weight(_Wmin_ = 0, _Wmax_ = 100)** - gives random weights for each path and node. If not set, the weight will be from 0 to 100

You can chain and combine all parameters above as you like, for example:
```
tree_rand.leaf(100, 150).node(500);
Tree t = tree_rand.next();
```

### Setting Property
You may additionally set a property of your tree. Different from the parameter, you can only set at maximum one property. You may combine property with some parameters, but be cautious as some properties will ignore certain parameter(s).

* **chain()** - this will generate a chain tree. i.e, the tree's depth is equal to the tree's node. This property ignores _leaf_, _depth_ and _child_ configurations
* **star()** - this will generate a [star tree](https://en.wikipedia.org/wiki/Star_(graph_theory)). This property ignores _leaf_, _depth_ and _child_ configurations
* **caterpillar()** - this will generate a [caterpillar tree] (https://en.wikipedia.org/wiki/Caterpillar_tree).



## Tree

Tree is a special class that holds the result of TreeRandomizer. You may simply print your result to `file` by calling `print(file = stdout)` method. This will print a tree based on this format:
First line is an integer _N_, the number of nodes in the tree
The next N-1 lines consists of 2 variable _a_ and _b_, where node _a_ and _b_ is directly connected.



