## What is a Stack
* Datastructure that consists of Nodes
* Each node references the next node in the stack but does not Reference the previous

## Terminology
1. Push - Nodes or Items that are put into the stack are pushed
2. Pop - Nodes or items are removed from the stack are popped. (If stack is empty and you attempt to pop you will recieve NullReferenceException)
3. Top - Top of the stack
4. Peek - View the top of the stack

## FILO
* First In Last Out
 1. First item in the stack will be the last item to leave

## LIFO
* Last item in the stack will be the first item popped out

## Stack Visualization
* Top most is designated as the TOP
* When you pop something from the stack you pop the top

## Push O(1)
* Pushing a node onto the stack will put it into the O(1) position
 1. This is because it will take the same amount of time no matter the number of nodes
### Steps to push 
 1. Have the node you want to add
 2. Assign the Next property you the node you want to add to the current TOP
 3. Re-assign the new top to the new node
 4. Done

## POP O(1)
* Removes the current top node
### Steps to POP
 1. Create a reference names temp that points to the TOP
 2. Re-assign TOP to the value that the next property is referencing, ex. the next node
 3. Clear out the next property in the node we are doing the pop. Assign null to next property
 4. Allow the collector to remove it from the stack, return the temp

## Peek O(1)
* Used to see the node on the top of the stack
* Always peek before you pop a node, to ensure NullExceptionError does not happen on your pop action

## What is a Queue
## Terminology
 1. Enqueue - Nodes or items that are added to the queue 
 2. Dequeue - Nodes or items that are removed from the queue
 3. Front - The first node of the queue
 4. Rear - The last node of the queue
 5. Peek - Review the Top node, If empty and you do not peek you will recieve NullReferenceExceptions

## FIFO
* First In First Out
 1. The first item in the queue will be the first item out
## LILO
* Last In Last Out
 1. The last item in the queue will be the last item out of the queue

## Queue Visualization
* Side load right to left visual, vs Top down like a stack

## Enqueue O(1)
* When adding to the queue, use enqueue. Operations will still take the same amount of time no matter the amount in the queue

### Adding to the queue
 1. Change the next property of the current top to the next node you want to add
 2. Re-assign the rear reference to point to the new node
 3. Done

### Dequeuq O(1)
* To remove an item from the queue
* You will always remove the front item, still takes the same amount of time no matter how many items

### Removing from the Queue
 1. Create a temp node and have it point to the same node that front is.
 2. Re-assign the front node to the next node
 3. Re-assign the next property to the second node in line, re-assign the temp node to null and let collector clean up the removed node
 4. Done

## Peek O(1)
* When conducting peek you will only see the node on front
* Before executing always Peek before Dequeue


