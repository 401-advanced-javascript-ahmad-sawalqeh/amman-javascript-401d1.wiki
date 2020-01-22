# Implementation: Linked Lists

## Linear data structures
which means that there is a sequence and an order to how they are constructed and traversed. In ***non-linear data structures*** items don’t have to be arranged in order, which means that we could traverse the data structure non-sequentially.

## Memory management
when a linked list is born, it doesn’t need 7 bytes of memory all in one place. One byte could live somewhere, while the next byte could be stored in another place in memory altogether! Linked lists don’t need to take up a single block of memory;

The fundamental difference between arrays and linked lists is that arrays are static data structures, while linked lists are dynamic data structures. A static data structure needs all of its resources to be allocated when the structure is created; a dynamic data structure can shrink and grow in memory. It doesn’t need a set amount of memory to be allocated in order to exist, and its size and shape can change, and the amount of memory it needs can change as well.

## Parts of a linked list
A linked list is made up of a series of nodes, which are the elements of the list. The starting point of the list is a reference to the first node, which is referred to as the head.The end of the list isn’t a node, but rather a node that points to null, or an empty value.A single node is also pretty simple. It has just two parts: data, or the information that the node contains, and a reference to the next node.

## Lists for all shapes and sizes
**Singly linked** lists are the simplest type of linked list, based solely on the fact that they only go in one direction. There is a **single track** that we can traverse the list in; we start at the **head** node, and traverse from the root until the **last** node, which will end at an empty **null** value.

But just as a node can reference its subsequent neighbor node, it can also have a reference pointer to its preceding node, too! This is what we call a **doubly linked list**, because there are **two references** contained within each node: a reference to the **next** node, as well as the **previous** node. This can be helpful if we wanted to be able to traverse our data structure not just in a single track or direction, but also backwards, too.





