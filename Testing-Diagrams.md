## Class Diagram
### Basic Nodes and Edge Creation
1. Create a `ClassNode`, `InterfaceNode`, `PackageNode`, 'NoteNode` with attributes for all fields.
2. Attempt to create any edge with any other edge. They should all create edges except for node edges, which should only be possible to/from `NoteEdge`s. If an edge is drawn from a node to a `NoteNode`, the origin will be the origin node selected. If a `NoteEdge` is draw from a `NoteNode`, the end will be any point upon which the edge is released even if it is over a node. **Issue #79**.

### Node Movement
1. Move an individual node of any type. **Issue #80**.
2. Move a section of nodes and edges. Everything should move in sync.
3. Move a node connected to another node. The edge should redraw accordingly.

### Deletion and Undo
1. Delete a node and undo. The node should reappear. Same with cut.
2. Delete an edge and undo. The node should reappear. Same with cut.
3. Delete an edge and node combination and undo. The node and edge should reappear. Same with cut.

### Copy and Paste
1. Copy a single node and paste it. A new node should reappear in the top left corner.
2. Cut a single node and paste it. The node should appear in the top left corner.
3. Copy and paste two nodes connected by an edge. A new identical group should reappear in the top left corner.
4. Cut and paste two nodes connected by an edge. The group should reappear in the top left corner.

### Package Containment
1. Add a class to a package, move it around. Issue #74