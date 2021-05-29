## Speakers.

In order to hear any sounds from the system you will need to add a **Speaker** node of some description, these are the choices:

![SPK-1](./wiki-images/cm-s-1.png)

In order to activate the Play Audio option you will first need to connect a Sound output from another node.

## Manual Speaker,

This node requires a connected sound and it designed to run mainly in "Test" mode, i.e. not when an animation is being run. Simply connect a sound and press the **Play** button.

## Automatic Speaker,

This node requires a connected sound and it designed to run only in one of the two Automatic Execution Modes. So, for example, if you have Frame Change Exec active, the sound will play if you advance the Timeline one frame.

You are required to set, or feed the "Play" Boolean at the bottom with *True*, or the sound will not play.

## Play/Write Speaker,

This node requires a connected sound and it designed to run mainly in "Test" mode, i.e. not when an animation is being run. You should connect a sound then decide how you want the node to behave. This node will; simply Play the sound, with a Stop option, Record the sound to a sound file in FLAC format at the *Sample Rate* you have set in CMN Setup parameters, optionally add the sound to the VSE. The procedure is below:

1) Use the file selector box to chose where you want the sound recorded and enter a file name in the standard Blender file dialogue and accept it.

2) Press **Write Audio** Button.

This just writes the sound to the sound file chosen. Or, do this after step 1,

2) Click the **Add to VSE** checkbox to add the file to the VSE.

3) Enter a Name for the Sound file in the VSE, e.g. "Part of Stairway to Heaven".

4) Set the **Offset** value, this will be in Beats, so if you want to offset it 1 beat, enter 1, bear in mind that if you have set Note Denominator to 16, it will offset it 16 frames as each frame represents one Note Denominator. If you have set BPM to 60, this makes one frame 1/16th second.

5) Select the chosen VSE **Channel Number**, e.g. 4 for VSE channel 4.

6) Press **Write Audio** Button.

An example of a sound written to a file and added to VSE:

![SPK-1](./wiki-images/cm-s-2.png)

## Object Speaker,

This node requires a connected sound and it designed to run only in one of the two Automatic Execution Modes. It also requires an Object to trigger playing the sound. The procedure is as follows:

1) Set the Control Object, you can use the little icon to the side to select the active object.

2) Set the Animation Mode from the pull-down selector, Location, Rotation, or Scale.

3) Set the Animation Axis using the pull-down selector, one of the Global Axes.

4) Set the Operation Axis using the pull-down selector, to whether you want the animation to be activated as the object approaches, or deviates from the **Trigger** value.

5) Set the *Trigger Value*.

The system will play the sound for example, if you have set the objet to Location X axis, Approaching, trigger value 3.0, when the object is moving towards and very close to the trigger value of 3. *Deviates From* means the object is moving away from the trigger value. The system looks at where an object is in time to determine whether it is moving towards, or away from the trigger value. So, if the value is 2.95 on frame 56 and 2.99 on frame 57  and 3.02 on frame 58, the sound will be triggered on frame 57 for *Approaching* setting and frame 58 for *Deviating From* setting.
