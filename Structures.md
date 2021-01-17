# Structures
The structures library is one written specifically for this project. However it was written with publishing in mind.

***

It's a lightweight data structure solution mostly aimed at a linked dictionary. 

(Dictionary in which each node contains a ```.next``` for accessing the next node in the structure)

## Linked Dictionary
![Deconstruction of a linked dictionary](https://i.ibb.co/rx3ZS79/Linked-Dictionary.png)

As you can see, the most basic element of the dictionary is a char pointer (referred to as a string). Each node contains two of these strings, encapsulated within a string pair for naming (key and value).

So each node contains a string pair and a pointer to the next node in the dictionary.


## Usage
In order to make use of this library, make sure to include the header in your file:
```C
#include "path/to/header/structures.h"
```
(Mind the difference between <> and "")

To create a dictionary, create a variable of type struct dictionary and assign the result of create_dictionary() to it:
```C
struct dictionary _dictionary = create_dictionary();
```

Now feel free to store data within the dictionary using add, remove, look_up and whatnot.

And always remember to call destroy_dictionary() at the end to clean up your memory:
```C
destroy_dictionary(_dictionary);
```