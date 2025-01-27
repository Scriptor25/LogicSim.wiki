Every time you start the logic sim, you are greeted with an empty workspace, two input and one output pin, and also a
list of all the blueprints in the project.

To add a node, right-click the workspace area. Now you should see a context menu. Here you can either paste the contents
from the clipboard, create a new node or clear the workspace area. **WARNING**: clearing the editor area also deletes
all input and output attributes, as well as all nodes and links in the current workspace. By this time there is no going
back after that, but `undo` and `redo` operations are on my TODO list. When selecting the add-node option, you'll get a
list of all nodes you can add, so all your inputs, outputs and blueprints. Once selected the new node gets placed at
your cursor.

When right-clicking a node, you get a different context menu: `Copy`, `Cut`, and `Duplicate` are very self-explanatory,
and operate on all currently selected nodes. `Replace` lets you replace the selected node with another attribute or
blueprint. `Delete` deletes all selected nodes and links, but you can select if either only links or also nodes should
be deleted. All links from and to a deleted node are also removed.

The only context option for links is `Delete`. Simple enough.

You can drag across the screen while holding the left button to select multiple nodes and links at once. When clicking
and holding the left mouse button you can drag nodes and links around the workspace.

Another way to create new nodes is to drag a link from an already existing node out into the editor area. You now get a
similar context menu to the one when creating a new node. The only difference is, you only get to create new nodes that
can be directly connected to the one you draw the link from. Once selected the link snaps to the first input/output of
the newly created node, depending on if the source pin was an input or output.

To rename or delete an input or output pin, simply select it in the attributes window, opening a context menu where you
can select what you want to do with it. Same goes with the blueprints. For those, you can also change the color, by
either using the number input fields for directly inputting the values, use them as a slider or select the colored
square to bring up a color selector wheel.

Once you are happy with what you've made, you can press create blueprint in the blueprint window. The logic all gets
compiled and packed up into a blueprint and now shows up in the listing.

There are keyboard shortcuts for some of the actions:

| action              | shortcut |
|---------------------|----------|
| copy selection      | ctrl+c   |
| cut selection       | ctrl+x   |
| paste clipboard     | ctrl+v   |
| duplicate selection | ctrl+d   |
| delete selection    | del      |
| save project        | ctrl+s   |

In some future version all actions will have a keyboard shortcut, and also will be customizable by the user.
