# Audio Translation Layer: Audio Translation Layer, Audio Controls Editor

<a id="source-audio-translation-layer"></a> <a id="source-audio-translation-layer-1"></a> <a id="source-audio-controls-editor"></a>

Tracking the audio system's state and relaying the game's requests down to the underlying audio middleware is the job of the Audio Translation Layer (ATL). Carrying no middleware-specific code of its own, the ATL is a generic layer, and that is precisely what makes swapping in different audio middleware implementations possible. Beyond loaded audio files such as soundbanks, the ATL also keeps charge of audio objects and the states they're in.

### Audio Controls Editor

The **Audio Controls Editor** (ACE), a plugin for Lumberyard Editor, looks after the mappings that tie game-side ATL controls to their audio middleware counterparts.

A flexible project workflow is what ATL controls buy you, as these scenarios illustrate:
+ You're set to fold sounds into your game, yet the audio middleware content doesn't exist yet. Go ahead and build the ATL controls and wire them into the game first; once the audio content is finished, connect those existing ATL controls to the new middleware controls.
+ Further into your project you revise the middleware controls, which severs their connections to the ATL controls. Rather than tracking down every spot where a sound was used, just mend the connection between the ATL and the middleware, and that repairs the broken connections on its own.

**Topics**
+ [Audio Controls Editor](audio-translation-layer.md)
+ [Using the Audio Controls Editor](using-the-audio-controls-editor.md)
+ [ATL Controls](atl-controls.md)
