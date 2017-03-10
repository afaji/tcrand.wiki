## StringRandomizer

StringRandomizer randomly generates a string.

To begin, you have to include
```c++
#include "tcrand/string.hpp"
```
This will enable StringRandomizer and GrammarRandomizer class. Next, you can create your randomizer object as follow:

```c++
tcrand::StringRandomizer str_rand;
```
### Setting Parameters
You may set some parameters for your StringRandomizer, by calling methods below:
* **length(_N_)** - generated string's length will be exactly N
* **length(_Nmin_, _Nmax_)** - generated string's length will be from _Nmin_ to _Nmax_
* **charset(_E_)** - _E_ is a regex. Every characters in your string are going to match _E_.
* **leadingCharset(_E_)** - _E_ is a regex. The first character in your string is going to match _E_.
* **trailingCharset(_E_)** - _E_ is a regex. The last character in your string is going to match _E_.
* **palindrome()** - generated string will be a palindrome

Once you're done configuring the randomizer, call method `next() to randomly generate a string.

### Example

```c++
StringRandomizer str_rand;
str_rand.charset("[GTCA]").length(20).palindrome();
cout<< str_rand.next() <<endl;
```

The code above will generate a palindrome DNA string with a length of 20. The output will be (may vary):
```
AGGCATCCGTTGCCTACGGA
```

If you need more complex string generator that can generate a more structured string, see GrammarRandomizer.