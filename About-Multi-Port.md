# About Multi Port MIDI files
The MIDI protocol by default is limited to only 16 channels. 
This greatly limits the potential of the file, forcing creators to use multiple programs on a single channel to get more sound variation.
However, there exists a meta message which can help us get around this limitation:

## The message
Meta status: `0x21` data: `pp` (port number)

[Description below copied from here](https://www.mixagesoftware.com/en/midikit/help/HTML/meta_events.html)

This optional event which normally occurs at the beginning of a track (ie, before any non-zero time and before any midi events) specifies out of which MIDI Port (ie, buss) the MIDI events in the track go. The data byte `pp`, is the port number, where 0 would be the first MIDI buss in the system.

The MIDI spec has a limit of 16 MIDI channels per MIDI input/output (ie, port, buss, jack, or whatever terminology you use to describe the hardware for a single MIDI input/output). 
The MIDI channel number for a given event is encoded into the lowest 4 bits of the event's Status byte. Therefore, the channel number is **always 0 to 15.** Many MIDI interfaces have multiple MIDI input/output busses in order to work around limitations in the MIDI bandwidth (ie, allow the MIDI data to be sent/received more efficiently to/from several external modules), and to give the musician more than 16 MIDI Channels. Also, some sequencers support more than one MIDI interface used for simultaneous input/output. Unfortunately, there is no way to encode more than 16 MIDI channels into a MIDI status byte, so a method was needed to identify events that would be output on, for example, channel 1 of the second MIDI port versus channel 1 of the first MIDI port. This MetaEvent allows a sequencer to identify which track events get sent out of which MIDI port. The MIDI events following a MIDI Port MetaEvent get sent out that specified port.

> [!NOTE]
> It is acceptable to have more than one Port event in a given track, if that track needs to output to another port at some point in the track.

## SpessaSynth implementation
This is how SpessaSynth implements this feature. It might help a developer looking to implement this in their synth.
> [!NOTE]
> This isn't an official specification, this is how SpessaSynth does it. It seems to work in all multi port files I have.
1. When parsing the MIDI file, assign the read MIDI ports to each track. If no port is found for the track, use the next track's port. If no ports anywhere in the midi, assign port 0.
2. When starting to play the MIDI file, assign the port an offset, incrementing by 16. Each port has a unique offset that doesn't depend on the port's number. For example if the first port read is 1, it gets assigned an offset of 0, the next port gets assigned the offset of 16 and the next port will be assigned to 32.
3. Add 16 channels when assigning the offset to port.
4. When Port Prefix message is encountered, change track's port to the message's value. If the assigned port doesn't have an assigned offset, assign it like in step 2.
5. For any voice and system exclusive (for example use for drum part in GS), the port offset is added to the channel to get the final channel to use.

### Example:
- `FF 21 01 00` on the first track
- `FF 21 01 01` on the second track

First track will play on channels 0-15

Second track will play on channels 16-32