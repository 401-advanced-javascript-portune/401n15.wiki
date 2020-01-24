## Binary Trees and Binary Search Trees
## Terminology 
 1. Node - Individual Item in the Data Structure
 2. Root - Top Level node / The original
 3. Left Child - Positioned to the left of the root
 4. Right Child - Positioned to the right of the root
 5. Edge - Link between the parent and child node
 6. Leaf - Node that does not contain any children
 7. Height - number of edge nodes from top to bottom

## Traversals
* 2 Types of traversals
 1. Depth First
 2. Breadth First

### Depth First
* Prioritize going through the depth of the tree first
* 3 methods for depth first
 1. Pre-Order - root >> Left >> Right
 2. In-Order - Left >> Root >> Right
 3. Post-Order - Left >> Right >> Root

![](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/DepthTraversal1.PNG)

#### Pre-Order
* Order from photo Above
 1. A >> B >> D >> E >> C >> F

#### In-Order
* Order from photo Above
 1. D >> B >> E >> A >> F >> C

#### Post-Order
* Order from photo Above
 1. D >> E >> B >> F >> C >> A

### Breath First
* Iterates through the tree by going through each level of the tree node by node
* Loads more like a queue then a stack
![](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/tree-example.png)
* Output of photo above would be 
 1. A >> B >> C >> D >> E >> F

## Binary Tree
* Trees can have any number of children per node
* Binary trees restrict number of children to two
* Nodes can be added where ever there is room in a Binary Tree as long as it does not have any more than two children
* Structure to a BST is normally as follows
 1. Values that are smaller than root are placed to the Left and follows this structure with the children
 2. Values that are larger are placed on the right of master and its parent.
