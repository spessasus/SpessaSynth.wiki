## Spessasynth has been split!

Previously, https://github.com/spessasus/SpessaSynth/ contained both the library and the application.

It has now been split into three parts:

1. [spessasynth_core](https://github.com/spessasus/spessasynth_core) - the core synthesizer library, suitable for use in both browser and node.js environments.
2. [spessasynth_lib](https://github.com/spessasus/spessasynth_lib) - the `spessasynth_core` wrapper for WebAudioAPI.
3. SpessaSynth (this repository) - the Web Application.

### Breaking changes for the lib

[Migration guide](https://github.com/spessasus/spessasynth_lib/wiki/Migration-Guide)

Most of the things will now have to be imported from `spessasynth_core` (`loadSoundFont`, `MIDI`, etc., except browsers-specific stuff like `Synthetizer` or `Sequencer`.)

Since `spessasynth_lib` now has a dependency (`core`), it can no longer be directly cloned and imported,
it must be **bundled.**
Esbuild is recommended by me, personally, but I see no reason why others (webpack, etc.) wouldn't work either.