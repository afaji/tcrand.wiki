TreeRandomizer randomly generates a Tree.

To begin, you have to include
```
#include "tcrand/tree.hpp"
```
This will enable TreeRandomizer and Tree class.

### Setting Parameters
You may set some parameters for your TreeRandomizer, by calling methods below:
* **depth(_N_)** - generate a random tree with depth _N_
* **leaf(_Lmin_ , _Lmax_ )** - generate a random tree with _Lmin_ to _Lmax_ leaves
* **child(_Cmin_ , _Cmax_)** - generate a random tree where every internal node has _Cmin_ to _Cmax_ childs
* **root(_R_)** - set your tree root to _R_. Your tree root is 0 by default
* **path_weight(_Wmin_ = 0, _Wmax_ = 100)** - gives random weights for each path. If not set, the weight will be from 0 to 100
* **node_weight(_Wmin_ = 0, _Wmax_ = 100)** - gives random weights for each node. If not set, the weight will be from 0 to 100
* **weight(_Wmin_ = 0, _Wmax_ = 100)** - gives random weights for each path and node. If not set, the weight will be from 0 to 100

You can combine all parameters above as you like, for example:
```
tree_rand.leaf(100, 150).node(500);
Tree t = tree_rand.next();
```

### Setting Property
You may additionally set a property of your tree. Different from the parameter, you can only set at maximum one property. You may combine property with some parameters, but be cautious as some properties will ignore certain parameter(s).

* **chain()** - this will generate a chain tree. i.e, the tree's depth is equal to the tree's node. This property ignores _leaf_, _depth_ and _child_ configurations
* **star()** - this will generate a [star tree](https://en.wikipedia.org/wiki/Star_(graph_theory)). This property ignores _leaf_, _depth_ and _child_ configurations
* **caterpillar()** - this will generate a [caterpillar tree] (https://en.wikipedia.org/wiki/Caterpillar_tree). 







