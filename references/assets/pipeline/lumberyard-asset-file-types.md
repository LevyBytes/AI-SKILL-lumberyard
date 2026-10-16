# Lumberyard Asset File Types: Lumberyard Asset File Types

<a id="source-lumberyard-asset-file-types"></a> <a id="source-lumberyard-asset-file-types-1"></a>

The tables that follow list the asset data file types Lumberyard supports.

Lumberyard handles the `.xml` format along with these image formats:
+ `.bmp`
+ `.jpg`
+ `.pgm`
+ `.png`
+ `.raw`
+ `.r16`
+ `.tga`
+ `.tif`

**3D Art Asset File Types**

Static geometry relies on the following formats:

****

| File Type | Where Created | Description |
| --- | --- | --- |
| *.cgf (Static Geometry File) | DCC tool | Holds static geometry data — grouped triangles, tangent spaces, vertex colors, physics data, and spherical harmonics data. |
| *.chr (Character Asset File) | DCC tool | Serves as the base character that animations are built on. |
| *.cdf (Character Definition File) | Lumberyard | Specifies the base character plus its attachments. Geppetto produces this file, which points back to the .chr file. |
| *skin (Character Skinned Render Mesh) | DCC tool | Carries skinned character data, including the mesh, vertex weighting, vertex colors, and morph targets. |
| *.fbx (Filmbox File) | DCC Tool | Stores mesh, material, camera, and animation data, and bridges DCC tools so they interoperate. |
| *.scenesettings (Scene Settings File) | Lumberyard | Keeps the configuration and rules settings derived from an .fbx file. |
| *.abc (Alembic Cache File) | DCC tool | Stores baked geometric data that is application-independent and not procedural — baked meshes plus their materials, for example. |
| *.cax (CAD/CAE Exchange File) | Lumberyard | Holds compressed game assets read out of the .abc file and streamed in-game on demand from disk. |
| *.trb (Terrain Block File) | Lumberyard | Holds terrain data together with related level objects like water and vegetation. |

**Material and Texture File Types**

The files below feed the **Material Editor**. See Working with shaders and materials for more.

****

| File Type | Where Created | Description |
| --- | --- | --- |
| *.mtl (Material File) | DCC Tool | Holds shader and surface-type settings plus references to textures. |
| *.dds (DirectDraw Surface) | DCC tool | Holds compressed source texture files. |
| *.sbsar (Substance Files) | Allegorithmic Substance Designer | Holds procedural materials. |

**Animation File Types**

These file types drive the **Animation Editor**. See Animation Editor File Types for more.

****

| File Type | Where Created | Description |
| --- | --- | --- |
| *.actor (Actor File) | DCC tool | A character carrying at least one bone. |
| *.motion (Motion File) | DCC tool | Single animation clips for a character — walk, run, and the like. |
| *.motionset (Motion Set File) | Lumberyard | Holds a character's list of motion files. As an example, a motion set called Run.motionset might bundle the run.motion, sprint.motion, and jog.motion files. |
| *.animgraph (Animation Graph File) | Lumberyard | Holds the state machines, transitions, conditions, blend trees, and similar. |
| *.assetinfo (Asset Info File) | Lumberyard | Holds the configuration and settings for the .actor and .motion files. Either Animation Editor or the FBX Settings tool can generate it. |

**Audio Asset File Types**

The audio system uses these file types. See Adding Audio and Sound Effects for more.

****

| File Type | Where Created | Description |
| --- | --- | --- |
| *.bnk (Soundbank File) | Audiokinetic Wwise | Holds compiled sound data and metadata. |
| *.wem (Encoded Media File) | Audiokinetic Wwise | A compiled, streamable audio file. |
