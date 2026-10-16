# Adding Audio and Sound Effects: Adding Audio and Sound Effects

<a id="source-adding-audio-and-sound-effects"></a> <a id="source-adding-audio-and-sound-effects-1"></a>

Between Lumberyard and any third-party audio middleware sits an audio translation layer (ATL), so you can build and revise your audio implementation without touching the game logic. Game logic talks only to ATL controls, and those map onto their audio middleware counterparts by way of the Audio Controls Editor. To play a sound, for instance, the game fires an ATL trigger that has been mapped to a 'Play' event in the audio middleware.

For its audio pipeline, Lumberyard supports the Audiokinetic Wave Works Interactive Sound Engine (Wwise), a solution you can use to craft compelling soundscapes for your game. Right out of the box, Lumberyard arrives pre-configured with Wwise LTX, a free and compact edition of Wwise.

For more information, see [Setting up Wwise LTX](setting-up-wwise-ltx.md).

Wwise is industry-standard audio middleware, though its full-featured edition isn't free. Licensing and pricing details live at .

**Topics**
+ [Audio System Overview](audio-system-overview.md)
+ [Audio Translation Layer](audio-translation-layer.md)
+ [Audiokinetic Wwise](audiokinetic-wwise.md)
+ [Audio Components](audio-components.md)
+ [Audio Console Variables](audio-console-variables/s-draw-audio-debug-flags.md)
