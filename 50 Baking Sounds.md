## Baking Sounds.

CMN can take both sound and MIDI files and bake the data to controls that can be used in animations.

Sound files can be in any format, but MIDI files must be in *.csv* file format (More on Baking MIDI on a separate page). Previous pages have described where you can get a converter to make .csv files from raw MIDI files. We will deal with **Sound** files first:

The following node structure is required in order to bake sound data:

![Bake-1](./wiki-images/cm-bs-1.png)

This shows two principle nodes, along with a **Display Info** node used to obtain the parameters used in the bake process:

![Bake-1](./wiki-images/cm-bs-2.png)

The first node required is a **Collection** node, which determines where the controls will be stored in your blend file, simply select an existing collection to house these controls.

The next is the **Sound Bake** node, this should be setup and executed as follows:

1) Set the number of divisions the sound file will be broken down into. In this system you do not set the individual breaks yourself, but rely on the system to use "Harmonic Breaks", i.e. they are split according to the principles of harmonic frequencies, not equally spaced divisions.

2) Select your sound file from the *File Selector* dialogue.

3) Set the *Maximum* and *Minimum* frequencies you require, all sound outside of these frequencies will be ignored - TIP; stay within audible range for the human ear...

4) Set the *Attack*, *Release* and *Threshold* settings, if you are unsure of what these do, take the defaults, or study the subject related to sounds.

5) The next three checkboxes relate to the sort of wave pattern you wish to achieve; Again study the subject in more detail, but a default setting of *False* for all is a good starting point. There is information in the Blender Docs that might help you:

https://docs.blender.org/manual/en/latest/editors/graph_editor/fcurves/editing.html#bake-sound-to-f-curves

If you use *Square Waves* you will need to set the threshold at which the wave form is squared.

6) Set the *Control Key Number*, this is used to differentiate multiple sets of controls, in that the number is used as a suffix on the created Empty objects. An example below:

![Bake-1](./wiki-images/cm-bs-4.png)

7) Press the *Create Sound Bake Controls in 3D View* button to process the data and create the controls.

Below is a small animation of the control in action:

![Bake-1](./wiki-images/cm-bs-3.gif)

Optionally you may also add the sound file to the VSE, just set the VSE *Channel Number* and press the *Load Sound File to VSE* button.

Unless you state otherwise in CNM setup, it is assumed that the bake and location of the files in the VSE will start at Frame 1.

These Controls can be used to drive the animation of objects, using other CMN Nodes, an example of such an animation can be found here:

https://vimeo.com/410088275

**Sound Bake Controls** have been used to animate objects, including a *Curve* object through the use of *Hook Modifiers* and other CMN nodes change the materials.
