# Working with Detail Maps: Working with Detail Maps, Setting Up Detail Map Textures

<a id="source-working-with-detail-maps"></a> <a id="source-working-with-detail-maps-1"></a> <a id="source-setting-up-detail-map-textures"></a>

Detail mapping is an easy way to layer macro surface detail onto a surface at fairly low memory and performance cost. Keep the following best practices in mind:
+ Keep the resolution as low as you can for best performance (512x512 or under).
+ Head off artifacts by raising the tiling scale.
+ Lower the contrast on the detail diffuse and gloss.

Unified detail mapping (UDM) is essentially a detail map run in reverse. A normal detail map adds finer detail the nearer you get; UDM does the reverse, helping define large shapes seen from afar. Because tiled textures already supply close-up detail, bigger details are what's needed to read shapes well at a distance.

### Setting Up Detail Map Textures

You configure detail map parameters in the Material Editor.

**To set Detail Map parameters**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. From the left tree, choose a suitable texture.

1. In the right pane, under **Shader Generation Params**, click the **the Detail Mapping** check box.

1. Under **Shader Params**, set values for the parameters below.

1. **Detail bump scale**: Governs how visible the normal map is. Raising the value makes the normal map show through more.

1. **Detail diffuse scale**: Governs how visible the diffuse map (or AO map) is. Raising the value makes the normal map show through more.

1. **Detail gloss scale**: Governs how visible the gloss map is. Raising the value makes the gloss map show through more.
