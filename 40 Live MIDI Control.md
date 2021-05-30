## Live! MIDI Control.

Here is a little animation:

![LM-1](./wiki-images/cm-lm-1.gif)

This model is controlled in real time by my Korg nanoKontrol2, two push buttons move the digger forwards and back and another tow rotate the body. Three sliders are used to operate the bucket, including rotating it. Here is the Node Tree:

![SF-1](./wiki-images/cm-lm-2.png)

This page will explain how it is done and how to setup CMN to take live MIDI input.

The first thing to note is that Live! MIDI only runs when the Execution mode is set to Timed. To do this set the CMN Panel in the Clockworx Node Editor like this:

![SF-1](./wiki-images/cm-lm-3.png)

You can see that Timed Execution is running and the time interval is set to *0.1 Beats*. This means the node tree will execute every 0.1 seconds as BPM is set to 60, making one beat = 1 second.

In order to access Live! MIDI we must add a **MIDI Relatime Data** node, this interfaces with the MIDI controller to gather the MIDI data, for ease set the *Packets* to 1 for now, I will explain in time what this means...

This Data can then be fed into one of the two MIDI Handlers, either the **MIDI Event Handler**, or the **MIDI Accumulator"** nodes before you pass any data onto any animation node.

We are using an Armature to animate the model, so an **Object** node is required to access the Armature and a **Filtered Bone** node to access the individual bones to be animated.

The next thing to do then is to add however many **Bone(S) Filtered** nodes you need for the animation and set the *Bone* text box to sufficient characters to single out the bone required. This node returns either a single bone, or a list depending on the search criterion, which works on the principle that the search string is contained in the bone name.

### MIDI Handlers,

There are two nodes here, **MIDI Event Handler** is for use with a *Slider*, or *Rotary* control and will return the current value of the control. These in MIDI terms range from 0-127 and are converted to values between 0 and 1. This node can also be used for MIDI keys, hence the *Velocity* input, this is ignored for controls.

The other, **MIDI Accumulator** is used for MIDI switches, or buttons and will accumulate values the more you press, or hold the button down. These are used on the forward motion of the digger and body rotation. This node requires you to set the index number of the control on your MIDI device, so for example I used 59 to increase the stored value and 58 to decrease it. This node also has a button to *Reset* the stored value back to 0.

### MIDI Object Animate Node,

![SF-1](./wiki-images/cm-lm-4.png)

This node is used to send an object to a precise location based upon input from a slider, or rotary control. The procedure to set this up is as follows:

1) Set *Animate* to which transform you require from the pull-down selector.

2) Set *MIDI* to which type of control you are using (Control, or Keyboard key).

3) Set the *Limits* Vector to the maximum movement that a MIDI value of *127* will move the object from its rest position. So in this case the object can move from *0 to -5.5* in X, *0 to 7* in Y and nothing in Z, this effectively locks the Z axis.

4) Set the *Controls* Vector to which control affects which axis of the object, *-1* means no controller set.

5) Connect the MIDI Data and either *Bone*, or *Object* inputs. If you are sending a bone to be animated, check the *Bone* checkbox. You can pass the MIDI data through this node to another one, as is shown in the NodeTree layout. You might need to affect more than one bone, or more than one transform type. Rotation limits on this node are in *Degrees*.

### MIDI Float Object Animate Node,

![SF-1](./wiki-images/cm-lm-5.png)

This node is used in conjunction with the **MIDI Accumulator** node. The procedure is as follows:

1) Set *Animate* to which transform you require from the pull-down selector.

2) Set *MIDI* to which type of control you are using (Control, or Keyboard key).

3) Set the *Multiplier* Vector to the values that you want any single press of the control button to affect the transform of the object. In the NodeTree you can see the value for X axis for the **Root** bone is 0.02, so each time you press the MIDI control button, the Root bone will move 0.02m along the X axis. The other axes are set to *0*, so the bone will not move in these axes.

4) Set the *Controls* Vector to which control affects which axis of the object, *-1* means no controller set.

5) Connect the MIDI Data and either *Bone*, or *Object* inputs. If you are sending a bone to be animated, check the *Bone* checkbox. You can pass the MIDI data through this node to another one, as is shown in the NodeTree layout. You might need to affect more than one bone, or more than one transform type. Rotation limits on this node are in *Degrees*.
