# Parallax Mapping: Parallax Mapping

<a id="source-parallax-mapping"></a> <a id="source-parallax-mapping-1"></a>

Parallax occlusion mapping (POM) extends the older parallax mapping approach by building texture detail that lends an impression of depth. How that depth reads shifts as the viewing angle changes.

Both parallax occlusion mapping (POM) and offset bump mapping (OBM) resemble displacement mapping and tessellation, yet they cost far less to compute. That said, POM doesn't fit every scenario. Reserve POM for high-performance computers and lean on OBM for hardware such as consoles. Enabling POM means you must switch on both shader generation parameters. On any setup that can't handle POM, Lumberyard falls back to OBM automatically.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-parallax-intro.md)

**Topics**
+ [Parallax Mapping Best Practices](parallax-mapping-best-practices.md)
+ [Applying Parallax Occlusion Mapping (POM)](applying-parallax-occlusion-mapping-pom.md)
+ [Applying Silhouette Parallax Occlusion Mapping (SPOM)](applying-silhouette-parallax-occlusion-mapping-spom.md)
+ [Using Blend Layers for Parallax Mapping](using-blend-layers-for-parallax-mapping.md)
