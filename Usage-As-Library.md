# Library usage
**The program makes a heavy usage of the ES6 Modules!**

To use the program as a library, simply copy the `spessasynth_lib` folder to your desired destination.

## Minimal setup
The minimal working setup requires 2 classes: [`Synthetizer` class](Synthetizer-Class) and
[`SoundFont2` class](SoundFont2-Class).

The setup is initialized as follows:
```js
const soundFont = new SoundFont2(/* your file byte array goes here */);
const synth = new Synthetizer(/* your audioNode */, soundFont);
```

## Simple MIDI player demo
This demo demonstrates how to quickly set up a synthetizer and a sequencer to play a MIDI file.

The demo uses 4 classes:
[`Synthetizer` class](Synthetizer-Class), [`SoundFont2` class](SoundFont2-Class),
[`MIDI` class](MIDI-Class) and [`Sequencer` class](Sequencer-Class).

#### index.html
```html
<h1>SpessaSynth demo</h1>
<p id="message">Please wait for the soundFont to load.</p>
<input type="file" id="midi_input" accept="audio/mid">
<!-- Remember to add this for sf3 support! -->
<script src='spessasynth_lib/utils/stbvorbis.js'></script>
<!-- note the type="module" -->
<script src="main.js" type="module"></script>
```

#### main.js
What the script does:
1. Imports the necessary variables
2. `fetch`-es the `path/to/your/soundfont.sf2`, then converts it to a `ShiftableByteArray`
3. Parses the read file using `SoundFont2`
4. Initializes an `AudioContext` and a `Synthetizer` instance with the parsed soundfont
5. Adds an `EventListener` for the file input:
   - Parses the MIDI file using `MIDI` class
   - Initializes a `Sequencer` instance and connects it to the `Synthetizer` instance we created earlier
   - Starts the playback via `sequencer.play();`
   

```js
// import the modules
import { MIDI } from "./spessasynth_lib/midi_parser/midi_loader.js";
import { SoundFont2 } from "./spessasynth_lib/soundfont/soundfont_parser.js";
import { Sequencer } from "./spessasynth_lib/sequencer/sequencer.js";
import { Synthetizer } from "./spessasynth_lib/synthetizer/synthetizer.js";
import { ShiftableByteArray } from "./spessasynth_lib/utils/shiftable_array.js";

// load the soundfont
fetch("soundfont.sf2").then(async response => {
   // load the soundfont into a byte array
   let dataArray = new ShiftableByteArray(await response.arrayBuffer());
   document.getElementById("message").innerText = "SoundFont has been loaded!";

   // parse the soundFont
   const soundFont = new SoundFont2(dataArray);
   
   // add an event listener for the file inout
   document.getElementById("midi_input").addEventListener("change", async event => {
      // check if any files are added
      if (!event.target.files[0]) {
         return;
      }
      const file = event.target.files[0];
      const fileByteArray = new ShiftableByteArray(await file.arrayBuffer()); // convert the file to a byte array
      const parsedMidi = new MIDI(fileByteArray);                             // parse the MIDI file
      const context = new AudioContext();                                     // create an audioContext
      // add the worklet
      context.audioWorklet.addModule("./spessasynth_lib/synthetizer/worklet_system/worklet_processor.js").then(() => {
         const synth = new Synthetizer(context.destination, soundFont);          // create the synthetizer
         const seq = new Sequencer([parsedMidi], synth);                         // create the sequencer (it can accept multiple files so we need to pass an array)
         seq.play();                                                             // play the midi
      });
   })
});
```
It's that simple!

## A more advanced demo
The code above is very basic, it only allows to upload a midi file.
We can add more features such as play/pause and time controls to our player without much effort.

Let's add some control buttons:
#### index2.html
```html
<h1>SpessaSynth demo</h1>
<p id="message">Please wait for the soundFont to load.</p>
<input type="file" id="midi_input" multiple accept="audio/mid">
<br><br>
<input type="range" min="0" max="1000" value="0" id="progress">
<br>

<button id="previous">Previous song</button>
<button id="pause">Pause</button>
<button id="next">Next song</button>


<!-- Remember to add this for sf3 support! -->
<script src='spessasynth_lib/utils/stbvorbis.js'></script>
<!-- note the type="module" -->
<script src="advanced.js" type="module"></script>
```

Now we need to add functionality to those buttons:
- Input can now accept more files
- Previous song button
- Pause button
- Next song button
- Song progress slider
#### advanced.js
```js
// import the modules
import { MIDI } from "./spessasynth_lib/midi_parser/midi_loader.js";
import { SoundFont2 } from "./spessasynth_lib/soundfont/soundfont_parser.js";
import { Sequencer } from "./spessasynth_lib/sequencer/sequencer.js";
import { Synthetizer } from "./spessasynth_lib/synthetizer/synthetizer.js";
import { ShiftableByteArray } from "./spessasynth_lib/utils/shiftable_array.js";

// load the soundfont
fetch("soundfont.sf2").then(async response => {
    // load the soundfont into a byte array
    let dataArray = new ShiftableByteArray(await response.arrayBuffer());
    document.getElementById("message").innerText = "SoundFont has been loaded!";

    // parse the soundFont
    const soundFont = new SoundFont2(dataArray);

    // add an event listener for the file inout
    document.getElementById("midi_input").addEventListener("change", async event => {
        // check if any files are added
        if (!event.target.files[0]) {
            return;
        }
        // parse all the files
        const parsedSongs = [];
        for (let file of event.target.files) {
            const array = new ShiftableByteArray(await file.arrayBuffer());
            parsedSongs.push(new MIDI(array));
        };
        // create the context and add audio worklet
        const context = new AudioContext();
        context.audioWorklet.addModule("./spessasynth_lib/synthetizer/worklet_system/worklet_processor.js").then(() => {
          const synth = new Synthetizer(context.destination, soundFont);          // create the synthetizer
          const seq = new Sequencer(parsedSongs, synth);                          // create the sequencer with out parsed midis
          seq.play();                                                             // play the midi
          seq.loop = false;                                                       // the sequencer loops a single song by default

          // make the slider move with the song
          let slider = document.getElementById("progress");
          setInterval(() => {
             // slider ranges from 0 to 1000
             slider.value = (seq.currentTime / seq.duration) * 1000;
          }, 1000);

          // add time adjustment
          slider.onchange = () => {
             // calculate the time
             let targetTime = (slider.value / 1000) * seq.duration;
             seq.currentTime = targetTime; // switch the time (the sequencer adjusts automatically)
          }

          // add button controls
          document.getElementById("previous").onclick = () => {
             seq.previousSong(); // go back by one song
          }
          document.getElementById("pause").onclick = () => {
             if (seq.paused) {
                document.getElementById("pause").innerText = "Pause";
                seq.play(); // resume
             }
             else {
                document.getElementById("pause").innerText = "Resume";
                seq.pause(); // pause

             }
          }
          document.getElementById("next").onclick = () => {
             seq.nextSong(); // go to next song
          }
        });
    });
});
```