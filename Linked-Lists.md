Style of notes - Will reference any information that was not in a previous reading.

# Linked Lists - Canvas Reading https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html

## What is a Linked List [Part 1]
* Sequence of Nodes that are connected to each other
* Each Node referenced the next Node in the link

## Terminology
1. Linked List - Data structure that contains nodes that links to the nest node in the list.
2. Singly - Number the node has. Means that there is only one reference, and points to the nest node in a linked list.
3. Doubly - Two (Double) references within the node. Means there is a reference point to the next and previous node.
4. Node - Individual item that live in a linked list.
5. Next - Each node contains a property called Next, which is the reference to the next link
6. Head - Reference type node to the first node in a linked list.
7. Current - The node that is currently being looked at.

## Traversal
* can not use forEach or for, we rely on using while loop.
* If we go to a node with null, a nullReferenceException will be thrown

## Adding a Node
* Consider Order of operations - all references to each link need to be properly assigned
* if we can not add a node with O(1) efficiency we have to replace the current head of the list with a new node.

## Big O 
* Regardless of the Nodes that this linked list has, it will always be a O(1) time and space because it takes the same amount of time to add a new node to the beginning of the list.

# What's a Linked List, Anyway Part 1 - https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d

## Linear Data Structures
* Sequence and an Order how data structures are constructed and Transverses
* Non-Linear Data Structure - Transverses and constructed in no particular order Can operate non-sequentially, Opposite on Linear Data Structures
* Like using an array in our code, just an ordered list of data

## Memory Management
* In JS or other Dynamically Typed languages we do not have to really worry about Memory Allocation, but it is still good to understand how it works.
* For ex. an array that we create could take up 10 bytes of memory, these items have to be in order one after another in order to read the array. Well the array actually takes up 16 bites. There is 6 wasted bites (Because you can only take all or none of the byte when creating and assigning a variable).
* Linked List allows for the allocation of a single Byte and allows it to be in any order because of references. So it does not eat up or leave any unused.

## Part of a Linked List
* A Single node does not know how long the entire list is, this is because it contains only the next node, or can contain the previous node.

## Lists for all shaped and Sized
* A node can hold any shape or be any size
* Can even reference a node that was already executed in a loop.

# What's a Linked List, Anyway [Part 2]
## Big O
* used to explain the efficiency of an algorithm
* Considerations
 1. Time it takes to complete
 2. Amount of Memory
 3. Always use DRY principles 
