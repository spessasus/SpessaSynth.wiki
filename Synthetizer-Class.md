## Synthetizer Class
This is the main module that generates the sound.
### Initialization
```js
const synth = new Synthetizer(tagetNode, soundFont);
```
- targetNode - the AudioNode the synth should play to. Usually AudioContext.destination.
- soundFont - the parsed soundfont, a `SoundFont2` instance.

## Usage
### NoteOn
Plays the given note
```js
synth.NoteOn(channel, midiNote, velocity, enableDebugging);
```
- channel - the MIDI channel to use. Ranges from 0 to 15.
- midiNote - the note to play. Ranges from 0 to 127.
- velocity - controls how loud the note is. 127 is normal loudness and 1 is the quietest. Note that velocity of 0 has the same effect as using `NoteOff`. Ranges from 0 to 127.
- enableDebugging - boolean, used only for debugging. When `true`, the console will print out tables of the soundfont generator data used to play the note.

### NoteOff
Stops the given note
```js
synth.NoteOff(channel, midiNote);
```
- channel - the MIDI channel to use. Ranges from 0 to 15.
- midiNote - the note to play. Ranges from 0 to 127.

**Note that when `highPerformanceMode` is set to true, the note will always have a release time of 50ms.**
