# Stacks and Queues

## What is a Stack
A stack is a data structure that consists of Nodes. Each Node references the next Node in the stack, but does not reference its previous.

First In Last Out (**FILO**):<br>
This means that the first item added in the stack will be the last item popped out of the stack.

Last In First Out (**LIFO**):<br>
This means that the last item added to the stack will be the first item popped out of the stack.

**Push O(1)**
Pushing a Node onto a stack will always be an O(1) operation. This is because it takes the same amount of time no matter how many Nodes (n) you have in the stack.
When adding a Node, you push it into the stack by assigning it as the new top, with its next property equal to the original top.

> Here is the pseudocode to push a Node onto a stack:
```
ALOGORITHM push(node)
// INPUT <-- node to add
// OUTPUT <-- none

   Node.next <-- Top
   top <-- Node
```

**Pop O(1)**
Popping a Node off a stack is the action of removing a Node from the top. When conducting a pop, the top Node will be re-assigned to the Node that lives below and the top Node is returned to the user.

> Here is the pseudocode for a pop
```
ALGORITHM pop()
// INPUT <-- No input
// OUTPUT <-- top Node of stack

   Node temp <-- top
   top <-- top.next
   temp.next <-- null
   return temp
```

**Peek O(1)**
When conducting a peek, you will only be viewing the top Node of the stack. Traditionally, you always want to peek before conducting a pop. This will ensure that you do not receive a NullExceptionError on your pop action.

>Here is the pseudocode for a peek
```
ALGORITHM peek()
// INPUT <-- none
// OUTPUT <-- top Node of stack

   return top
```

## What is a Queue
Common terminology for a queue is

1. Enqueue - Nodes or items that are added to the queue.
1. Dequeue - Nodes or items that are removed from the queue.
1. Front - This is the front/first Node of the queue.
1. Rear - This is the rear/last Node of the queue.
1. Peek - When you `peek` you will view the `top` Node in the queue. If the queue is empty, and you don’t `peek`, you will receive a `NullReferenceException`

Queues follow these concepts:

First In First Out (**FIFO**):<br>
This means that the first item in the queue will be the first item out of the queue.

Last In Last Out (**LILO**):<br>
This means that the last item in the queue will be the last item out of the queue..

**Enqueue O(1)**
When you add an item to a queue, you use the enqueue action. This is done with an O(1) operation in time because it does not matter how many other items live in the queue (n); it takes the same amount of time to perform the operation.

>Here is the pseudocode for the enqueue method:
```
ALGORITHM enqueue(node)
// INPUT <-- Node to add to queue
// OUTPUT <-- none

   rear.next <-- Node
   rear <-- Node
```

**Dequeue O(1)**
When you remove an item from a queue, you use the dequeue action. This is done with an O(1) operation in time because it doesn’t matter how many other items are in the queue, you are always just removing the front Node of the queue.

> Here is the pseudocode for the dequeue method:
```
ALGORITHM dequeue()
// INPUT <-- none
// OUTPUT <-- removed Node

   Node temp <-- front
   front <-- front.next
   temp.next <-- null

   return temp;
```

**Peek O(1)**
When conducting a peek, you will only be viewing the front Node of the queue. Traditionally, you always want to peek before conducting a dequeue. This will ensure that you do not receive a NullExceptionError on your dequeue action.

> Here is the pseudocode for a peek
```
ALGORITHM peek()
// INPUT <-- none
// OUTPUT <-- front Node of queue

   return front
```

We do not re-assign the next property when we peek because we want to keep the reference to the next Node in the queue. This will allow the front to stay in the front until we decide to dequeue.





