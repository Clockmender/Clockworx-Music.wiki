## Sound Files.

There is a specific node to play sound files from songs held on your computer, here is a simple setup including a Delay Node to add a little echo:

![SF-1](./wiki-images/cm-sf-1.png)

The sound file node requires you to select a song from your computer system, the procedure is as follows:

1) Add Sound File Node.

2) Use the File Selector to pick a song from your file system.

3) Set the volume.

4) Set the Start Offset (0 for no offset).

5) Set the Length you want to play for, lengths greater than the length of the song are truncated to actual song length.

6) Connect to a Filter chain, or direct to a speaker node.

Using the **Sound Info (Exec)" Node will give you the songs details as below:"

![SF-1](./wiki-images/cm-sf-2.gif)

In the example above I have added a **Delay** Node. This requires that you et the delay in beats of course... then set the mix between the Dry sound (no filter applied) and the Wet sound. In this case I set the Dry to 1 and Wet to 0.4, so the "echo" is at a lower volume. There is a specific Echo node in CMN, but this is just a simple way to achieve one echo.

Here is a quick demo of that procedure:

![SF-1](./wiki-images/cm-sf-2.png)

Note! The Sound Info node only works in one of the Automatic Execution Modes and there will be much more detail about the Filters later on.
