# Lumberyard glossary

<a id="source-lumberyard-0914"></a>

**minimap**
A small map shown in a corner of the screen during play to help players keep their bearings in the world.

**mip map**
A precomputed, optimized series of textures, where each successive one is a lower-resolution version of the same picture. Works together with [LOD](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#lod) processing.

**morph target**
A captured set of vertex positions for a particular mesh after it has been deformed somehow.

**morph target animation**
See [blend shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#blend_shape).

**navmesh**
A navigation mesh (navmesh) marks out where in an environment a character may roam unobstructed, away from blockers like trees, lava, or other barriers in the scene.

**normal**
The vector standing perpendicular to a surface that a group of vertices defines.

**normal map**
A picture whose pixel values stand in for the normal vectors at each point of the surface the picture covers.

**null bone**
The character bone tied to a null object or root object.

**parallax mapping**
A method for giving a texture extra detail and a sense of depth. How deep it reads shifts with the viewing angle.

**PBR**
Physically based rendering. PBR applies real physical laws and material properties to describe how light meets object surfaces. The Lumberyard renderer relies on it.

**per-vertex animation**
See [blend shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#blend_shape).

**POM**
Parallax occlusion mapping. POM stores surface-detail data inside a texture by way of a displacement map. That lets an object self-occlude and self-shadow without altering the underlying geometry.

**prebaked**
See [baked](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#baked).

**prefab**
A template for game objects that holds an asset, or a set of assets, together with all their attached properties.

**Preview**
A label for Lumberyard tools that, while stable and usable, may still lack some key features. Where features do exist the experience is polished, working, and consistent, though parts may remain incomplete, and APIs can still change.

**procedural vegetation**
A method that uses texture layers to populate a wide stretch of terrain with vegetation objects automatically.

**project**
Everything a game is made of together: its levels, its assets, and its code.

**quaternion**
A mathematical notation capturing how objects are oriented and rotated in three-dimensional space.

**ragdoll**
A set of physical rules driving believable motion for a skeletal character.

**rigging**
Constructing the hierarchy of bone joints that forms a skeleton for a character mesh.

**rope**
Lets cloth, hair, or ropes be attached to a character so those items sway and move convincingly against it.

**retargeting**
Taking animations authored for one model and applying them to a different model.

**scripts**
Used to build the logic and behavior of your game project. Either of these approaches can author them:
+ Script Canvas, a visual scripting tool that asks no coding knowledge of you. Through the **Script Canvas** editor you build Script Canvas graphs, which carry the `.scriptcanvas` extension (for example, `myscriptexample.scriptcanvas`). Such a graph attaches to your game entities by way of the **Script Canvas** component.
+ Lua, a lightweight, embeddable scripting language handy for iterating on your game project quickly. Lua scripts use the `.lua` or `.luac` extension (for instance, `myscriptexample.lua`), and the **Lua Script** component is what wires their functionality onto your game entities.

**sequence**
The material produced through the Track View for cutscenes or other scripted animation triggers.

**shadow map**
A method for governing how a scene receives shadows. Cascaded shadow maps can be layered so you control the look of sun shadows across different distances.

## lumberyard-0914

**skinning**
Attaching bone joints to the mesh (skin) of a model.


Prerequisites: [owning Lumberyard glossary context](dcc.md).
