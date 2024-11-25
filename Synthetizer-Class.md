# Synthetizer Class

This is the main module that generates the sound.

*Yes, it's spelled "Synthe**t**izer" and not "Synthe**s**izer" here.*

[**MIDI implementation chart**](MIDI-Implementation)

> [!TIP]
> If you encounter any errors in this documentation, please **open an issue!**

# Table of Contents

<!-- TOC -->
* [Synthetizer Class](#synthetizer-class)
* [Table of Contents](#table-of-contents)
* [Importing](#importing)
* [Initialization](#initialization)
  * [Effects configuration object](#effects-configuration-object)
    * [Chorus config](#chorus-config)
    * [Main effects config](#main-effects-config)
  * [isReady](#isready)
* [Destruction](#destruction)
* [Methods](#methods)
    * [sendMessage](#sendmessage)
  * [Channel related](#channel-related)
    * [noteOn](#noteon)
    * [noteOff](#noteoff)
    * [programChange](#programchange)
    * [pitchWheel](#pitchwheel)
    * [setPitchBendRange](#setpitchbendrange)
    * [systemExclusive](#systemexclusive)
    * [controllerChange](#controllerchange)
    * [resetControllers](#resetcontrollers)
    * [lockController](#lockcontroller)
    * [channelPressure](#channelpressure)
    * [polyPressure](#polypressure)
    * [muteChannel](#mutechannel)
    * [velocityOverride](#velocityoverride)
  * [Global](#global)
    * [stopAll](#stopall)
    * [transpose](#transpose)
    * [setMainVolume](#setmainvolume)
    * [setInterpolationType](#setinterpolationtype)
    * [addNewChannel](#addnewchannel)
    * [reloadSoundfont](#reloadsoundfont)
    * [setReverbResponse](#setreverbresponse)
    * [setChorusConfig](#setchorusconfig)
      * [setEffectsGain](#seteffectsgain)
    * [getSynthesizerSnapshot](#getsynthesizersnapshot)
    * [disableGSNRPparams](#disablegsnrpparams)
    * [connectIndividualOutputs](#connectindividualoutputs)
    * [debugMessage](#debugmessage)
* [Properties](#properties)
    * [eventHandler](#eventhandler)
    * [soundfontManager](#soundfontmanager)
    * [keyModifierManager](#keymodifiermanager)
    * [voicesAmount](#voicesamount)
    * [voiceCap](#voicecap)
    * [currentTime](#currenttime)
    * [system](#system)
    * [highPerformanceMode](#highperformancemode)
    * [channelProperties](#channelproperties)
* [Managers And Modes](#managers-and-modes)
  * [The Event Handler](#the-event-handler)
    * [Adding event listener](#adding-event-listener)
    * [Removing event listener](#removing-event-listener)
    * [Delaying the event system](#delaying-the-event-system)
    * [Event types](#event-types)
  * [The Soundfont Manager](#the-soundfont-manager)
    * [Accessing it](#accessing-it)
    * [Accessing the list of soundfonts](#accessing-the-list-of-soundfonts)
    * [Adding a new Soundfont](#adding-a-new-soundfont)
    * [Removing a Soundfont](#removing-a-soundfont)
    * [Changing the order of Soundfonts](#changing-the-order-of-soundfonts)
    * [Clearing the Soundfonts](#clearing-the-soundfonts)
  * [Key Modifier Manager](#key-modifier-manager)
    * [Adding a key modifier](#adding-a-key-modifier)
    * [Removing a key modifier](#removing-a-key-modifier)
    * [Retrieving a key modifier](#retrieving-a-key-modifier)
    * [Clearing all modifiers](#clearing-all-modifiers)
  * [One output mode](#one-output-mode)
    * [Example usage](#example-usage)
<!-- TOC -->

# Importing

```js
// normal install
import { Synthetizer } from "./spessasynth_lib/synthetizer/synthetizer.js";
// npm package
import { Synthetizer } from "spessasynth_lib";
```

> [!TIP]
> Using the npm package? Make sure you've read [this](Npm-Size-Reduction)

# Initialization

> [!CAUTION]
> Note that you need to add the worklet processor for the synthesizer to work!
> See [Importing the worklet](Importing-The-Worklet)

```js
const synth = new Synthetizer(
    tagetNode,
    soundFontBuffer,
    enableEventSystem(optional),
    startRenderingData(optional),
    effectsConfig(optional)
);
```

- targetNode - the AudioNode the synth should play to. Usually AudioContext.destination.
- soundFontBuffer - the `ArrayBuffer` to your soundFont.
- enableEventSystem - `boolean`, disables the event system.
Useful
  when [rendering audio to file](Usage-As-Library#render-audio-to-file)
- startRenderingData - `object`, used for rendering to file. It's formatted as follows:
  - parsedMIDI: a [`MIDI` class](MIDI-Class) instance. The synthesizer will immediately start rendering it if specified
  - snapshot: a [`SynthesizerSnapshot`](#getsynthesizersnapshot) object, a copy of controllers from another synthesizer
    instance.
    If specified, synth will copy this configuration.
  - oneOutput: a `boolean` - indicates the [One output mode](#one-output-mode)
  - loopCount: the number of loops to play.
  Defaults to 0.
  Make sure your `OfflineAudioContext`'s length accounts for
    these!
- effectsConfig - optional, the configuration for audio effects. [See below.](#main-effects-config)

> [!CAUTION]
> Avoid using multiple synthesizer instances.
> The [SoundFontManager](#the-soundfont-manager) and one instance should be sufficient.
> See [this comment for more info.](https://github.com/spessasus/SpessaSynth/issues/74#issuecomment-2452600985)

## Effects configuration object
### Chorus config
- `chorusConfig` - `object` - this is the chorus config object:
  - `nodesAmount` - `number` - the amount of delay nodes (for each channel) and the corresponding oscillators.
  - `defaultDelay` - `number` - the initial delay, in seconds.
  - `delayVariation` - `number` - the difference between delays in the delay nodes.
  - `stereoDifference` - `number` - the difference of delays between two channels (added to the left channel and
    subtracted from the right).
  - `oscillatorFrequency` - `number` - the initial delay oscillator frequency, in Hz.
  - `oscillatorFrequencyVariation` - `number` - the difference between frequencies of oscillators, in Hz.
  - `oscillatorGain` - `number` - how much the oscillator will alter the delay in delay nodes, in seconds.

### Main effects config
- `chorusEnabled` - `boolean` - indicates if the chorus effect is enabled.
- `chorusConfig` - `ChorusConfig` - the configuration for chorus. Pass `undefined` to use defaults. Described above.
- `reverbEnabled` - `boolean` - indicates if the reverb effect is enabled.
- `reverbImpulseResponse` - `AudioBuffer` - the impulse response for the reverb. Pass `undefined` to use defaults.

> [!TIP]
> Pass `undefined` to `chorusConfig` or `reverbImpulseResponse` to use the defaults.

> [!IMPORTANT]
> If you're rendering the audio to a file, it is highly recommended to supply the synthesizer with the reverb buffer
> (even the stock one) through effects config, because it internally `fetch`es the file which will result in reverb
> enabling after a second or so.

## isReady

A promise that gets resolved when the worklet synthesizer gets fully initialized (including sf3 support)

```js
await synth.isReady;
```

> [!TIP]
> It is recommended (but not always required) to wait for this promise.

# Destruction
Use the `.destroy()` method.

```js
synth.destroy();
```

> [!CAUTION]
> Remember, you **MUST** call this method after you're done with the synthesizer!
> Otherwise it will keep processing and the performance will greatly suffer.

# Methods

> [!IMPORTANT]
> The synthesizer internally sends commands to the `AudioWorklet` where all the processing happens.
> Keep that in mind as not all methods will immediately report values!
> (E.g. `noteOn` won't instantly increase the voice
> count in `channelProperties`)

### sendMessage

Sends a raw MIDI message to the synthesizer. Calls noteOn, noteOff, etc. internally.

```js
synth.sendMessage(message, channelOffset = 0);
```

- message - an array of bytes (numbers from 0 to 255). The MIDI message to process.
- channelOffset, optional - adds to the channel number of the message. Defaults to 0.

## Channel related

### noteOn

Plays the given note.

```js
synth.noteOn(channel, midiNote, velocity, enableDebugging);
```

- channel - the MIDI channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- midiNote - the note to play. Ranges from 0 to 127.
- velocity - controls how loud the note is.
127 is normal loudness and 1 is the quietest.
Note that velocity of 0 has
  the same effect as using `noteOff`.
  Ranges from 0 to 127.
- enableDebugging - boolean, used only for debugging.
When `true`, the console will print out tables of the soundfont
  generator data used to play the note.

### noteOff

Stops the given note.

```js
synth.noteOff(channel, midiNote);
```

- channel - the MIDI channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- midiNote - the note to play. Ranges from 0 to 127.

**Note that when `highPerformanceMode` is set to true, the note will always have a release time of 50ms.**

### programChange

Changes the preset for the given channel.

```js
synth.programChange(channel, programNumber);
```

- channel - the MIDI channel to change. Usually ranges from 0 to 15, but it depends on the channel count.
- programNumber - the MIDI program number to use.
Ranges from 0 to 127.
To use other banks, go
  to [controllerChange](#controllerChange).

### pitchWheel

Changes the channel's pitch, including the currently playing notes.

```js
synth.pitchWheel(channel, MSB, LSB);
```

- channel - the MIDI channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- MSB and LSB. 7-bit numbers that form a 14-bit pitch bend value.

> [!TIP]
> [I highly recommend this article for more info.](https://www.recordingblogs.com/wiki/midi-pitch-wheel-message)

### setPitchBendRange

Changes the channel's pitch bend range, in semitones. Uses Registered Parameter Number internally.

```js
synth.setPitchBendRange(channel, pitchBendRangeSemitones);
```

- channel - the MIDI channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- pitchBendRangeSemitones - the pitch bend range, in full semitones.

### systemExclusive

Handles a MIDI System Exclusive message.

```js
synth.systemExclusive(messageData);
```

- message data - Uint8Array, the message byte data **Excluding the 0xF0 byte!**

> [!TIP]
> Refer to [this table](MIDI-Implementation#supported-system-exclusives) for the list of supported System Exclusives.

### controllerChange

Sets a given MIDI controller to a given value.

```js
synth.controllerChange(channel, controllerNumber, controllerValue);
```

- channel - the MIDI channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- controllerNumber - the MIDI CC number of the controller to change.
Refer
  to [this table](MIDI-Implementation#default-supported-controllers) for the list of controllers supported by default.
- controllerValue - the value to set the given controller to. Ranges from 0 to 127.

> [!NOTE]
> Note that theoreticallly all controllers are supported as it depends on the SoundFont's modulators.

### resetControllers

Resets all controllers to their default values. (for every channel)

```js
synth.resetControllers();
```

### lockController

Causes the given midi channel to ignore controller messages for the given controller number.

```js
synth.lockController(channel, controllerNumber, isLocked);
```

- channel - the channel to lock. Usually ranges from 0 to 15, but it depends on the channel count.
- controllerNumber - the MIDI CC to lock. Ranges from 0 to 146. See the tip below to see why.
- isLocked - boolean, if true then locked, if false then unlocked.

> [!TIP]
> To lock other modulator sources add 128 to the Source Enumerator [(Soundfont 2.04 Specification section 8.2.1)](https://www.synthfont.com/sfspec24.pdf#%5B%7B%22num%22%3A317%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C0%2C532%2Cnull%5D)
> For example to lock pitch wheel, use `synth.lockController(channel, 142, true)`. (128 + 14 = 142)

### channelPressure

Applies pressure to the given channel. Usually this controls the vibrato amount.

```js
synth.channelPressure(channel, pressure);
```

- channel - the channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- pressure - the pressure to apply. Ranges from 0 to 127.

### polyPressure

Applies pressure to the given note on a given channel. Usually this controls the vibrato amount.

```js
synth.polyPressure(channel, midiNote, pressure);
```

- channel - the channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- midiNote - the note to apply pressure to. Ranges from 0 to 127.
- pressure - the pressure to apply. Ranges from 0 to 127.

### muteChannel

Mutes or unmutes a given channel.

```js
synth.muteChannel(channel, isMuted);
```

- channel - number - the channel to mute/unmute.
Usually Usually ranges from 0 to 15, but it depends on the channel
  count.
- isMuted - boolean - if the channel should be muted. boolean.

### velocityOverride

Forces all the notes in a given channel to have the specified velocity.

```js
synth.velocityOverride(channel, velocity);
```

- channel - number - the channel to use. Usually Usually ranges from 0 to 15, but it depends on the channel count.
- velocity - number - the velocity to use. 0 disables the override.

## Global

### stopAll

Stops all notes. Equivalent of MIDI "panic".

```js
synth.stopAll();
```

### transpose

Transposes the synth up or down in semitones. Floating point values can be used for more precise tuning.

```js
synth.transpose(semitones);
```

- semitones - number - the amount of semitones to transpose the synth by.
Can be positive or negative or zero.
Zero
  resets the pitch.

### setMainVolume

Sets the synth's main volume.

```js
synth.setMainVolume(volume);
```

- volume - number - the synth's volume. Ranges from 0 to anything, but 1 is the recommended maximum.

> [!NOTE]
> Raising the gain above 1 can lead to unexpected results.

### setInterpolationType

Sets the synth's interpolation method.

```js
synth.setInterpolationType(type);
```

- type - number - the interpolation type. Currently defined types:

- 0 - linear interpolation. This was previously the default
- 1 - no interpolation (nearest neighbor). Useful for songs like chiptunes.
- 2 - cubic (4th) order interpolation. Default.

### addNewChannel

Adds a new channel. Invokes a `newchannel` event.

```js
synth.addNewChannel();
```

### reloadSoundfont

> [!CAUTION]
> This function is deprecated.
> It may be removed without further notice.
> Use [soundfontManager](#the-soundfont-manager) instead.

Changes the soundfont of a Synthesizer's instance.

```js
await synth.reloadSoundFont(soundFontBuffer);
```

> [!IMPORTANT]
> This function is asynchronous.

- soundFont - the soundfont to change to, an `ArrayBuffer` instance of the file.

### setReverbResponse
Sets the new impulse response for the reverb algorhitm.

```js
synth.setReverbResponse(buffer);
```
- buffer - `AudioBuffer` - contains the new impulse response to use.

### setChorusConfig
Sets and updates the chorus processor with a given config.

```js
synth.setChorusConfig(config);
```
- config - `ChorusConfig` - the new configuration. Format is described [here.](#chorus-config)

#### setEffectsGain
Sets the gain value of the built-in effects or disables them.

```js
synth.setEffectsGain(reverbGain, chorusGain);
```
- reverbGain - `number` - the gain value of the reverb effect. Ranges from 0 to 1. Set to 0 to disable.
- chorusGain - `number` - the gain value of the chorus effect. Ranges from 0 to 1. Set to 0 to disable.


### getSynthesizerSnapshot

gets a current snapshot of the Worklet synthesizer.
> [!IMPORTANT]
> This function is asynchronous.

```js
const snapshot = await synth.getSynthesizerSnapshot();
```

the returned value is
formatted [like this](https://github.com/spessasus/SpessaSynth/blob/master/src/spessasynth_lib/synthetizer/worklet_system/worklet_methods/snapshot.js#L3).
It is essentially an object of the entire synthesizer instance from the audioWorklet side.

### disableGSNRPparams

Disables GS NRPN (Non-Registered Parameter Number) messages from being recognized.
Such as vibrato or drum key tuning.

```js
synth.disableGSNRPparams();
```

### connectIndividualOutputs

Connects individual channel outputs to given target nodes.

```js
synth.connectIndividualOutputs(audioNodes);
```

- audioNodes - `audioNode[]` - an array of exactly 16 `AudioNodes` to connect each channel to.
First node connects to the first channel and so on.

### debugMessage

Prints out the synth class instance, both from the main thread and the AudioWorklet thread.

```js
synth.debugMessage();
```

# Properties

### eventHandler

The synthesizer's event handler. Refer to [Event handling](#the-event-handler) for more.

### soundfontManager

The synthesizer's soundfont manager. Refer to [The soundfont manager](#the-soundfont-manager) for more.

### keyModifierManager

The synthesizer's key modifer manager. Refer to [Key modifier manager](#key-modifier-manager) for more.

### voicesAmount

The current amount of voices (notes) playing or during their release phase.

```js
console.log(`This synthetizer is currently playing ${synth.voicesAmount} notes!`);
```

### voiceCap

The maximum allowed voices at once. If new voices are added, the voices considered unimportand are killed. Defaults to 450.

```js
synth.voiceCap = 100; // max 100 voices at once
```

### currentTime

The connected `AudioContext`'s time.

```js
console.log(`The current AudioContext's time is ${synth.currentTime}!`); // example usage
```

### system

Indicates the current system the synth is in. Currently, there are: GM, GM2, GS, XG. Defaults to GS

```js
console.log(synth.system); // "gm"
```

### highPerformanceMode

Boolean, if the high performance mode is enabled.
High performance mode currently overrides release time to be almost
instant.
Intended for "Black MIDIs".

```js
synth.highPerformanceMode = true; // we can now play black MIDIs! >:)
```

### channelProperties

The current channel properties. An `array` of objects formatted like this:

```js
/**
 * @typedef {Object} ChannelProperty
 * @property {number} voicesAmount - the channel's current voice amount
 * @property {number} pitchBend - the channel's current pitch bend from -8192 do 8192
 * @property {number} pitchBendRangeSemitones - the pitch bend's range, in semitones
 * @property {boolean} isMuted - indicates whether the channel is muted
 * @property {boolean} isDrum - indicates whether the channel is a drum channel
 */
```

```js
console.log(synth.channelProperties[0]); // {voicesAmount: 0, pitchBend: 0, pitchBendRangeSemitones: 2, isMuted: false, isDrum: false }
```

# Managers And Modes

## The Event Handler

The synthesizer supports event handling. For example the `MidiKeyboard` uses handling to visualize keypresses.

Use the property `synth.eventHandler` to access the system.

### Adding event listener

```js
synth.eventHandler.addEvent(name, id, callback);
```

- name - the type of the event. refer to the table below.
- id - unique id for the event listener. Can be anything, as long as it's unique.
- callback.
a fuction that gets called on the event.
Callback takes an `object` argument.
The properties depend on the
  event type.
  Refer to the table below.

### Removing event listener

```js
synth.eventHandler.removeEvent(name, id);
```

- name - the type of the event.
- id - the unique id of the event you wish to remove.

### Delaying the event system
If you need to delay the events (for example to sync up with something)
you can use the `timeDelay` property.

```js
synth.eventHandler.timeDelay = 5;
```

The delay time is specified in seconds. Set to 0 to disable (instant callback). Defaults to 0.

### Event types

| Name                 | Description                                     | Callback Properties                                                                                                                                                                                                 |
|----------------------|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `noteoff`            | Key has been released                           | midiNote: number - the note that was released,<br/> channel: number - the channel number which got the note released                                                                                                |
| `noteon`             | Key has been pressed                            | midiNote: number - the note that was pressed,<br/> channel: number - the channel that the note was played on,<br/>  velocty: the velocity of the note                                                               |
| `pitchwheel`         | Pitch wheel has been altered                    | channel: number - the the channel that was pitch bent,<br/> MSB: number - Most Significant byte of the message,<br/> LSB: number - least significant byte of the message                                            |
| `controllerchange`   | Controller has been changed                     | channel: number - the channel that CC was changed on, <br/> controllerNumber: number - the number of the MIDI controller list.<br/> controllerValue: number - the new value of the controller                       |
| `programchange`      | Program has been changed                        | channel: number - the channel that had its program changed<br/> program: number - the new MIDI program number<br/> bank: number - the new bank number of the preset                                                 |
| `channelpressure`    | Channel's pressure has been changed             | channel: number - the channel affected<br/> pressure: number - the new pressure                                                                                                                                     |
| `polypressure`       | Note's pressure has been changed                | midiNote: number - the note that was affected<br/>channel: number - the channel affected<br/> pressure: number - the new pressure                                                                                   |
| `drumchange`         | Channel's drum mode was changed                 | channel: number - the channel, <br/> isDrumChannel: boolean - if the channel is now a drum channel or not                                                                                                           |
| `stopall`            | All voices were stopped                         | None                                                                                                                                                                                                                |
| `newchannel`         | A new channel was added to the synth            | None                                                                                                                                                                                                                |
| `mutechannel`        | A channel has been muted/unmuted                | channel: number - the channel that was altered <br/> isMuted: boolean - if the channel is muted or unmuted                                                                                                          |
| `presetlistchange`   | The preset list has been changed/initialized    | The soundfont preset list. As follows: an array of objects: `{presetName: the name of the preset, program: the preset's program number, bank: the preset's bank number}`                                            |
| `allcontrollerreset` | All controllers have been reset (and programs!) | None. Note: if there were any locked controllers, they will be restored via `controllerchange` event after. For example `allcontrollersreset` will be called and then `controllerchange` for the locked controller. |
| `soundfonterror`     | The loaded soundfont was invalid                | The error message from the `SoundFont2` class                                                                                                                                                                       |
## The Soundfont Manager

The soundfont manager allows for handling multiple soundfonts.

Every operation sends a new `presetlist` event.

### Accessing it

Use the `soundfontManager` property.

```js
synth.soundfontManager;
```

### Accessing the list of soundfonts

```js
synth.soundfontManager.soundfontList;
```

Which is a list of objects defined as follows:

- id - `string` - the unique soundfont identifier.
- bankOffset - `number` - the bank offset for the soundfont.

The list is ordered from the most important soundfont to the least
(e.g. first soundfont is used as a base and other soundfonts get added on top (not override))

> [!IMPORTANT]
> When first creating the synthesizer,
> soundfontList contains one soundfont with the identifier `main` and bank offset of 0.

The behavior is defined as follows:

- The program looks for the first soundfont that has the requested program:bank combo and uses it.
- If not found, program looks for the first soundfont that has the requested program number and uses it.
- If not found, program uses the first preset of the first soundfont.

### Adding a new Soundfont

This function adds a new soundfont at the top of the soundfont stack.

```js
await synth.soundfontManager.addNewSoundFont(soundfontBuffer, id, bankOffset = 0);
```

- soundfontBuffer - `ArrayBuffer` - the soundfont binary data.
- id - `string` - unique ID for the soundfont. Any string as long as it's unique.
- bankOffset - `number`, optional - the bank offset for the soundfont.

> [!IMPORTANT]
> This function is asynchronous.

### Removing a Soundfont

This function removes a specified soundfont.

```js
synth.soundfontManager.deleteSoundFont(id);
```

- id - `string` - unique ID for the soundfont to delete.

### Changing the order of Soundfonts

This function reorders the soundfonts.

```js
synth.soundfontManager.rearrangeSoundFonts(newOrderedList);
```

- newOrderedList - array of `string` - The new list of the soundfont identifiers, in the desired order.

### Clearing the Soundfonts

This function removes all soundfonts and adds a new one with id `main` and bank offset of 0.

```js
await synth.soundfontManager.reloadManager(soundfontBuffer);
```

- soundfontBuffer - `ArrayBuffer` - the new soundfont to reload the synth with.

> [!IMPORTANT]
> This function is asynchronous.

## Key Modifier Manager

This powerful tool allows to modify each key on each channel to your needs.

Currently it supports overriding:
- the velocity of that note
- the preset used on that note

### Adding a key modifier

This function modifies a single key.

```js
synth.keyModifierManager.addModifier(channel, midiNote, options);
```

- channel - the MIDI channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- midiNote - the MIDI note to modify. Ranges from 0 to 127.
- options - the note's modifiers. An `Object`:
  - velocity - `number` - optional. Forces this key on this channel to be the given velocity. Unchanged if undefined.
  - patch - `Object` - optional. Forces this key on this channel to play with the given patch.
    - program - `number` - the program number of the desired patch.
    - bank - `number` - the bank number of the desired patch.
    - Note that both `program` and `bank` must be provided if the `patch` option is used.

### Removing a key modifier

Clears the modifier from a note, making it behave normally.

```js
synth.keyModifierManager.deleteModifier(channel, midiNote)
```

- channel - the MIDI channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- midiNote - the MIDI note to modify. Ranges from 0 to 127.

### Retrieving a key modifier

Gets the key modifier for a given key on a given channel. Returns `undefined` if there's none.

```js
synth.keyModifierManager.getModifier(channel, midiNote)
```

- channel - the MIDI channel to use. Usually ranges from 0 to 15, but it depends on the channel count.
- midiNote - the MIDI note to modify. Ranges from 0 to 127.

The returned value is a `KeyModifier` object.

### Clearing all modifiers

Clears ALL modifiers in this synthesizer instance.

```js
synth.keyModifierManager.clearModifiers();
```

## One output mode

This is a special synth mode, which causes the synth to have one output (instead of 18), but 32 channels.

Every midi channel has 2 audio channels. So it looks like this:

- MIDI channel 0:
  - audio output 0
  - audio output 1
- MIDI channel 1:
  - audio output 2
  - audio output 3
- MIDI channel 2:
  - audio output 4
  - audio output 5

etc.

This allows for many things, such as exporting files of individual channels.

### Example usage

```js
const midi = YOUR_MIDI_HERE;
const soundfont = YOUR_SOUNDFONT_HERE;
const sampleRate = 44100;
const offline = new OfflineAudioContext({
    numberOfChannels: 32,
    length: sampleRate * midi.duration,
    sampleRate: sampleRate
});
const synth = new Synthetizer(
    offline.destination,
    soundfont,
    false, // disable event system for faster rendering
    {
        parsedMIDI: midi,
        oneOutput: true
    }
);
// render
const renderedData = await offline.startRendering();
for (let i = 0; i < 16; i++)
{
    const audioOut = audioBufferToWav(buf, false, i * 2);
    // do whatever you need with the channel buffer
    console.log('Rendered channel', i, 'data:', audioOut);
}
```

> [!IMPORTANT]
> Chorus and reverb are **disabled** when the one output mode is on.

> [!CAUTION]
> The OfflineAudioContext **must** be initialized with 32 channels!
> Otherwise there will be an error!
