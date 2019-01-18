## Stacks and Queues

Queues take elements in on one end and emit them on the other, just like a queue at the grocery store. It stores a pointer to the front and back of the queue. It can only add elements at the back. A queue can peek at the front element without removing it. It is said to have FIFO (First in first Out) ordering.

Stacks take elements in on one end and emit them on the same end, just like people getting in an elevator (assuming they all are polite and get off on the same floor). A stack can peek at the top element without removing it. It is said to have FILO (First in last Out) ordering.


**Stacks** can: `push`, `pop`, and `peek`. 
- `Push` adds an element to the top of a stack.
- `Pop` can remove this item from the top of the stack. 
- And `peek` can view the item without popping it. 

A better way to understand stacks is maybe the limitations in what it can't do: 
- There's no way to access any information about how many items are in the stack.
- There's no way to look at informaiton beyond the first element.
- A stack can't insert things into the middle of it


**Queues** can: `enqueue`, `dequeue`, and `peek`.
- `enqueue` adds an element to the back of the queue
- `dequeue` removes an element from the front of the queue
- `peek` looks at the element in the front of the queue without removing it.

What can't a queue do?
- A queue can't tell you how many things are in it.
- A queue can't insert things into the middle of it
- A queue can't tell you anything about the elements that aren't at the front or the back of the line.
