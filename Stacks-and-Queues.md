# Stacks and Queues

## What is a Stack
A stack is a data structure that consists of Nodes. Each Node references the next Node in the stack, but does not reference its previous.

First In Last Out:

This means that the first item added in the stack will be the last item popped out of the stack.

**LIFO**<br>
Last In First Out

This means that the last item added to the stack will be the first item popped out of the stack.

**Push O(1)**
Pushing a Node onto a stack will always be an O(1) operation. This is because it takes the same amount of time no matter how many Nodes (n) you have in the stack.

When adding a Node, you push it into the stack by assigning it as the new top, with its next property equal to the original top.














