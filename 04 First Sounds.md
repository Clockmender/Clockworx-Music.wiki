## Playing Your First Sounds

![FS-1](./wiki-images/cm-f-1.png)

In the image above you can see two very basic setups in the Node Tree. This first will play a simple Sine Tone. So the first node to consider is the Input Note parameters:

1) Note Name - in this case we have used E4, normally Middle C is C4. If this is set then the frequency value is overlooked and CMN will translate this into a frequency. Alternatively you can set the frequency yourself to say 880Hz (prizes for knowing which note this is).

2) Volume - pretty obvious, try 1 as an initial input, 0 is silence.

3) Length (B) - this length is in **BEATS**, so if you haven't set the parameters... It is NOT in seconds, so please set the duration to however many **beats** you want the sound to play for.

4) Reverse - this will play the sound backwards, not obvious on a Sine tone, but change the Oscillator to Triangle Mode and you will hear a difference.

Connect this node to the Oscillator and set the Oscillator Mode. Setting this to *"Silence"* will produce something you cannot hear, but can be used to space out different sounds for example.

Connect the Audio to the Speaker, or in this case I have connected it to a *Delay* Node. This node requires the Delay timing in BEATS (I probably won't say this again, all timings are in Beats). I have also set the Dry (Unadulterated sound) and Wet (Adulterated sound) to specific values so the system mixes these together in the proportions shown.

The second Node Chain shows a file being played. Again you should set the File Name from the *"File Selector"* Input.

Then set the Start Offset, measured from the start of the file in BEATS (Last time...) and the Length. Optionally set the Reverse Boolean, but don't do this with .mp3 files they sound awful, use FLAC, or other uncompressed formats preferably.

Now you can press the *"Play"* buttons to hear the sounds.

Note! Setting BPM to 60 will mean 1 Beat is 1 second long, 120 BPM makes a Beat 0.5 seconds.

We will progress within this Wiki to using Objects like these:

![FS-1](./wiki-images/cm-f-2.png)

To control all the parameters of this sound file using this node structure here:

![FS-1](./wiki-images/cm-f-3.png)

Here's a little gif showing how to make and play a simple sound:

![FS-1](./wiki-images/cm-f-4.gif)
