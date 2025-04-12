# NPN Exports
This is a (non-exhaustive) list of exports in the NPM package

> [!TIP]
> I suggest using enums from this library (if they fit your needs) instead of coding in raw numbers in your program
> as this ensures that if something gets updated, your program won't break.

### Synthesizer and Sequencer
- Sequencer - the Sequencer module for playing back MIDI files.
- Synthetizer - the Synthetizer module for synthesizing audio with soundbanks.
- SynthesizerSnapshot - the class for creating synthesizer snapshots.
- ChannelSnapshot - a subclass of SynthesizerShanshot, a snapshot of a single MIDI channel in the worklet thread.
- DEFAULT_PERCUSSION - the default drum channel, i.e. channel 9.
- VOICE_CAP - the default voice cap of the synthesizer. Currently, 350.
- NON_CC_INDEX_OFFSET - The offset for other modulator sources for controller locking, i.e., 128.
- ALL_CHANNELS_OR_DIFFERENT_ACTION - The number that does a different action for a synthesizer function when put in the "channel" argument, i.e., -1.
- DEFAULT_SYNTH_CONFIG - the default synthesizer configuration.

### SoundFont
- BasicSoundBank - represents a sound bank file. (be it DLS or SF2)
- BasicSample - represents a sample. (be it DLS or SF2)
- BasicInstrumentZone - represents an instrument zone in a sound bank.
- BasicInstrument - represents an instrument (layer two) in a sound bank.
- BasicPreset - represents a preset (top layer) in a sound bank.
- BasicPresetZone - represents a preset zone in a sound bank.
- Generator - represents an SF2 generator.
- Modulator - represents an SF2 modulator.
- loadSoundFont - the main function for loading a sound bank.
- modulatorSouces - an enum for modulator sources as defined in SF2 specification.

### MIDI
- MIDI - the MIDI file parser.
- BasicMIDI - the base class for MIDI sequences.
- MIDIBuilder - the MIDI file builder.
- MIDIMessage - represents a single MIDI/meta/sysEx event.
- RMIDINFOChunks - an enum for RMIDI info chunk data.
- MIDIDeviceHandler - a wrapper for WebMIDI API to work with spessasynth_lib.
- WebMidiLinkHandler - a helper to make the synthesizer Web MIDI Link compatible.

### Others
- IndexedByteArray - an Uint8Array with an internal counter called `currentIndex`. Extensively used in the library.
- audioBufferToWav - a function that converts audio buffer to a WAV file.
- SpessaSynthLogging - a function to control log output of the library.
- midiControllers - an enum for all MIDI controllers.
- messageTypes - an enum for all the MIDI event status bytes.
- WORKLET_URL_ABSOLUTE - the path from the root `spessasynth_lib` folder to the minified processor.

### SpessaSynthProcessor
Since 3.25.21 there is a new export called `SpessaSynthProcessor`.
This is the core audio engine for spessasynth,
giving you full access to the rendering function and the PCM audio data.
Note that it doesn't have any audio effect processors, but it properly routes the audio out to the buffers if provided.
It is exposed for **advanced users only.*
Note that it always has a sequencer attached under the `sequencer` property,
which is idle by default, but can be enabled if needed.

It will be documented properly in the future, after this repository is split.

For now, refer to [the worklet wrapper for the synthesizer](https://github.com/spessasus/SpessaSynth/blob/ee86c7db95e6495be6d8d723538322eb84bd9c11/src/spessasynth_lib/synthetizer/worklet_wrapper/worklet_processor.js)