This page documents the semantics of the parent-child relation in different diagram types. In all description A->B means A is the parent of B. The relation appears to be symmetrical.

## Class Diagram

- PackageNode -> ClassNode: If PackageNode contains ClassNode
- PackageNode -> InterfaceNode: If PackageNode contains InterfaceNode 
- PackageNode1 -> PackageNode2: If PackageNode1 contains PackageNode2
- ClassNode -> PointNode: If the PointNode is associated with the class.
- ClassNode -> InterfaceNode: If the PointNode is associated with the Interface

## Sequence Diagram

- CallNode1 -> CallNode2: If CallNode1 calls CallNode2 either on the same object or across objects

## State Diagram

There are no parent-child relations in the state diagram

## Use Case Diagram

The children and parent property of `UseCaseNode` objects appears to be unused.

## Object Diagram

- ObjectNode -> FieldNode: If FieldNode represents a field of ObjectNode

Note that in object diagrams the relation between a FieldNode and its corresponding ObjectNode is also identically captured by the property ObjectNode. There also seems to be no way to go from a field node to its outgoing edges.
