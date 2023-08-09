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
<!-- note the type="module" -->
<script src="main.js" type="module"></script>
```

#### main.js
What the script does:
1. Imports the necessary variables
2. `fetch`-es the `path/to/your/soundfont.sf2`, then reads it using [ReadableStream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream)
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
import {ShiftableByteArray} from "./spessasynth_lib/utils/shiftable_array.js";

// load the soundfont
fetch("path/to/your/soundfont.sf2").then(async response => {
    // the soundFont files are large, so we need to use readableStreams

    // get the file size
    let size = response.headers.get("content-length");

    // get the reader
    let reader = await (await response.body).getReader();

    // indicates if the readableStream has ended
    let done = false;

    // initialize a new ShitabeByteArray(Uint8Array) of the size
    let dataArray = new ShiftableByteArray(parseInt(size));

    // index of the byte
    let offset = 0;
    do {
        // read a fragment
        let readData = await reader.read();

        // if the stream is still open
        if (readData.value) {
            // put the read data into the array and move the offset
            dataArray.set(readData.value, offset);
            offset += readData.value.length;
        }
        // repeat until the stream has ended
        done = readData.done;
    }while (!done);

    console.log("The soundfont has been loaded!");
    document.getElementById("message").innerText = "SoundFont has been loaded!";

    // parse the soundFont
    const soundFont = new SoundFont2(dataArray);

    // add an event listener
    document.getElementById("midi_input").addEventListener("change", async event => {
        // check if any files are added
        if(!event.target.files[0])
        {
            return;
        }
        const file = event.target.files[0];

        // convert the file to a byte array
        const fileByteArray = new ShiftableByteArray(await file.arrayBuffer());

        // parse the MIDI file
        const parsedMidi = new MIDI(fileByteArray);

        // create an audioContext
        const context = new AudioContext();

        // create the synthetizer
        const synth = new Synthetizer(context.destination, soundFont);

        // create the sequencer
        const seq = new Sequencer(parsedMidi, synth);

        // play
        seq.play();
    })
});
```
you can also use `File` to pass the soundFont to the library, as long as you convert it to `ShiftableByteArray`.