# SoundFont2 Class
This is the module responsible for parsing a SoundFont2 (`.sf2`) file.

> [!TIP]
> If you encounter any errors in this documentation, please **open an issue!**

[SoundFont2 Specification](http://www.synthfont.com/sfspec24.pdf)

### Importing
```js
import {SoundFont2} from "./spessasynth_lib/soundfont/soundfont_parser.js";
```

### Initialization
```js
const soundFont = new SoundFont2(arrayBuffer);
```
- dataArray - an `arrayBuffer` representing the binary file data.

## Methods
### getPreset
Returns the matching [`Preset` class](SoundFont2-Preset-Class) instance.
```js
const preset = soundFont.getPreset(bankNr, presetNr);
```
- bankNr - midi bank number. Usually set with `Bank Select` controller.
- presetNr - midi program number. Usually set with `Program Change` message.

If the matching preset has not been found, the first preset will be returned.

### getPresetByName
Returns the matching [`Preset` class](SoundFont2-Preset-Class) instance.
```js
const preset = soundFont.getPresetByName(presetName);
```
- presetName - the preset's name as string. If not found, the first preset will be returned.

### mergeSoundfonts
Merges down soundfonts, adding (**not replacing!**) presets on top of the previous ones, returning a new soundfont.
```js
SoundFont2.mergeSoundfonts(soundfont1, soundfont2, soundfont3, /* more here...*/)
```
 - soundfonts - `SoundFont2` instances, unlimited amount. The first gets used as a base and the rest are added on top of it.

The return value is a new `SoundFont2`.

## Properties
### presets
An array of all the [presets](SoundFont2-Preset-Class) in the soundfont, ordered by bank and preset number.
```js
console.log(soundFont.presets);
```

### soundFontInfo
Represents the soundFont2's `INFO` chunk data.
The data is stored as an object like this:
```js
const infoData = {
    chunk: /* the chunk's 4 letter code, e.g. */ "INAM",
    infoText: /* the chunk's data as text, e.g. */ "My cool soundFont"
}
```
Check out [this cool website](https://mrtenz.github.io/soundfont2/getting-started/soundfont2-structure.html#info-chunk) for more info.