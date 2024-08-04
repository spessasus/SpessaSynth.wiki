# About RMIDI
SpessaSynth supports exporting to RMIDI, which is essentially MIDI + SF2 as a single file.
As there's no specification on this type of RMIDI available, I'm writing what I figured out here.

This version of RMIDI not use DLS and has been created (I think) by [Falcosoft MidiPlayer6](https://falcosoft.hu/softwares.html).
I used the bundled `GRABBAG_EmbeddedSF2.rmi` with a hex editor to figure out how it works.
### General RIFF structure
The following describes how is the file formed, according to my knowledge.

`RIFF` chunk (the main chunk)
- `RMID` ASCII string
- `data` chunk
- - The complete MIDI file (MThd, MTrk, etc)
- Optional `LIST` chunk: this seems to be a copy of soundfont's INFO chunk.
- - `INFO` ASCII string
- - Optional `ICOP` chunk: copyright
- - Optional `ICRD` chunk: creation date, string
- - Optional `ICMT` chunk: comment/description
- - Optional `ISFT` chunk: software used. In grabbag, it's `Midi Player 6.0  (32 bit)`, Here I make it `SpessaSynth`
- `RIFF` chunk with `sfbk` ASCII string at the start - the complete soundfont binary.

### Bank offset
In MidiPlayer6, all banks seem to be offset by 1. This means that to get bank 1, send bank select 2 in the embedded MIDI, etc.
Using bank 0 in MP6 leads to the loaded soundfont being used, not the embedded one. For drums the bank is 1 in XG.

### Program and bank Correction
The MIDI must use valid banks and presets as MP6 will fallback to the loaded soundfont instead of defaulting to preset 0 of the embedded soundfont.
Also the system cannot be GM since bank is ignored there. Either GS or XG are valid. This requires sanitizing the midi and putting either GS or XG on at the start.