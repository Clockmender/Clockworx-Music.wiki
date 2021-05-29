### Oscillators.

Oscillators are used to generate basic sounds, or sound patterns to be fed into filters for further processing.

![OSC-1](./wiki-images/cm-t-1.png)

All the Oscillators need to be fed with note data. There are a number of ways to do this, including sending data from a correctly formatted series of note objects. the simplest method however, is to use a **Note Data (Raw)** node.

This node requires a number of inputs to be set:

1) Note Name, this is in the form of the letter and octave offset within the MIDI note structure, so examples of this might be C4 (middle C), E3, etc. it does not matter whether you use capital or lower case letters, the node will work it out. If you enter an invalid choice, you will get an error.

2) Alternatively, you can enter a frequency in the appropriate input, if you want the system to use your frequency you must make sure Note Name is left blank as this takes precedence.

3) Note Volume, it is a good idea to start with a value of 1, 0 means *no sound* and you won't hear anything...

4) Note Length, this value is in **BEATS**, or fractions thereof you may enter things like 1/16 and the system will work that out for you. This requires that you have setup the project BPM setting, etc.

5) Note Reverse, whether you want the sound to be played backwards, this makes no difference with a Sine tone by the way, as they are exactly the same either way.

Note! Note data is sent in this form as a Python dictionary:

*{'note_name': 'c3', 'note_freq': 0.0, 'note_vol': 1.0, 'note_dur': 3.0, 'note_rev': False}*

So you could, if you are feeling brave, enter the data like this into the oscillator's input socket.

### Tone Oscillator.

The **Tone Oscillator** must be fed with note data from one of the two note data nodes.

You should then set the Wave Form, from the pull-down selector. Silence means exactly that, but these can be used to separate other sounds when joining them together to make a larger sound.

### Arpeggio Oscillator.

The **Arpeggio Oscillator** must be fed with note data from one of the two note data nodes.

You should then set the Wave Form, from the pull-down selector. Next set the number of notes required from 3 to 9, the oscillator will then produce a rising and falling arpeggio sequence.

### Chord Oscillator.

The **Chord Oscillator** must be fed with note data from one of the two note data nodes.

You should then set the Wave Form, from the pull-down selector. Next set the number of notes required from 3 to 5, the oscillator will then produce a chord made from a series of notes played simultaneously. For now only major chords are produced. More complex chords can be achieved by making each individual note and feeding them into a mixer node.

### FM Synthesiser.

The **FM Synthesiser** must be fed with note data from one of the two note data nodes. It produces a note modulated by a series of complimentary frequency based notes at set volumes and delay offsets.

The basic note waveform should be set along with the waveforms for each of up to 4 frequency modulators. Then for each modulator a volume and delay setting should be set and finally whether you want a higher or lower frequency modulator, check **Up** checkboxes for higher frequency modulation, or leave unchecked for lower frequency modulation.

All of the Oscillators need to send their sound to some form of speaker, via filters, etc. along the way as you require.
