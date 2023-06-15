# Renderer Class
This is the module that is resposible for drawing the waveforms and the notes.
### Initialization
```js
const renderer = new Renderer(channelColors, synth)
```
- channelColors - an array of 16 strings with css colors for each channel.
- synth - an instance of [Synthetizer](Synthetizer-Class) class. Used for rendering its waveforms.