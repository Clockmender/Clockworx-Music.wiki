### Execution Modes

Clockworx Music Nodes (CMN) Executes in three ways:

![Execute-1](./wiki-images/cm-e-1.png)

1) Manual Execution:

In this mode we would use a *"Manual Speaker"*, or *"Play/Write Speaker"*

Both of these need to have a Sound connected to the Sound Input Socket and once in place, the *"Play Sound"* button will be active. Pressing this will play the connected sound.

2) Frame Change Execution:

For this you will need an *"Automatic Speaker"* with a Sound connected to the Sound Input Socket and the *"Play"* Boolean set to True (Ticked)

Now you will need to Start the Execute Function:

![Execute-1](./wiki-images/cm-e-2.png)

Once pressed it will grey out and *"Stop Execution"* becomes active, press this to stop frame based execution. Now the sound will play every time you change the frame in the Timeline.

3) Time Based Execution:

This will cause the system to execute the Node Tree at whatever time value you enter. The last two execution modes are NOT compatible, use one or the other. This mode is aimed at Live! MIDI based animations. If you set this to a very small value, you may well end up frying your CPU...

![Execute-1](./wiki-images/cm-e-3.png)

Again, these buttons are greyed out depending whether the system is running, or idle.

If all else fails and your sounds simply won't go quiet, just press the *"Stop All Audio"* button:

![Execute-1](./wiki-images/cm-e-4.png)

And make sure both execution modes are stopped. This will restore peace and quiet to your world.
