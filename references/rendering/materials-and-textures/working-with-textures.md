# Working with Textures: Working with Textures

<a id="source-working-with-textures"></a> <a id="source-working-with-textures-1"></a>

Textures let you add color, depth, and detail to a surface. A repeating brick-and-mortar texture, for instance, can stand in for a brick wall instead of building geometry for every single brick.

A texture is an image file made up of pixels, called texels, each one sitting at a coordinate fixed by the texture's width and height. Those coordinates then map to values from 0 to 1 along a U (width) and V (height) axis. The result is a 2D texture map saved in a `.DDS` file.

Mapping a texture map's UV coordinates to the matching UV coordinates at the vertices of a 3D object is, in turn, called UV mapping. In effect, this wraps the 2D texture around the 3D object.

Which textures appear, and how they're applied, is decided by the shader chosen for a material. A material's shader can apply more than one texture.

Textures used in Lumberyard are typically made in Adobe Photoshop or another DCC tool.

**Topics**
+ [Texture Map Types](texture-map-types.md)
+ [Texture Settings Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)
+ [Texture Best Practices](texture-best-practices.md)
+ [Working with Diffuse Maps](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-diffuse.md)
+ [Working with Normal Maps](working-with-normal-maps.md)
+ [Working with Gloss Maps](working-with-gloss-maps.md)
+ [Working with Detail Maps](working-with-detail-maps.md)
+ [Working with Decals](working-with-decals.md)
+ [Displacement Maps and Tessellation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-displacement-intro.md)
