# Shader Rendering Pipeline: Shader Rendering Pipeline

<a id="source-shader-rendering-pipeline"></a> <a id="source-shader-rendering-pipeline-1"></a>

Lumberyard runs a fixed rendering pipeline wired up in the renderer code. It is almost entirely deferred, going forward only for hair, eyes, glass, transparencies, and water reflections. Two building blocks come into play: effects, which define parameterized shader code, and materials, which tailor the shader parameters for a particular mesh.

To start, Lumberyard populates the off-screen buffers such as reflection buffers and shadow maps. It then writes the scene depth both to the frame buffer and to a render target. Access to scene depth is crucial for later steps like screen space ambient occlusion or fog rendering. Once the depth is in place, Lumberyard performs the forward lighting. The shadow contributions land in a separate pass on a texture that merges the shadowing results from several light sources (deferred shadowing). Last, translucent objects are rendered back to front.

Whenever Lumberyard goes to render an object, it first checks whether a compiled shader is on hand. If it isn't, Lumberyard tries to load it from the global shader cache. Should the shader be missing from the cache, the rendering thread issues a request to stream it in from disk and blocks until that streaming load finishes. That can cause severe stalls given how comparatively long loading data from disk takes.
