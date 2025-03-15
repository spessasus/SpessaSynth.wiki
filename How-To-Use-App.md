# How to use the App
This is a basic guide to using the application

[Jump to keybinds](#keybinds-cheat-sheet)

> [!TIP]
> It is highly recommended that you use your own soundfont instead of the built-in one, to get the most out of SpessaSynth.
> [My personal favorite can be downloaded here](https://musical-artifacts.com/artifacts/1176)

Legend:
- Local edition - the app you use once you download the repository via node.js
- Demo - the [online demo page](https://spessasus.github.io/SpessaSynth/)

## Selecting a soundfont
### Local edition
1. Put your soundfonts into the `soundfonts` folder.
2. The last soundfont you used will load automatically.
3. Use the select at the top, the soundfont will automatically load (the playback will pause while the soundfont loads to prevent lagging).

### Demo
1. If you don't have a soundfont, the bundled soundfont gets loaded automatically.
2. If you do have a soundfont, click `Upload the soundfont` and select your `sf2` or `sf3` file.

## Playing
1. Click `Upload your MIDI files`.
2. Select the `.mid` or `.rmi` files you want to play. You can select multiple files.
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
- Most sliders (i.e., Volume, pan, etc.) can be modified. Try dragging with the left mouse button!
- Presets (patches) are selected via the selector on the right. Note that the names vary from soundfont to soundfont.
- Once you change the preset, it becomes *locked*. It is marked with red text and the song can’t change it. To unlock it, open the preset selector again and click the "lock" icon.
- **You can lock controllers too! Just right-click on the text. Note: to unlock it, right-click again.**
- The sliders and buttons at the top control the whole synthesizer.

### Global controller
- **Volume:** Controls the synthesizer's volume. Note that values above 100 may sound distorted in loud songs.
- **Pan:** Controls the synthesizer's left-right output. 0 is middle, -1 is left, 1 is right.
- **Transpose:** Shifts the pitch up or down in semitones. Note that the steps are in 0.5 semitones.
- **MIDI Panic:** Stops all sounds.
- **System reset:** Unlocks and resets all programs and controllers to their default state. Does not apply to transpose and global controllers.
- **Black MIDI Mode:** Simplifies note drawing and kills voices earlier. Only recommended for Black MIDIs.
- **Effects config:** Configures synthesizer's effects. Advanced users only.
- **Help:** Links to this page.
- **Interpolation:** Selects the interpolation type.

## Keybinds cheat-sheet
Here are all the keybinds:
### Playback
- Spacebar: play/pause
- `[`: go to the previous song
- `]`: go to the next song
- L: toggle loop for this track
- T: toggle decoded text and lyrics
- Left arrow: seek back 5 seconds
- Right arrow: seek forwards 5 seconds
- 0–9: seek around the song, like on YouTube (i.e., 0 is start, 5 is half, etc.)
- Esc: toggle ASS subtitles if used

### Misc
- S: toggle synth controller
- R: toggle settings
- Shift: hold pedal for the keyboard
- Backspace: MIDI Panic (stop all notes)
- B: Toggle High Performance Mode
- `F11`: Toggle Fullscreen