Resources
Read: Linked Lists
Read: What’s a Linked List, Anyway pt1
Read: What’s a Linked List, Anyway pt2

Linked List = a sequential (linear) data structure 
      Like Arrays, order matters 
      Unlike Arrays, the storage (bytes) doesn't have to be in a contiguous block, bytes can be scattered
      Unlike Arrays, linked lists are dynamic data structures 

Linked Lists almost always have a 'start' or a head, and the end of the list is just a 'null' space

These information packets are nodes 

Each node has only two parts: the data (what information the node contains) and the information to reference the next node in line 
"A node only knows about what data it contains, and who its neighbor is."

Singly linked lists are the simplest type of linked list, based solely on the fact that they only go in one direction

Doubly linked lists can also have a reference pointer to its preceding node, also

Circular linked list doesn’t end with a node pointing to a null value, instead it has a node that acts as the tail of the list (rather than the conventional head node), and the node after the tail node is the beginning of the list