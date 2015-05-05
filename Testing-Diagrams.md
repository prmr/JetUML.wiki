## Class Diagram
### Basic Nodes and Edge Creation
1. Create a `ClassNode`, `InterfaceNode`, `PackageNode`, 'NoteNode` with attributes for all fields.
2. Attempt to create any edge with any other edge. They should all create edges except for node edges, which should only be possible to/from `NoteEdge`s. If an edge is drawn from a node to a `NoteNode`, the origin will be the origin node selected. If a `NoteEdge` is draw from a `NoteNode`, the end will be any point upon which the edge is released even if it is over a node. Issue #79: It is possible to connect Class, Interface, and Package nodes with `NoteEdge`s.

### Node Movement
1. Move an individual node of any type. Issue 
2. Move a section of nodes and edges. Everything should move in sync.
