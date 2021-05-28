### Using Objects to Control Node Inputs.

![OBJECT-1](./wiki-images/cm-o-1.png)

In the image above, an Object has been used to control the volume of the played file.

Any object can be used as a Control for any Input Socket on any Node. The Objects, Location, Rotation and Scale can be used as an input in any of the three Global Axes.

The procedure to achieve this is as follows:

1) Add an Object Node, set the object using either the type-in box of "Dropper" icon.

2) Connect this to an Object Data Node, chose which type of Transform you need from the-pull down selector and which Axis you are to use from it's pull-down selector.

This Node will output a *Float* value and can be connected to any Float Input Socket of another node.

In the image above, this has been fed into a Maths Node and in this case we are dividing the rotational value (these are in Radians) by 5, meaning that somewhere near a full circle of rotation will produce a value of approximately 1. You will note that the Maths node can take either *Float* or *Integer* as inputs and always outputs a *Float*.

A Display Info Node has also been added so you can see what value is being sent from the Maths Node. This node allows output to the screen, by pressing the **Display Info** button, optionally, if you run Blender from a terminal, it will print the value in the terminal. If you are running in either of the Automatic Execute modes, the value is updated in the node at every execution.

Note, there are also a series of Input Nodes to feed values into Input Sockets of any nodes, should you prefer this method.

![OBJECT-2](./wiki-images/cm-o-2.png)

Note, It should be obvious... but you can Keyframe the Transforms of a Control Object should you require changes to take place linked to the Timeline. I have not yet found a way to store keyframed changes on the Nodes themselves, this may happen in the future.

Note, You will also notice a "Bone(s): Filtered" Input Node, you can also use Bones in an Armature to affect the NodeTree, an example below:

![OBJECT-3](./wiki-images/cm-o-3.png)

Be aware that if the **Bone(s): Filtered** Node outputs more than one bone, the first one in the list will be used.
