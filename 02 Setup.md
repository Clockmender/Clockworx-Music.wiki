## Setup Clockworx Music Project
## Render an Animation

Unless you are doing a very simple "Test & Play" project it is vitally important to set the parameters under which Clockworx Music will operate. These parameters determine whether your sounds will play correctly, be in the right place and make any sense at all.

So, go the the CMN menu in the *Clockworx Music Editor*:

![Install-1](./wiki-images/cm-i-3.png)

You must set the Beats Per Minute for your song, if in doubt, just set this to 60 This value determines the Frames Per Second rate for your project, making one frame pass every so many seconds in line with your required timings.

You should also set the Time Signature, again if in doubt set it to *Time Sig N = 4* and *Time Sig D = 4* this will give you 4 quarter beats per bar.

You should set the Samples setting to the rate you wis to work to in your project. Sounds of different sample rates cannot be mixed, so it is a good idea to have them at a constant rate in the project. Looking at the Meta Data for a sounds file will reveal its Sample Bitrate. If in doubt, use *44100*, CMN will do its best to resample files if you don't work to a standard.

You should set the Note Denominator, this is the smallest sub-division of a beat that you intend to use, so for example you can set this to *16*, making your smallest resolution note 1/16th of a Beat. This is more important when animating MIDI files, but should still be set...

Finally, click the "Set Blend File Parameters" button and note if any of your Blender settings have changed. The one thing you will notice is this:

![Install-1](./wiki-images/cm-i-4.png)

The Frames Per Second is now 16 and the Base is 100. In order to accommodate any practical BPM setting it is necessary to use a Base of 100, so for example the FPS can be 17.65.

Now you may create a new Node Tree and start playing. Might be a good idea to Save the project before doing anything else...

## Setting Clockworx Music Nodes in a Project:

Here is a quick demo of setting the CMN Parameters for your project:

![Install-1](./wiki-images/cm-i-5.gif)

## Rendering Animations.

There is an issue with getting BLender's Render Engine to work with Handlers, the problem being that the Handlers are activated when you run the animation in the 3D Viewport, but NOT when you render the animation. I do not know why, or how to overcome this issue, so have made a **Render** Node:

![Install-1](./wiki-images/cm-i-6.png)

This node is easy to setup, procedure as below:

1) Set the *Start* and *End* Frame numbers to the range you want to render.

2) Set the *Render Directory* to the Folder where you want the frame images to be stored, uses standard Blender File Chooser.

3) Press *Render Animation* button, each frame will be rendered as a .png file in the directory. These can be loaded *en masse* into VSE to make a video.
