This page documents the semantics of the parent-child relation in different diagram types. In all description A->B means A is a child of B

## Class Diagram

- ClassNode -> PackageNode: If ClasNode is contained in PackageNode
- InterfaceNode -> PackageNode: If InterfaceNode is contained in PackageNode
- PackageNode1 -> PackageNode2: If PackageNode1 is contained in PackageNode2

## Sequence Diagram

- CallNode1 -> CallNode2: If CallNode2 calls CallNode1 either on the same object or across objects


