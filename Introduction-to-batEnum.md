This page was dedicated to the module batEnum (Enum), which is widely used for two purposes: 
1. as a bridge for different data structures 
2. efficiently for most one-pass algorithms(there are more algorithms can be linearized than what you expect).  
For powerfulness, It's no more powerful than LazyList, but runs faster, and for most times it's destructive, which means it does not cache he result. But it has a clone function to make the enum sequence clone able, which makes the two enums branch, (clone forces the enum to cache the result and also makes the implementation very tricky ). To understand the page, the basic understanding of LazyList is required.

The fundamental stuff
    

