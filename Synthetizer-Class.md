## Synthetizer Class
This is the main module that generates the sound.
### Initialization
```js
const synth = new Synthetizer(tagetNode, soundFont);
```
- targetNode - the AudioNode the synth should play to. Usually AudioContext.destination.
- soundFont - the parsed soundfont, a `SoundFont2` instance.

## Usage
### noteOn
Plays the given note.
```js
synth.noteOn(channel, midiNote, velocity, enableDebugging);
```
- channel - the MIDI channel to use. Ranges from 0 to 15.
- midiNote - the note to play. Ranges from 0 to 127.
- velocity - controls how loud the note is. 127 is normal loudness and 1 is the quietest. Note that velocity of 0 has the same effect as using `noteOff`. Ranges from 0 to 127.
- enableDebugging - boolean, used only for debugging. When `true`, the console will print out tables of the soundfont generator data used to play the note.

### noteOff
Stops the given note.
```js
synth.noteOff(channel, midiNote);
```
- channel - the MIDI channel to use. Ranges from 0 to 15.
- midiNote - the note to play. Ranges from 0 to 127.

**Note that when `highPerformanceMode` is set to true, the note will always have a release time of 50ms.**

### stopAll
Stops all notes. Equivalent of MIDI "panic".
```js
synth.stopAll();
```

### programChange
Changes the preset for the given channel.
```js
synth.programChange(channel, programNumber);
```
- channel - the MIDI channel to change. Ranges from 0 to 15.
- programNumber - the MIDI program number to use. Ranges from 0 to 127. To use other banks, go to controllerChange.

### pitchWheel
Changes the channel's pitch, including the currently playing notes.
```js
synth.pitchWheel(channel, MSB, LSB);
```
- channel - the MIDI channel to use. Ranges from 0 to 15.
- MSB and LSB. 7-bit numbers that form a 14-bit pitch bend value. [I highly recommend this article for more info.](https://www.recordingblogs.com/wiki/midi-pitch-wheel-message)

### systemExclusive
Handles a MIDI System Exclusive message.
```js
synth.systemExclusive(messageData);
```
- message data - Uint8Array, the message byte data **Excluding the 0xF0 byte!**

Currently only supports Roland GS Use channel for drums message.

### onNoteOn
This is an assignable function that is fired when the synth receives a noteOn message. (Currently used by the MIDI keyboard)
```js
synth.onNoteOn = (midiNote, channel, velocity, volume, expression) => {
   console.log(`Received a Note on! ch: ${channel}, v: ${velocity}, vol: ${volume}, exp: ${expression}`);
} // example usage
```
- midiNote - the MIDI note that was played. Ranges from 0 to 127.
- channel - the MIDI channel that the note was played on. Ranges from 0 to 15.
- velocity - the note's velocity. Ranges form 0 to 127.
- volume - the channel's volume. Ranges from 0 to 1 (float).
- expression - the channel's expression. Ranges from 0 to 1 (float).
