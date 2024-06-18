# Sequencer Class
This is the module that plays the [parsed MIDI files](MIDI-Class) using the [`Synthetizer` class](Synthetizer-Class).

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
### connectRenderer
Connects an instance of the [`Renderer` class](Renderer-Class) to the sequencer for visualization of the played sequence.
```js
sequencer.connectRenderer(renderer);
```
- renderer - an instance of the [`Renderer` class](Renderer-Class) to connect the sequencer to.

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
seq.onTextEvent = (messageData, messageType) => {
    const text = new TextDecoder("utf-8").decode(messageData.buffer);
    console.log("Text event:", text)
}
```
Parameters:
- messageData - `Uint8Array`, the message's data (excluding the statusByte).
- messageType - the [Status byte of the meta message](https://www.recordingblogs.com/wiki/midi-meta-messages)
useful for derermining if the message is lyrics, or something else.