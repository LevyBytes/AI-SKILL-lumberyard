# Vegetation Texture Mapping: Vegetation Texture Mapping

<a id="source-vegetation-texture-mapping"></a> <a id="source-vegetation-texture-mapping-1"></a>

What vegetation looks like comes down to texture mapping. A tree pulls from two separate texture map sets — one for its leaves and branches, another for its trunk. Normal and specular maps can carry a gloss map in their alpha channel.

Which texture map applies depends on the kind of vegetation:

**Grass** – Diffuse map only

**Leaves and branches (trees or bushes)** – Diffuse, specular, normal, and opacity maps

**Tree trunks** – Diffuse, specular and normal maps

Where vegetation sits on a terrain texture layer keys off the vegetation object's pivot point. Larger vegetation objects can spill over onto other terrain texture layers. That's easiest to spot where two different materials meet, such as grass against mud.
