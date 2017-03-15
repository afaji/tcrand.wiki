## ListRandomizer

ListRandomizer randomly generates a list, returned as a vector.

To begin, you have to include
```c++
#include "tcrand/list.hpp"
```
This will enable ListRandomizer class. Next, you can create your randomizer object as follow:

```c++
tcrand:: ListRandomizer<T> list_rand;
```

In this case `T` is the list type that you want to randomize, for example `int` or `string`

### Setting the Engine

Setting the randomizer engine is required for ListRandomizer. This is done by calling method `engine(F)`
where `F` is a functor that returns a random value of `T`. This can be defined with a function, struct, or a lambda, depends on your preferences. For example, let's generate a list of integers where each element is from 0 to 100. We can do this by:

```c++
ListRandomizer<int> list_rand;
list_rand.engine([]{return randInt(0, 100);} );
```

`randInt` is a built-in function from tcrand that you can call to randomly generates an integer. For more info on this, see Utility Functions.

Alternatively, if you don't prefer a lambda, you can do:
```c++
int f(){
    return randInt(0, 100);
}

...

ListRandomizer<int> list_rand;
list_rand.engine(f);
```

### Setting Parameters

The parameters you may set in ListRandomizer are:

* **length(N)** your generated list will have a length of _N_
* **unique()** your generated list's elements are unique
* **distinctElements(D)** your generated list will have exactly _D_ distinct elements. This will conflict with `unique`


### Examples

In this example, we want to randomly generate a vector of string, where each string is lowercase and has a length of 3 to 5. Additionally, we want the list to have exactly 5 distinct elements.

```c++
	//define the object
	StringRandomizer str_rnd;
	ListRandomizer<string> list_rnd;

	//define the string
	str_rnd.charset("[a-z]").length(3, 5);
	
	//define the list
	list_rnd.length(20).distinctElements(5);
	
	//embed the string randomizer into the listrandomizer
	list_rnd.engine( [&] {return str_rnd.next();} );

	//obtain and print the result
	vector<string> res = list_rnd.next();
	for (string v:res)
		cout<<v<<endl;
```