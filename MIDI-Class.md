# MIDI Class
This is the module responsible for parsing MIDI files into objects readable by [`Sequencer` class](Sequencer-Class).

### Importing
```js
import {MIDI} from "./src/js/midi_parser/midi_loader.js";
```

### Initialization
```js
const parsedMIDI = new MIDI(fileByteArray);
```
- fileByteArray - a [`ShiftableByteArray`](Shiftable-Byte-Array-Class) instance of the midi file. Achievable with:
```js
const midiFile = /* a File object of our MIDI file, for example from a file input. */
midiFile.arraybuffer().then(b => {
   parsedMIDI = new MIDI(new ShiftableByteArray(b));
});
```

## Properties
### tracksAmount
The amount of tracks in the file.
```js
console.log(`this file has ${parsedMIDI.tracksAmount}`);
```

### timeDivision
The time division of the midi file. Used by the [`Sequencer` class](Sequencer-Class)
```js
console.log(`this sequence's time division is ${parsedMIDI.timeDivision}`);
```

### midiName
The sequence's name. The first track's `Track Name`'s event text.
```js
console.log(`This sequence is named "${parsedMIDI.midiName}"`);
```

### tempoChanges
Ordered from last to first, all the tempo changes in the file. Will always contain at least 1 tempo (the default 120BPM).
```js
[
   {
       tempo: /* tempo in BPM */,
       ticks: /* absolute amount of MIDI Ticks from the start */
   },

   /*...*/

   {
       tempo: 120,
       ticks: 0
   }
];
```

### tracks
The actual MIDI sequence data. Go [here](#how-the-file-is-stored) to learn more.

## How the file is stored
The file is stored as an array of tracks, accesible via `parsedMIDI.tracks`.
Each track is an array of events. 
Each event is a `MidiMessage` class, which is defined as follows;
```js
class MidiMessage
{
    constructor(ticks, byte, data) {
        this.ticks = ticks;
        this.messageStatusByte = byte;
        this.messageData = data;
    }
}
```
- ticks - absolute amount of MIDI Ticks from the start of the track.
- messageStatusByte - the status byte of the message as a number from 0 to 255. [Learn more here](https://www.recordingblogs.com/wiki/status-byte-of-a-midi-message) [and here](https://www.recordingblogs.com/wiki/midi-meta-messages). **Note that for Meta Events, the status byte is the SECOND status byte, not the 0xFF!**
- messageData - a [`ShiftableByteArray`](Shiftable-Byte-Array-Class) instance of the event's data.