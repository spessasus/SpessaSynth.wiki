# Web MIDI Link
This simple module adds [Web MIDI Link](https://www.g200kg.com/en/docs/webmidilink/) support to the `Synthetizer` instance.

## Importing
```js
// normal install
import { WebMIDILinkHandler } from "./spessasynth_lib/external_midi/web_midi_link.js";
// npm package
import { WebMIDILinkHandler } from "spessasynth_lib";
```

> [!TIP]
> Using the npm package? Make sure you've read [this](Npm-Size-Reduction)

## Initialization
```js
new WebMIDILinkHandler(synth);
```
- synth - a `Synthetizer` instance to connect the link to.