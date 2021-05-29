## Live! MIDI Control.

Here is a little animation:

![LM-1](./wiki-images/cm-lm-1.gif)

This model is controlled in real time by my Korg nanoKontrol2, two push buttons move the digger forwards and back and another tow rotate the body. Three sliders are used to operate the bucket, including rotating it. Here is the Node Tree:

![SF-1](./wiki-images/cm-lm-2.png)

This page will explain how it is done and how to setup CMN to take live MIDI input.

The first thing to note is that Live! MIDI only runs when the Execution mode is set to Timed. To do this set the CMN Panel in the Clockworx Node Editor like this:

![SF-1](./wiki-images/cm-lm-3.png)

YOu can see that Timed Excution is running and the time interval is set to 0.1 Beats. This means the node tree will execute every 0.1 as BPM is set to 60, making one beat = 1 second.

*Not finsished yet... :-)*
