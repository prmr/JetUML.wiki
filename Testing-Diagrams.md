## Class Diagram
### Basic Nodes and Edge Creation
1. Create a `ClassNode`, `InterfaceNode`, `PackageNode`, `NoteNode` with attributes for all fields.
2. Attempt to connect any node with any other node (including self-nodes). This should all create edges except for node edges, which should only be possible to/from `NoteEdge`s. If an edge is drawn from a node to a `NoteNode`, the origin will be the origin node selected. If a `NoteEdge` is draw from a `NoteNode`, the end will be any point upon which the edge is released even if it is over a node. 

### Node Movement
1. Move an individual node of any type. 
2. Move a selection of nodes and edges. Everything should move in sync.
3. Move a node connected to another node. The edge should redraw accordingly.

### Deletion and Undo
1. Delete a node and undo. The node should reappear. Same with cut.
2. Delete an edge and undo. The edge should reappear. Same with cut.
3. Delete an edge and node combination and undo. The node and edge should reappear. Same with cut. 
4. Create two class nodes inside a package. Delete one. Undo. It should reappear inside the package.
5. Create a class within a package within a package. Delete the class and undo. Same with cut.

### Copy and Paste
1. Copy a single node and paste it. A new node should reappear in the top left corner.
2. Cut a single node and paste it. The node should appear in the top left corner.
3. Copy and paste two nodes connected by an edge. A new identical group should reappear in the top left corner. Undo. The entire operation should be undone at once.
4. Cut and paste two nodes connected by an edge. The group should reappear in the top left corner. Undo. The paste operation should be undone as a group, then the cut.

### Package Containment
1. Create a package node and add two classes and a package to it.
2. Add a class to the inner package.
3. Connect the inner nodes with edges.
4. Cut the package and paste it. Copy and paste it.

## Sequence Diagram
### Basic Nodes and Edge Creation
1. Create two ImplicitParameterNodes
2. Try to link them with any kind of edge (not allowed)
3. Create a CallNode on the left ImplicitParameterNode
4. Try to link the CallNode to the life line of the right Node with any kind of edge except a CallEdge (not allowed)
5. Link the callNode with the right life line. Both a CallNode and a CallEdge are created.
6. Create a self edge on the right CallNode. An inner CallNode is created.
7. Create a new ImplicitParameterNode
8. Link the inner CallNode to the ImplicitParameterNode (top box). A "creates" edge should be created.
9. Add a return edge from the second CallNode to the original CallNode
10. Add a callEdge from the initial CallNode to the newly created ImplicitParameterNode's life line.
11. Add a callEdge from the initial CallNode to the newly created ImplicitParameterNode's top box.
12. Create a new Sequence Diagram with two implicit parameter nodes
13. Create a call edge between the two
14. Create a note node
15. Create various note edges by dragging from the note nodes (point nodes are created).
16. Create a note edge by dragging from ImpliciparameterNodes or Call Nodes (does not work. Should it?) 

### Node Movement
1. Create two implicit parameter nodes with a call edge between them.
2. Select each node one by one and try to move it. Implicit parameter nodes should only move right-left. The left call node should only move up-down. The right call node should not move. The edge should not move.
3. Select the entire graph.
4. Move right-to-left. The callnodes should not move down. Repeat with a "Created" ImplicitParameterNode.

### Deletion and Undo
1. Delete a single implicit parameter node and undo. The node should reappear. Same with cut.
2. Delete an implicit parameter node with a call node. The call node is deleted. Undo, the call node is put back. Same with cut.
3. Delete a node in a call sequence. The target call node and all their children are deleted. Undo puts it back. Same with cut.
4. Delete a call node in the middle of a three-node call sequence. All incoming and outgoing edges are recursively removed. Undo puts everything back. Same with cut. 
5. Delete a return edge. Put it back with undo. Same with cut.
6. Delete a call node with both and incoming edge and a return edge. Undo. 

### Copy and Paste
1. Copy a single implicit parameter node and paste it. A new node should reappear in the top left corner.
2. Cut a single implicit parameter node node and paste it. The node should appear in the top left corner.
3. Copy and paste an implicit parameter node with a call node. A new identical group should reappear in the top left corner.
4. Copy and paste a sequence diagram graph. The whole thing reappears.
5. Copy a partial graph that includes only call nodes and edges but not their implicit parameter nodes. Open a new empty sequence diagram, paste the selection. Nothing should be pasted.

