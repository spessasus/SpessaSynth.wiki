Welcome to the SpessaSynth wiki!
This is the place where I try my best to explain the program.
# Introduction
The program is modular to allow it to for example, be sound only (IE. no visualizations).

## Current SpessaSynth program structure
![Spessasynth structure](spessasynthdiag.png)

## Modules explained
Note that the wiki is still under construction, so some links might not be available right now.
- [Synthetizer](wiki/Synthetizer-Class) - Responsible for generating sound.
- [Sequencer](wiki/Sequencer-Class) - Resposnible for playing the parsed MIDI sequence.
- [Renderer](wiki/Renderer-Class) - Responsible for rendering the falling notes and channels' waveforms.
- [SoundFont2](wiki/SoundFont2-Class) - Responsible for parsing an SF2 file.
- [MIDI parser](wiki/MIDI-Class) - Responsible for parsing a MIDI file.
- [MIDI keyboard](wiki/MIDI-Keyboard-Class) - Responsible for creating and managing the virtual keyboard on the screen. Also connects to physical MIDI devices using `WEB MIDI API`.

## Library usage
The program can be used as a synthetizer library. Go to [this page](wiki/Usage-As-Library) for more.

