This is a basic guide to using the web application.

[Jump to keybinds](#keybinds-cheat-sheet)

> [!TIP]
> If you have any questions, feel free to ask them on the [Discord server](https://discord.gg/TAVVxMFnsn)! Or you can open a GitHub issue with the "Question" label.

Legend:

- Local Edition - the app you use once you download the repository via `Node.js`. This is recommended if you use SpessaSynth on a computer often.
- Demo - the [online demo page](https://spessasus.github.io/SpessaSynth/). Doesn't require installation and is a bit more limited than Local Edition.

## Selecting a sound bank

### Local edition

1. Put your sound banks into the `soundfonts` folder.
2. The last sound banks you used will load automatically.
3. Use the select at the top, the sound bank will automatically load (the playback will pause while the sound banks loads to prevent lagging).

### Demo

1. If you don't have a sound bank, the bundled sound bank (General User GS) gets loaded automatically.
2. If you do have a soundfont, click `Upload the soundfont` and select your file. Supported formats are: `.sf2`, `.sf3`, `.sfogg`, `.dls`.

## Playing

1. Click `Upload your MIDI files`.
2. Select the `.mid`, `.rmi` or `.xmf` files you want to play. You can select multiple files.
3. Use buttons at the bottom or [keybinds](#keybinds-cheat-sheet) to control the playback.

Note: When you select one file, the loop is set to ON. When you select multiple files, LOOP is set to OFF (it will go through all songs and then loop back).

## Settings

> [!CAUTION]
> If you connect a MIDI device, you need to RESTART YOUR BROWSER for it to show up!

> [!IMPORTANT]
> Hover over the labels (for example `Waveform amplifier`) and a tooltip should pop up with a description.

## Synthesizer Controller

A simple, but powerful integrated controller.

- Press `S` or click `Synthesizer Controller` in the top left corner to open.
- A single row is a single channel controller. They are color-coded for your convenience.
- **All icons and sliders can be hovered on for a more verbose description!**
- Most sliders (i.e., Volume, pan, etc.) can be modified. Try dragging with the left mouse button or clicking on mobile!
- Presets (patches) are selected via the selector on the right. Note that the names come from the sound bank.
- Once you change the preset, it becomes _locked_. It is marked with red text and MIDI sequences cannot change it. To unlock it, open the preset selector again and click the "lock" icon.
- **You can lock controllers too!** Once you change one, it becomes locked. To unlock it, right click it.
- The sliders and buttons at the top control the whole synthesizer.

### Global controller

- **Volume:** Controls the synthesizer's volume. Note that values above 100 may sound distorted in loud songs.
- **Pan:** Controls the synthesizer's left-right output. 0 is middle, -1 is left, 1 is right.
- **Transpose:** Shifts the pitch up or down in semitones. Note that the steps are in 0.5 semitones, allowing for microtonal songs!
- **MIDI Panic:** Stops all sounds.
- **Reset controllers:** Unlocks and resets all programs and controllers to their default state. Does not apply to transpose and global controllers.
- **Show only used:** Shows only channels that are used in the current MIDI sequence.
- **Controller categories:** Shows a different group of channel controllers:
    - **Effects:** Effect sends (reverb, chorus, delay)
    - **Vol. Envelope:** Volume envelope settings (attack time, decay time, release time)
    - **Filter:** Filter settings (cutoff, resonance)
    - **Portamento (glide):** Settings related to automated note glide. The previous note smoothly glides to the new one if enabled!
- **Tabs:** Selects the shown tab in the controller. Available tabss are:
- **MIDI channels (Default)**: The MIDI channel controllers and selected instruments.
- **Extra configuration**: Extra configs such as sample rate, voice cap, and more.
- **Reverb configuration:** Advanced reverb configuration.
- **Chorus configuration:** Advanced chorus configuration.
- **Delay configuration:** Advanced delay configuration.
- **Insertion effect configuration:** Select an insertion effect and its parameters.
To make a channel use the selected insertion effect, make sure that the `Fx` button is red.

## Keybinds cheat-sheet

Here are all the keybinds:

### Playback

- Spacebar: play/pause
- `[`: go to the previous song
- `]`: go to the next song
- `` ` ``: toggle playing with computer keyboard
- L: toggle loop for this track
- T: toggle decoded text and lyrics
- Left arrow: seek back 5 seconds
- Right arrow: seek forwards 5 seconds
- 0–9: seek around the song, like on YouTube (i.e., 0 is start, 5 is half, etc.)
- Esc: toggle subtitles if used

### Misc

- S: toggle synth controller
- R: toggle settings
- Shift: hold pedal for the keyboard
- Backspace: MIDI Panic (stop all notes)
- B: Toggle High Performance Mode
- `F11`: Toggle Fullscreen

> [!TIP]
> It is highly recommended that you use your own sound bank instead of the built-in one, to get the most out of SpessaSynth.
> [My personal recommendation can be downloaded here](https://musical-artifacts.com/artifacts/1176)
