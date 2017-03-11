### What is tcrand?

tcrand is a tool to randomly generate competitive programming's test cases. tcrand can randomly generate common data structures such as graphs, trees, or strings, as simple as:

```c++
TreeRandomizer tree_rand; //prepare the object
tree_rand.depth(50).nodes(1000); //define your constraint
Tree t = tree_rand.next(); //randomize!
```

tcrand is built mainly to integrate with tcframe, although you can use tcrand independently. Furthermore, while this tool is designed for competitive programming field, you may use this as general random data generation.

### How to Install

just clone/download this repository, and use -I <PATH>/tcrand/include when compiling the c++ code.

### Features

Currently, tcrand supports data structure as follow:

* String - Randomly generates a string with given parameters such as length, characters, etc.

* List of String - Randomly generates a list of string.

* Tree - Randomly generates a tree with given parameters such as depth, number of leaves, number of childs, etc. It also able to randomly generate trees with special properties such as star tree, caterpillar tree, binary tree, etc.

### Integration with tcframe

You can easily integrate this with tcframe. See this example.


