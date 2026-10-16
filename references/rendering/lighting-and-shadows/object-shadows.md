# Object Shadows

<a id="source-object-shadows-tutorial-using-console-variables-to-tune-cascade-shadows-screenfader-ebuses-screen-fader"></a> <a id="source-overview"></a> <a id="source-object-shadows"></a> <a id="source-object-shadows-1"></a> <a id="source-using-i3dengine"></a> <a id="source-console-variables"></a>

Object shadows let you hand specific objects their own custom shadow maps, which lifts shadow quality thanks to greater world-space shadow texel (texture element) density and a tighter depth range.

The trade-offs are the extra memory those additional shadow maps consume and the higher cost of filtering the shadows.

Only sun shadows are touched by object shadows. To save performance, they aren't sampled on forward geometry — particles, hair, and eyes among them.

### Using I3DEngine

From anywhere in your game code, these I3DEngine interface functions are callable.
+ **AddPerObjectShadow** – Attaches an object shadow.
+ **RemovePerObjectShadow** – Takes an object shadow away.
+ **GetPerObjectShadow** – Fetches the object shadow settings tied to a given `RenderNode`. Leave the `RenderNode` pointer alone; reach for `AddPerObjectShadow\RemovePerObjectShadow` instead.
+ **ShadowMapSize**: The custom shadow map's size, rounded up automatically to the nearest power of two.

### Console Variables

Object shadows can be paired with the **e_ShadowsPerObject** console variable. For that variable, 0 = 0ff, 1 = on, and -1 = don't draw object shadows.
