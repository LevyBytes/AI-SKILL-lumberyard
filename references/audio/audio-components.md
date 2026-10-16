# Audio Components: Audio Components

<a id="source-audio-components"></a> <a id="source-audio-components-1"></a>

Turn to these audio components whenever you need to drop sounds into a level and configure them:
+ [**Audio Area Environment**](audio-area-environment.md) – Gives entities travelling through and around a shape the ability to pick up environment effects on any sounds they set off. A shape component has to accompany it for the audio area environment component to work.
+ [**Audio Environment**](audio-environment.md) – Unlocks the Audio Translation Layer (ATL) environment features, your route to laying down environmental effects, reverb or echo among them.
+ [**Audio Listener**](audio-listener.md) – Sets a virtual microphone down in the environment. Serving as the sink that collects sound sources in the virtual world, the listener is what 3D audio rendering is computed against, relative to its world transform. You can dial in its position and rotation each on their own.
+ [**Audio Preload**](audio-preload.md) – Loads and unloads ATL preloads, the things that hold references to soundbanks.
+ [**Audio Proxy**](audio-proxy.md) A mandatory dependency the moment an entity carries more than one audio component. It plays the part of a proxy audio object wrapped up inside a component. Picture an entity holding both an audio trigger component and an audio rtpc component; the two talk to the very same audio object by way of this audio proxy component.
+ [**Audio RTPC**](audio-rtpc.md) Supplies basic Real-Time Parameter Control (RTPC) functionality. Such a control is a named variable the audio system reads in a host of ways, letting developers push its value from the game at run time for live tweaking of sounds.
+ [**Audio Switch**](audio-switch.md) – Supplies basic Audio Translation Layer (ATL) switch functionality. Through switches (and switch states) you declare an entity's state. The audio middleware reads those states, reshapes how sounds behave, and plays the fitting ones.
+ [**Audio Trigger**](audio-trigger/properties.md) – Supplies basic play and stop features, letting you wire up Audio Translation Layer (ATL) play and stop triggers to fire on demand. An audio trigger also lets the player run or halt audio triggers by name on entities.

Related topics:
+ [Microphone Gem](microphone-gem.md)
+ [Cloud Canvas Cloud Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-aws-cloud-gems.md)
+ [Text to Speech Cloud Gem (Using Amazon Polly)](../cloud-services/cloud-gems/text-to-speech-cloud-gem-using-amazon-polly.md)
+ [Speech Recognition Cloud Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-speech-recognition-intro.md)
