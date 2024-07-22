Below is an example of how to create a list of strings using heapguard.

```
#include "heap.h"

int main() {
 // First let's not forget to initialise heapguard so that we can exit the program gracefully.
 initheapguard();

 //Let's create a list
 List test;
 
 //In order for heapguard to be able to modify the List we need to create a pointer for the list:
 List *testptr = &test;
 
 //Now we can initialize the list in memory, be sure to pass the pointer to the initList function:
 initList(testptr);
 
 // Now let's save our list to memory:
 setListItem(testptr, "This");
 setListItem(testptr, "is");
 setListItem(testptr, "a");
 setListItem(testptr, "test");
 
 return 0;
}
```