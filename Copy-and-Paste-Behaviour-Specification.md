The specification for copy and paste behaviour is the following:

To Copy:
1. A client will click on the "Select" toolbar button in any active UML diagram.
2. A client will drag their mouse over all the current graph components that they would like to copy subject to some restrictions:
-If a single node is selected and copied, that node alone is copied to the Clipboard.
-If a node and an edge are selected and copied, only that node is copied to the Clipboard.
-If multiple nodes are selected and copied, every node is copied to the Clipboard along with all edges connecting them.
3. A client will click the Edit menu choice and then click on the "Copy" choice to copy the currently selected elements to the clipboard (or press CTRL-C).
4. The currently selected elements will remain selected.

To Paste:
1. A client will click on the Edit menu and then click on the "Paste" choice (or press CTRL-V) to paste the current contents of the Clipboard to the currently open window. This is subject to the restrictions:
- All nodes in the Clipboard must be the same type as the currently open diagram.
-All edges in the Clipboard must be the same type as the currently open diagram.
2. If the contents of the Clipboard match the currently open diagram, the contents will be pasted in the top left corner of the screen, with all edges, nodes and their descriptions with the proper property values and locations from when they were copied to the Clipboard.
3. The newly pasted elements will become the newly selected elements of the window and the "Select" toolbar button will become active automatically.