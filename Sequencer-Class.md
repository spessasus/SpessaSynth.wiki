# Sequencer Class
This is the module that plays the [parsed MIDI files](MIDI-Class) using the [`Synthetizer` class](Synthetizer-Class).

> [!TIP]
> If you encounter any errors in this documentation, please **open an issue!**

### Importing
```js
import {Sequencer} from "./spessasynth_lib/sequencer/sequencer.js";
```

### Initialization
```js
const sequencer = new Sequencer(parsedMidis, synth);
```
- parsedMidis - an array of the parsed MIDI files to play, instances of the [`MIDI` class](MIDI-Class).
- synth - the synthetizer to use. An instance of the [`Synthetizer` class](Synthetizer-Class).

## Methods
### loadNewSongList
Loads a new song list.
```js
sequencer.loadNewSongList(parsedMidis);
```
- parsedMidis - an array of the parsed MIDI files to play, instances of the [`MIDI` class](MIDI-Class). If only one supplied, the `loop` will be set to false.

### play
Starts playing the sequence. If the sequence was paused, it won't change any controllers, but if it wasn't (ex. the time was changed) then it will go through all the controller changes from the start before playing. **This function does NOT modify the current playback time!**
```js
sequencer.play(resetTime);
```
- resetTime - boolean, if set to `true` then the playback will start from 0. Defaults to `false`;

### pause
Pauses the playback of the sequence.
```js
sequencer.pause();
```

### stop
Stops the playback of the sequence. Currently only used internally by the `pause` function.
```js
sequencer.stop();
```

### nextSong
Plays the next song in the list.
```js
sequencer.nextSong();
```

### previousSong
Plays the previous song in the list.
```js
sequencer.previousSong();
```

### connectMidiOutput
Connects a given MIDI output port and plays the sequence to it.
```js
sequencer.connectMidiOutput(output);
```
- output - a [`MIDIOutput`](https://developer.mozilla.org/en-US/docs/Web/API/Web_MIDI_API) object, the output port to play to.
> [!TIP]
> Pass `undefined` to use SpessaSynth.

### addOnSongChangeEvent
Hooks up a given callback function to the song change event.
```js
sequencer.addOnSongChangeEvent(callback, id);
```
- callback - the function that gets called back, takes a `MIDI` instance (the new song).
- id - `string`, unique identifier for the callback. Can be anything as long as it's unique.

### addOnTimeChangeEvent
Hooks up a given callback function to the time change event.
```js
sequencer.addOnTimeChangeEvent(callback, id);
```
- callback - the function that gets called back, takes a `number` (the new time, in seconds).
- id - `string`, unique identifier for the callback. Can be anything as long as it's unique.

## Properties
### paused
Read-only boolean, indicating that if the sequencer's playback is paused.
```js
if(sequencer.paused)
{
   console.log("Sequencer paused!");
}
else
{
   console.log("Sequencer playing or stopped!");
}
```

### playbackRate
Indicates how fast the song plays (1 is normal, 0.5 is half speed etc.)
```js
sequencer.playbackRate = 0.5; // the playback speed is half the normal speed
```

### loop
Boolean that controls if the sequencer loops.
```js
sequencer.loop = false; // the playback will stop after reaching the end
```

### currentTime
Property used for changing and reading the current playback time.
#### get
Returns the current playback time in seconds.
```js
console.log("The sequences is playing for"+sequencer.currentTime+" seconds.");
```
#### set
Sets the current playback time. Calls `stop` and then `play` internally.
```js
sequencer.currentTime = 0; // go to the start
```

### duration
Length of the track in seconds. Equivalent of `Audio.duration`;
```js
console.log(`The track lasts for ${sequencer.duration} seconds!`);
```

### onTextEvent
A callback function if defined. Will be called on a text event, like lyrics.
```js
sequencer.onTextEvent = (messageData, messageType) => {
    const text = new TextDecoder("utf-8").decode(messageData.buffer);
    console.log("Text event:", text)
}
```
Parameters:
- messageData - `Uint8Array`, the message's data (excluding the statusByte).
- messageType - the [Status byte of the meta message](https://www.recordingblogs.com/wiki/midi-meta-messages)
useful for derermining if the message is lyrics, or something else.