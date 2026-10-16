# Displacement Maps and Tessellation: Displacement Maps and Tessellation

<a id="source-displacement-maps-and-tessellation"></a> <a id="source-displacement-maps-and-tessellation-1"></a>

Displacement mapping shifts an object's real surface geometry to give it more depth and detail than bump mapping, offset bump mapping, or parallax occlusion mapping (POM) can, since those techniques merely "fake" surface detail. How displacement mapping looks depends on how far the camera sits from the object.

Displacement mapping relies on a texture map called the height map to set how far each vertex is displaced. This value is a scalar displacement kept in the alpha channel of a `_displ` texture file.

For displacement mapping to behave correctly, your object also needs tessellation applied; otherwise there isn't enough geometry to push around. Tessellation grows the geometry count by splitting polygons into smaller polygons ahead of the displacement.

**Topics**
+ [Displacement Mapping Best Practices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-displacement-best-practices.md)
+ [Setting Displacement Mapping Parameters](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-displacement-params.md)
+ [Tessellation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-displacement-tessellation-intro.md)