## State Diagram
### Basic Nodes and Edge Creation
1. Create a state diagram with two state nodes, one start node, one end node, and edges between all of these, including back-and-forth between two states. Label the edges.
2. Attempt to connect any kind of state node with a note edge. This should transparently not work. 
3. Create a note edge by starting from the note node. This should create point nodes everywhere including on top of existing nodes.
4. Create a note edge by starting from state nodes. This should link the actual node, not create a point node.

### Node Movement
1. Move an individual node of any type individually.
2. Move a selection of nodes and edges. Everything should move in sync.
3. Move a node connected to another node. The edge should redraw accordingly.

### Deletion and Undo
1. Delete a start node with an attached edge. Both the node and the edge disappear. Undo. Both node and edge reappear. Same with end node. Same with cut.
2. Delete a state node with an attached edge. Both the node and the edge disappear. Undo. Both node and edge reappear. Same with cut.

### Copy and Paste
1. Copy a single state node and paste it. A new node should reappear in the top left corner.
2. Cut a single node and paste it. The node should appear in the top left corner.
3. Copy and paste two nodes connected by an edge. A new identical group should reappear in the top left corner. 
4. Cut and paste two nodes connected by an edge. The group should reappear in the top left corner.

## Object Diagram
### Basic Nodes and Edge Creation
1. Create a `ObjectNode` and give it a name.
2. Attempt to create a field node anywhere except inside an object node. It does not work.
3. Create two field nodes inside an object node.
4. Create another object node.
5. Create a note node.
6. Try creating a note edge from anywhere to anywhere except linking to a note edge. Doesn't work.
7. Create a note edge from the note node to anywhere.
8. Create a note edge from an object node to a node node.
9. Try to create a note edge from a field node. Does not work.
10. Create an association edge between object nodes.
11. Try to create an association edge between an object node and a note node. Doesn't work.
12. Try to create an object reference to a note node. Does not work.
13. Create an object reference from a field to the node itself. The value "value" text gets erased and the reference is added.
14. Create an object reference from the other field to a different object.
15. Change the property of a field to a boxed value.

### Node Movement
1. Move an individual node of any type. 
2. Move a selection of nodes and edges. Everything should move in sync.
3. Move a node connected to another node. The edge should redraw accordingly.

### Deletion and Undo
1. Delete a note node and undo. The node should reappear. Same with cut. Same with note node.
2. Delete a field node and undo. The node should reappear. Same with cut. 
3. Delete an edge and undo. The edge should reappear. Same with cut.
4. Select and delete an edge and node combination and undo. The node and edge should reappear. Same with cut. 

### Copy and Paste
1. Copy a single node and paste it. A new node should reappear in the top left corner.
2. Cut a single node and paste it. The node should appear in the top left corner.
3. Copy and paste two nodes connected by an edge. A new identical group should reappear in the top left corner.
4. Cut and paste two nodes connected by an edge. The group should reappear in the top left corner.

## Use Case Diagram
### Basic Nodes and Edge Creation
1. Create a node of each type with attributes.
2. Attempt to create any edge with any other edge. They should all create edges except for node edges, which should only be possible to/from `NoteEdge`s. If an edge is drawn from a node to a `NoteNode`, the origin will be the origin node selected. If a `NoteEdge` is draw from a `NoteNode`, the end will be any point upon which the edge is released even if it is over a node. 

### Node Movement
1. Move an individual node of any type. 
2. Move a section of nodes and edges. Everything should move in sync.
3. Move a node connected to another node. The edge should redraw accordingly.

### Deletion and Undo
1. Delete a node and undo. The node should reappear. Same with cut.
2. Delete an edge and undo. The edge should reappear. Same with cut.
3. Delete an edge and node combination and undo. The node and edge should reappear. Same with cut. 

### Copy and Paste
1. Copy a single node and paste it. A new node should reappear in the top left corner.
2. Cut a single node and paste it. The node should appear in the top left corner.
3. Copy and paste two nodes connected by an edge. A new identical group should reappear in the top left corner.
4. Cut and paste two nodes connected by an edge. Other connected edges should be removed. The group should reappear in the top left corner.