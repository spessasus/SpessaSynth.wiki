# The SF2 RMIDI Format

SpessaSynth supports exporting to RMIDI, a format that combines MIDI and SF2 (SoundFont2) data into a single file. As no official specification exists for this RMIDI format, this document serves as unofficial documentation.

This version of RMIDI does not use DLS and was created by [Falcosoft MidiPlayer6](https://falcosoft.hu/softwares.html). We are working with Falco to improve this format.

<!-- TOC -->
* [The SF2 RMIDI Format](#the-sf2-rmidi-format)
    * [RIFF Chunk](#riff-chunk)
    * [File Structure](#file-structure)
    * [INFO Chunk](#info-chunk)
    * [Supported Encodings](#supported-encodings)
    * [Supported Image Formats](#supported-image-formats)
    * [DBNK Chunk](#dbnk-chunk)
    * [Program and Bank Correction](#program-and-bank-correction)
    * [Software Requirements](#software-requirements)
      * [Level 1](#level-1)
      * [Level 2](#level-2)
      * [Level 3](#level-3)
      * [Level 4](#level-4)
<!-- TOC -->

### RIFF Chunk

Each RIFF chunk in the RMIDI file follows this structure:
- 4 bytes: Chunk header in ASCII (e.g., `RIFF`)
- 4 bytes: Chunk size as a 32-bit little-endian number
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
  - `RIFF` chunk: Complete soundfont binary. The first 4 bytes of this chunk should form `sfbk`, indicating an SF2 soundfont and not a DLS one. SF3 compressed soundfonts are allowed.

Any other chunks encountered should be ignored.

### INFO Chunk

The INFO chunk describes the metadata of the file. It follows these rules:
- Any additional RIFF chunks within the INFO chunk should be ignored and preserved as read.
- The chunk size must be even, as specified in the general RIFF structure.

The INFO chunk may contain:
- Optional `INAM` chunk: Song name. Ideally matches the MIDI file name but not required.
- Optional `ICOP` chunk: Copyright. String of any length.
- Optional `IART` chunk: Artist (MIDI creator). String of any length.
- Optional `ICRD` chunk: Creation date. String of any length.
- Optional `IPRD` chunk: Album name. String of any length.
- Optional `IPIC` chunk: Attached picture (e.g., album cover). Binary picture data. PNG or JPEG recommended.
- Optional `IGNR` chunk: Song genre. String of any length.
- Optional `ICMT` chunk: Comment/description. String of any length.
- Optional `IENG` chunk: Engineer (soundfont creator). String of any length.
- Optional `ISFT` chunk: Software used to create the file. String of any length.
- Optional `IENC` chunk: Encoding used for other INFO chunks. 
(e.g., `utf-8`). Not case sensitive, but lowercase is preferred.
[Software capable of reading the IENC chunk must support the following encodings](#supported-encodings).
If not specified, `utf-8` is assumed. Note that *this* field MUST use basic `ASCII` encoding.
- Optional `DBNK` chunk: Soundfont's bank offset. See [DBNK Chunk](#dbnk-chunk) for details.

The software should determine the file name based on either the track name in MIDI or the INAM chunk, with a preference for the INAM chunk. 
Compatible software may ignore all INFO chunks except for the DBNK chunk.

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

Current boundaries are: **min: 0** and **max: 127**. The other byte is reserved for future use.

- All banks can be offset in both the MIDI file and the soundfont. For example, an offset of 1 means that every bank in the soundfont is incremented by 1.
- For drums, the bank is 1. For XG, drums are bank 127 with offset 0. For other offsets, XG drum behavior is undefined.
- The MIDI must use valid banks and presets, as MP6 will fallback to the loaded soundfont instead of defaulting to preset 0 of the embedded soundfont.
The behavior of missing presets in the MIDI sequence is undefined.
- The system cannot be GM since the bank is ignored there. GS or XG are valid. This requires sanitizing the MIDI and setting either GS or XG at the start.

If no DBNK is specified, an offset of **1** is assumed by default.

The MIDI file must reflect this:
- If DBNK is 1 and the MIDI requests preset 001:080, 
it should call bank select 2 instead of 1.
- If DBNK is 0, no offset is applied, and the MIDI remains unchanged.

If DBNK is 0, the system can be GM as the soundfont loads at bank 0.

The default bank offset is 1. 
To get bank 1, send bank select 2 in the embedded MIDI.
Using bank 0 will use the loaded soundfont in FSMP6, not the embedded one.
This requires the file writer to adjust the banks correctly.

### Program and Bank Correction

The MIDI must use valid banks and presets, a
s MP6 will fallback to the loaded soundfont instead of defaulting to preset 0 of the embedded soundfont. 
The system cannot be GM since the bank is ignored.
Either GS or XG are valid. 
This requires sanitizing the MIDI and setting either GS or XG at the start.

### Software Requirements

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