# Audio Proxy: Audio Proxy

<a id="source-audio-proxy"></a> <a id="source-audio-proxy-1"></a>

The **Audio Proxy** component is a mandatory dependency whenever you put more than one audio component on an entity. It functions as a proxy audio object wrapped inside a component. If, say, an entity carries both an audio trigger component and an audio rtpc component, the two reach the same audio object by way of this audio proxy component.
