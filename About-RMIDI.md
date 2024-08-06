# The SF2 RMIDI Format

SpessaSynth supports exporting to RMIDI, a format that combines MIDI and SF2 (SoundFont2) data into a single file. As no official specification exists for this RMIDI format, this document serves as unofficial documentation.

This version of RMIDI does not use DLS and was created by [Falcosoft](https://falcosoft.hu) and implemented in
[Falcosoft SoundFont Midi Player 6](https://falcosoft.hu/softwares.html#midiplayer).

I am in contact with Falco and we're working on improving this format.

> [!TIP]
> If something is unclear in this specification, let us know,
> preferably in [this thread](https://www.vogons.org/viewtopic.php?p=1281224)

<!-- TOC -->
* [The SF2 RMIDI Format](#the-sf2-rmidi-format)
    * [RIFF Chunk](#riff-chunk)
    * [File Structure](#file-structure)
    * [INFO Chunk](#info-chunk)
    * [Supported Encodings](#supported-encodings)
    * [Supported Image Formats](#supported-image-formats)
    * [DBNK Chunk](#dbnk-chunk)
      * [Bank offset](#bank-offset)
    * [Program and Bank Correction](#program-and-bank-correction)
    * [Software Requirements](#software-requirements)
      * [Level 1](#level-1)
      * [Level 2](#level-2)
      * [Level 3](#level-3)
      * [Level 4](#level-4)
    * [Reference implementation](#reference-implementation)
<!-- TOC -->

### RIFF Chunk
RMIDI format uses RIFF chunks to organize the data.

Each RIFF chunk in the RMIDI file follows this structure:
- 4 bytes: Chunk header in ASCII (e.g., `RIFF`)
- 4 bytes: Chunk size as a 32-bit unsigned little-endian number
- Chunk data: Optionally, the first 4 bytes of the data form an ASCII string representing the chunk type (e.g., `sfbk`)

> [!CAUTION]  
> The chunk size MUST be even. If the initial chunk data is odd, a padding byte of 0 must be added at the end. 
> The chunk's length DOES NOT include this padding byte.

> [!IMPORTANT] 
> This constraint applies only to the RIFF chunks in the RMIDI file and does not affect RIFF chunks within the soundfont chunk.

### File Structure

An RMIDI file is composed of the following:
- `RIFF` chunk (main chunk)
  - `RMID` ASCII string
  - `data` chunk containing the complete MIDI file (MThd, MTrk, etc.)
  - Optional `LIST` chunk: Metadata of the file, similar to SF2's chunk
    - `INFO` ASCII string
    - [Inner chunks described here](#info-chunk)
  - `RIFF` chunk: Complete soundfont binary. The first 4 bytes of this chunk should form `sfbk`, indicating an SF2 soundfont and not a DLS one. 
  SF3 compressed soundfonts are allowed. 
  It is recommended to trim the soundfont to only contain the necessary samples, but it's not required.

Any other chunks encountered should be ignored and preserved as read.

### INFO Chunk
The INFO chunk describes the metadata of the file and the soundfont's bank offset.
It follows these rules:
- Any additional RIFF chunks within the INFO chunk should be ignored and preserved as read.
- The chunk size must be even, as specified in the general RIFF structure.

The INFO chunk may contain the follwing chunks. **All of these are optional**:
- `DBNK` chunk: Soundfont's bank offset. See [DBNK Chunk](#dbnk-chunk) for details.
- `INAM` chunk: Song name. Ideally matches the MIDI file name but not required.
- `ICOP` chunk: Copyright. String of any length.
- `IART` chunk: Artist (MIDI creator). String of any length.
- `ICRD` chunk: Creation date. String of any length.
- `IPRD` chunk: Album name. String of any length.
- `IPIC` chunk: Attached picture (e.g., album cover). Binary picture data. PNG or JPEG recommended.
- `IGNR` chunk: Song genre. String of any length.
- `ICMT` chunk: Comment/description. String of any length.
- `IENG` chunk: Engineer (soundfont creator). String of any length.
- `ISFT` chunk: Software used to create the file. String of any length.
- `IENC` chunk: Encoding used for other INFO chunks. 
(e.g., `utf-8`). Not case sensitive, but lowercase is preferred.
[Software capable of reading the IENC chunk must support the following encodings](#supported-encodings).
If not specified, `utf-8` is assumed. Note that *this* field MUST use basic `ASCII` encoding.

The software should determine the file name based on either the track name in MIDI or the INAM chunk, with a preference for the INAM chunk. 
Compatible software may ignore all INFO chunks **except for the DBNK chunk.**

### Supported Encodings
For Level 3 compatibility, software must support the following encodings:
- `utf-8`
- `shift-jis` or `Shift_JIS` (equivalent encodings)
- `windows-1250` (Central Europe)
- `windows-1251` (Cyrillic)
- `windows-1252` (Western)
- `windows-1253` (Greek)
- `windows-1254` (Turkish)
- `windows-1255` (Hebrew)
- `windows-1256` (Arabic)
- `windows-1257` (Baltic)
- `windows-1258` (Vietnamese)

Software may decode other encodings but is not required to.

### Supported Image Formats
For Level 4 compatibility, software must support the following image formats:
- Portable Network Graphics (PNG)
- Joint Photographic Experts Group (JPEG)

Other formats (e.g., `gif`, `webp`) may also be supported but are not required.

### DBNK Chunk
The DBNK chunk is an optional RIFF chunk within the RMIDI INFO List.

It always has a length of 2 bytes, with these bytes forming a 16-bit unsigned little-endian offset for the soundfont banks.
If the chunk's length is not 2 bytes or the number is out of the allowed range, the file should be rejected.

Current boundaries are: **min: 0** and **max: 127**. The other byte is reserved for future use.
If no DBNK is specified, an offset of **1** is assumed by default.

For general use, a bank offset of 0 is recommended as it allows bundling the soundfont and the MIDI without modifying them.

#### Bank offset
The bank offset is the offset of every bank in the soundfont. (Except for bank 128).

The following describes a bank offset of 1:
1. An offset of 1 means that every bank in the soundfont is incremented by 1.
2. For drums, the bank is 1. For XG drum behavior is undefined. The software might expect bank 1 or bank 127. For XG MIDIs, a bank offset of 0 is recommended.
3. The MIDI must use valid banks and presets, as the software may fallback to the loaded soundfont instead of defaulting to preset 0 of the embedded soundfont.
The behavior of missing presets in the MIDI sequence is undefined and should be avoided.
4. The system cannot be GM since the bank is ignored there. GS or XG are valid. This requires sanitizing the MIDI and setting either GS or XG at the start.

For DBNK of 0, only constraint 3 applies.

The MIDI file must reflect this shift as well:
- For example, if DBNK is 1 and the MIDI requests preset 001:080, 
it should call bank select 2 instead of 1.
- If DBNK is 0, no offset is applied, and the MIDI remains unchanged.

### Program and Bank Correction
As described in constraint 3, 
the MIDI must use valid banks and presets, as the software may fallback to the loaded soundfont instead of defaulting to preset 0 of the embedded soundfont. 
The system cannot be GM since the bank is ignored.
Either GS or XG are valid. 
This requires sanitizing the MIDI and setting either GS or XG at the start.

### Software Requirements
Not all chunks in the file must be read for the file to play correctly.
To categorize the requirements, every software capable of reading this format has a specific *level of compability* assigned.
There are four levels of software compatibility for the RMIDI format:

#### Level 1
The basic level of RMIDI compatibility. The software must:
- Read and interpret the `RMID` ASCII string as the indicator of the file.
- Handle the `data` chunk containing the MIDI data.
- Process the `DBNK` chunk within the INFO chunk and correctly offset the soundfont (or bank selects in the MIDI) based on this value.
- Read the `RIFF` chunk with the soundfont data.

#### Level 2
This level requires the basic interpretation of the `INFO` chunk. The software must:
- Read all Level 1 chunks.
- Interpret all metadata chunks (`INAM`, `IPRD`, `ICRD`, `ICOP`, etc.) as `ASCII` or `utf-8`.

Falcosoft Midi Player currently (2024-08-06) meets this level of compatibility.

#### Level 3
This level requires support for the `IENC` chunk. The software must:
- Read all Level 1 and Level 2 chunks.
- Interpret the `IENC` chunk and support the [required encodings](#supported-encodings).

#### Level 4
This level requires support for the `IPIC` chunk. The software must:
- Read all Level 1, Level 2 and Level 3 chunks.
- Interpret the `IPIC` chunk and understand the [required image formats](#supported-image-formats).

SpessaSynth currently (2024-08-06) meets this level of compability.

### Reference implementation
Below is the SpessaSynth's implementation of the format.
This might be helpful for developers looking to support this new standard.

- [Loading the file](https://github.com/spessasus/SpessaSynth/blob/7e49fd5da62e433a3414bbc24bf012e9af96e84b/src/spessasynth_lib/midi_parser/midi_loader.js#L63)
- [Writing the file](https://github.com/spessasus/SpessaSynth/blob/master/src/spessasynth_lib/midi_parser/rmidi_writer.js)
- [Decoding and displaying the metadata](https://github.com/spessasus/SpessaSynth/blob/7e49fd5da62e433a3414bbc24bf012e9af96e84b/src/website/js/music_mode_ui/music_mode_ui.js#L138)