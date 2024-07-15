# About Multi Port MIDI files
The MIDI protocol by default is limited to only 16 channels. 
This greatly limits the potential of the file, forcing creators to use multiple programs on a single channel to get more sound variation.

To get around this limitation, we can use multiple MIDI ports, 16 channels for each.
Some MIDI files make use of this feature via the `Midi Port Prefix` meta message (byte `0x21`)
which describes the port the midi track uses.
For example if track 5 requests port of 1 and a note on on channel 1, the effective channel is 17
(For SpessaSynth implementation at least)

### SpessaSynth implementation
This is how SpessaSynth implements this feature. It might help a developer looking to implement this in their synth.
> [!NOTE]
> This isn't an official specification, this is how SpessaSynth does it. It seems to work in all multi port files I have.
1. When parsing the MIDI file, assign the read MIDI ports to each track. If no port is found for the track, use the next track's port. If no ports anywhere in the midi, assign port 0.
2. When starting to play the MIDI file, assign the port an offset, incrementing by 16. Each port has a unique offset that doesn't depend on the port's number. For example if the first port read is 1, it gets assigned an offset of 0, the next port gets assigned the offset of 16 and the next port will be assigned to 32.
3. Add 16 channels when assigning the offset to port.
4. When Port Prefix message is encountered, change track's port to the message's value. If the assigned port doesn't have an assigned offset, assign it like in step 2.
5. For any voice and system exclusive (for example use for drum part in GS), the port offset is added to the channel to get the final channel to use.