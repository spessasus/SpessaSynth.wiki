# SoundFont2 Class
This is the module responsible for parsing a SoundFont2 (`.sf2`) file or writing it.

> [!TIP]
> If you encounter any errors in this documentation, please **open an issue!**

[SoundFont2 Specification](http://www.synthfont.com/sfspec24.pdf)

### Importing
```js
import {SoundFont2} from "./spessasynth_lib/soundfont/soundfont.js";
```

### Initialization
```js
const soundFont = new SoundFont2(arrayBuffer);
```
- dataArray - an `arrayBuffer` representing the binary file data.

## Methods

> [!WARNING]
> This method is very memory-hungry, especially on large (>1GB) soundfonts.

### getPreset
Returns the matching [`Preset` class](Preset-Class) instance.
```js
const preset = soundFont.getPreset(bankNr, presetNr);
```
- bankNr - midi bank number. Usually set with `Bank Select` controller.
- presetNr - midi program number. Usually set with `Program Change` message.

If the matching preset has not been found, the first preset will be returned.

### getPresetByName
Returns the matching [`Preset` class](Preset-Class) instance.
```js
const preset = soundFont.getPresetByName(presetName);
```
- presetName - the preset's name as string. If not found, the first preset will be returned.

### write
Writes out an sf2 file. The return value is an `Uint8Array` - the binary of the file.
```js
const binary = soundFont.write(options);
```
- options - an optional object:
- - compress - a `boolean` indicating if the uncompressed samples in the soundfont should be compressed via the lossy ogg Vorbis codec. Significanlty reduces file size.
- - compressionQuality - `number`, from -0.1 to 1, indicates the compresion quality. 1 is the best, -0.1 is the worst.

> [!IMPORTANT]
> If the soundfont was already compressed, it will not be decompressed to avoid losing quality.

> [!WARNING]
> This method is memory and cpu hungry with large soundfonts! Especially if compression is enabled

### mergeSoundfonts
Merges down soundfonts, adding (**not replacing!**) presets on top of the previous ones, returning a new soundfont.
```js
SoundFont2.mergeSoundfonts(soundfont1, soundfont2, soundfont3, /* more here...*/)
```
 - soundfonts - `SoundFont2` instances, unlimited amount. The first gets used as a base and the rest are added on top of it.

The return value is a new `SoundFont2`.

> [!NOTE]
> This method is _static_.

## Properties
### presets
An array of all the presets in the soundfont, ordered by bank and preset number.
```js
console.log(soundFont.presets);
```

### soundFontInfo
Represents the soundFont2's `INFO` chunk data.
The data is stored as an object like this:
```js
const infoData = {
    chunk: /* the read's 4 letter code, e.g. */ "INAM",
    infoText: /* the read's data as text, e.g. */ "My cool soundFont"
}
```
Check out [this cool website](https://mrtenz.github.io/soundfont2/getting-started/soundfont2-structure.html#info-chunk) for more info.

## Writing a trimmed soundfont
### trimSoundfont
Trims the soundfont _in place_ to only use samples in the MIDI sequence.

```js
trimSoundfont(soundfont, midi);
```
- soundfont - `SoundFont2` - the soundfont to trim.
- midi - `MIDI` - the MIDI file to trim the soundfont for.

## SoundFont Internal tructure
The below describes the internal soundfont structure. 
Can be useful for editing the soundfont.
Also describes some methods not mentioned above.

Legend:

Methods:
`methodName (argumentName: type) -> description`

Properties:
`propertyName (type) -> description`

> [!WARNING]
> Internal values not described here such as `modulatorZoneSize` should not be tampered with.


[Preset Class](Preset-Class)

[Generator Class](Generator-Class)

[Modulator Class](Modulator-Class)

[Sample Class](Sample-Class)

SoundFont2
- `soundFontInfo` (described above)
- `deletePreset` (preset: Preset) -> deletes a given preset
- `deleteInstrument` (instrument: Instrument) -> deletes a given instrument. Cannot delete if it's used.
- `deleteSample` (sample: Sample) -> deletes a given sample. Cannot delete if it's used.
- `instruments` (Instrument[]) -> all instruments
- `sample` (Sample[]) -> all samples
- `presets` ([Preset](Preset-Class)[]) -> all presets. Note: some methods are ommitted. Click the link for full description of the Preset class.
  - `presetName` (string) -> the name of the preset
  - `program` (number) -> the preset's MIDI program
  - `bank` (number) -> the preset's MIDI bank
  - `library` (number) -> generally unused but preserved
  - `genre` (number) -> generally unused but preserved
  - `morphology` (number) -> generally unused but preserved
  - `preload` (keyMin: number, keyMax: number) -> preloads all samples for the given range
  - `deleteZone` (index: number) -> deletes a given preset zone and instrument if not used by anything else.
  - `presetZones` (PresetZone[]) -> all zones of the preset
    - `keyRange` ({min: number, max: number}) -> key range of the zone
    - `velRange` ({min: number, max: number}) -> velocity range of the zone
    - `generators` (Generator[]) -> generators of the zone
    - `modulators` (Modulator[]) -> modulators of the zone
    - `isGlobal` (boolean) -> if true, `instrument` is undefined
    - `instrument` (Instrument) -> the zone's instrument. undefined if global
      - `instrumentName` (string) -> the name of the instrument
      - `safeDeleteZone` (index: number) -> `deleteZone` but only if the instrument's use count is 0. Useful to make sure that instrument is not deleted when used by other presets.
      - `deleteZone` (index: number) -> deletes a given preset zone and instrument if not used by anything else.
      - `instrumentZones` (InstrumentZone[]) -> all zones of the instrument
          - `keyRange` ({min: number, max: number}) -> key range of the zone
          - `velRange` ({min: number, max: number}) -> velocity range of the zone
          - `generators` (Generator[]) -> generators of the zone
          - `modulators` (Modulators[]) -> modulators of the zone
          - `isGlobal` (boolean) -> if true, `sample` is undefined
          - `sample` (Sample) -> the sample of the zone. undefined if global
            - See [Sample class](Sample-Class)