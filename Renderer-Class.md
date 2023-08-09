# Renderer Class
This is the module that is resposible for drawing the waveforms and the notes.

### Importing
```js
import {Renderer} from "./website/ui/renderer.js";
```

### Initialization
```js
const renderer = new Renderer(channelColors, synth, canvas)
```
- channelColors - an array of 16 strings with css colors for each channel.
- synth - an instance of [Synthetizer](Synthetizer-Class) class. Used for rendering its waveforms.
- canvas - an HTMLCanvasElement. The canvas to render to.

## Methods
### startNoteFall
Makes a note with infinite length start falling from the top.
```js
renderer.startNoteFall(midiNote, channel, timeOffsetMs);
```
- midiNote - the note to play. Ranges from 0 to 127.
- channel - the midi channel. Determines the note's color. Ranges from 0 to 15.
- timeOffsetMs - in miliseconds, how late should the note start. 
How low the note starts is determined by the `noteFallingTimeMs` and `noteAfterTriggerTimeMs` properties summed. 
For example, if falling time + after time is 1000ms (one second) and the offset is 500ms (half a second), 
then the note will instantly fill half of the screen and start falling from there.

### stopNoteFall
Makes all matching notes stop falling from the top.
```js
renderer.stopNoteFall(midiNote, channel, timeOffsetMs);
```
- midiNote - the note to stop. Ranges from 0 to 127.
- channel - the midi channel. Used for detecting notes to stop. Ranges from 0 to 15.
- timeOffsetMs - in miliseconds, how late should the note get cut off. 
How low the note gets cut off is determined by the `noteFallingTimeMs` and `noteAfterTriggerTimeMs` properties summed. 
For example, if falling time + after time is 1000ms (one second) and the offset is 500ms (half a second), 
then the note will get cut off in the middle of the screen and it's "tail" will start falling from there.

### clearNotes
Clears all notes instantly.
```js
renderer.clearNotes(); // boom, notes are gone >:)
```

### pause
Pauses all the notes. **Doesn't affect the waveforms.**
```js
renderer.pause(); // freeze!
```

### resume
Resumes the notes' fall. **Doesn't affect the waveforms.**
```js
renderer.resume(); // go, my notes!
```

### render
Renders a single frame. Usually only internal
```js
renderer.render(auto);
```
- auto - if set to false, the renderer won't clear the canvas or requestAnimationFrame. 
Useful for integrating into other drawing scripts. Defaults to `true`

## Properties
### noteFallingTimeMs
In miliseconds, how long should the note take to fall from the top to the trigger area.
Sum with `noteAfterTriggerTimeMs` to get the full falling time. Defaults to 1000ms.
```js
renderer.noteFallingTimeMs = 1000; // notes will take one second to fall.
```

### noteAfterTriggerTimeMs
In miliseconds, how long should the note fall after being triggered. For example, if timeMs is 1000ms and afterTriggerTimeMs is 1000ms,
the total falling time will be 2000ms and the notes will be triggered (IE. lit up) in the middle.
Sum with `noteFallingTimeMs` to get the full falling time. 
Defaults to 0ms.