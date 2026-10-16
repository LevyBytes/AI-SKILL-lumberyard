# Shadow Proxies: Shadow Proxies

<a id="source-shadow-proxies"></a> <a id="source-shadow-proxies-1"></a>

A shadow proxy slashes the performance cost of shadows by standing in dedicated low-polygon geometry to throw an object's shadow while the visual difference stays slight. They double as a tool for cutting down shadow artifacts, since you control which geometry is allowed to cast shadows.

Bear in mind that a shadow proxy mesh sitting very close to the RenderMesh can produce self-shadow artifacts.

Your DCC tool needs no material setup at all. The work happens in the Material Editor instead, where you configure the shadow proxy on the material. Give the shadow proxy its own submaterial, drop **Opacity** to 0, and confirm that **No Shadow** stays cleared (its default).

That shadow proxy also has to be parented as a child node under the RenderMesh, and it needs a material ID all to itself.

Configure the RenderMesh material as usual, with one exception: under the **Advanced** properties, turn on the **No Shadow** option. That tells Lumberyard to draw the shadows from the shadow proxy rather than the RenderMesh.
