# SoundFont2 Class
This is the module responsible for parsing a SoundFont2 (`.sf2`) file.

### Importing
```js
import {SoundFont2} from "./src/js/soundfont/soundfont_parser.js";
```

### Initialization
```js
const soundFont = new SoundFont2(dataArray);
```
- dataArray - an instance of `ShiftableByteArray` representing the binary file data.

## Methods
### getPreset
Returns the matching [`Preset` class](SoundFont2/Preset-Class) instance.
```js
const preset = soundFont.getPreset(bankNr, presetNr);
```
- bankNr - midi bank number. Usually set with `Bank Select` controller.
- presetNr - midi program number. Usually set with `Program Change` message.