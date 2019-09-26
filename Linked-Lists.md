Linked lists are objects that are linked together to store information.  They work a lot like arrays but with more work and less easy to find things.  Each node in the list only keeps track of the nodes that come before and after it and because each node is an object it's memory is assigned independently instead of being assigned in a block like an array.

These kinds of data structures are navigated by fallowing the pointers that are built into nodes from node to node.  

Linked lists in JS are usually made using class constructors that build in information and pointers to the nodes that come before and after it in the data structure.