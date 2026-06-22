# Lumberyard Editors And Tools, Files To Exclude When Upgrading Lumberyard, Lumberyard 0912, Lumberyard 0913 ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Lumberyard Editors and Tools; Files to Exclude When Upgrading Lumberyard; lumberyard-0912; lumberyard-0913; lumberyard-0914; Working with Blend Layers.

## Lumberyard Editors and Tools

### Lumberyard Editors and Tools

****

| --- |
| The tools and features covered in this topic are legacy. To keep legacy tools available in Lumberyard Editor, switch off the CryEntity Removal gem by way of the Project Configurator or the command line. Background on legacy features lives in the Lumberyard Legacy Reference. |

For game development, Lumberyard offers the following suite of applications, editors, and tools.

[Animation Editor](char-intro.md)
Handles character animations, attachments, and physics simulations, plus blendspace and animation layering.

[Asset Browser](asset-browser-intro.md)
Shows every game asset that's available to use.

[Asset Processor](asset-pipeline-processor.md)
Runs quietly while Lumberyard Editor is open, watching input directories for source-file changes and generating platform-specific game assets as those files change.

[Audio Controls Editor](audio-atl-editor.md)
Handles the audio translation layer (ATL) controls and events for the audio system.

[Animation Editor] (Legacy)
Handles character animations, attachments, and physics simulations, plus blendspace and animation layering.

[Console](console-intro.md)
Runs editor commands and lists the console variables on offer.

[Database View](level-database-view.md)
Shows various object libraries, including entities, particles, and prefabs.

[Entity Inspector](component-entity-inspector.md)
Shows the ID and name of component entity system objects.

[Entity Outliner](component-entity-outliner.md)
Shows every component entity used in a level.

[FBX Settings](fbx-intro.md)
Brings in single static meshes and materials from FBX.

[Layers](component-entity-outliner-layers.md)
Splits level data into separate files.

Lens Flare Editor
Builds and handles camera lens flare effects.

[Sun Trajectory Tool](sky-intro.md)
Builds and handles dynamic sky lighting effects.

LOD Generator
Produces geometry and material level of detail (LOD).

[Lumberyard Editor](lumberyard-editor-intro.md)
Serves as the main workspace editor and game viewport, loading the **Rollup Bar** and console by default.

[Lumberyard Setup Assistant](lumberyard-launcher-intro.md)
Confirms that the runtime software and SDKs needed to run Lumberyard are installed.

[Material Editor](mat-intro.md)
Handles final material setup, texture mapping, and shader parameters.

Measurement System Tool
Measures the length of segmented objects such as roads, rivers, and paths.

[Missing Asset Resolver]
Tracks down assets that have moved and references their new locations (legacy).

[Gems System](gems-system-gems.md)
Supplies a library of prebuilt features for quickly starting new projects or prototyping ideas.

[Particle Editor](particle-editor.md)
Builds and simulates explosions, fire, sparks, and other visual effects.

[Project Configurator](configurator-intro.md)
Standalone application for telling the Waf build system which Gems to fold into the game build.

[Resource Compiler](asset-pipeline-processor.md)
Compresses and processes source game asset files and produces package files.

[Script Canvas](script-canvas-intro.md)
Build game logic and behaviors with Lumberyard's new visual scripting environment.

Script Terminal
Runs various scripts inside a terminal window.

Smart Objects Editor
Builds and handles smart objects, which can interact with other objects under complex rules.

Substance Editor
Brings in substance `.sbsar` files, edits their material properties, and exports them as textures.

[Terrain Editor](terrain-intro.md)
Produces terrain and sculpts terrain elements within your level.

[Terrain Texture Layers](terrain-texture-layers-intro.md)
Builds and paints terrain texture layers within your level.

[Time of Day Editor](sky-intro.md)
Builds and handles day–night cycles and other dynamic sky effects.

[Track View Editor](cinematics-track-view-editor.md)
Builds and handles cinematic scenes and sequences; comprises the Track View and **Curves Editor**.

[UI Editor](ui-editor-intro.md)
Builds, handles, and simulates a game's user interface elements — menus and heads-up displays (HUD) among them.

[Universal Remote Console](lumberyard-remote-console.md)
Used to reach a remote Lumberyard instance running on mobile devices.

## Files to Exclude When Upgrading Lumberyard

### Files to Exclude When Upgrading Lumberyard

As you bring Lumberyard into source control, a number of files are worth leaving out because they're generated, temporary, or programming-specific.

File types and folders to exclude across the whole repository
+ `*.ilk`
+ `*.suo`
+ `*.user`
+ `*.o`
+ `*.temp`
+ `*.bootstrap.digests`
+ `*.log`
+ `*.exp`
+ `*.vssettings`
+ `*.exportlog`
+ `*.mayaSwatches`
+ `*.ma.swatches`
+ `*.dds`
+ `*.bak`
+ `*.bak2`
+ `*.options`
+ `*.pyc`
+ `*.db`
+ `Solutions`
+ `BinTemp`
+ `Cache`

File types and folders to exclude in the `\dev\Code` directory.
+ `SDKs`

File types and folders to exclude in each game folder (SamplesProject, MultiplayerProject, and so on).
+ Compiled assets
  + `*.dds`
  + `*.caf`
  + `*.$animsettings`
+ Editor backup files – `*.bak*`
+ Pak files exported from level files in the editor – `*.pak`

## lumberyard-0912

#

### Glossary

**actor**
A specialized entity that serves as the foundation for the characters in a game.

**additive animation**
An animation you can layer onto a base animation to extend what it does.

**agent**
An autonomous entity from artificial intelligence (AI) that reads its surroundings through sensors and steers its activity toward one or more goals.

**aim pose**
One pose within a set of parametric-blended poses used to have a character aim at given points in the game.

**alpha channel**
An addition to RGB color values that specifies an object's opacity. A value of 0.0 means fully transparent, while 1.0 means fully opaque.

**Amazon GameLift**
A fully managed AWS service that handles cloud deployment, operation, and scaling of game servers for session-based multiplayer titles.

**archetype entity**
A special entity type whose instances are linked. Change a parameter on the archetype entity and every other instance of that entity parameter updates on its own.

**asset**
Whatever digital data the game presents to the user — artwork, a texture, a 3D model, a sound effect, and the like.

**attachment**
A hierarchical object affixed to characters that obeys real-world physics and can be attached, detached, or swapped at runtime in the game. Character attachments range from clothing, weapons, and tools to whole body parts like heads or hands.

**AWS**
Amazon Web Services, a cloud-based infrastructure web services platform for companies of every size.
See also 

**baked**
Computes and stores every calculation for a scene element ahead of time, so the element needn't be processed or rendered in real time during the game. It's common for lighting or physics, and also goes by *prebaked*.

**bind pose**
The pose in which a character sits at the moment its mesh (skin) is bound to the skeleton; the skeleton dictates that pose.

**blend shape**
A technique that records a deformed mesh as a sequence of vertex positions, then interpolates the vertices between those saved positions at every animation keyframe. It also goes by *morph target animation* and *per-vertex animation*.

**blend space**
Animation blending treated like geometry. The kinematic, physical, and other high-level motion parameters of a character are mapped onto corresponding features held in animation clips, and keeping motion as parameters this way opens the door to controllable, interactive animations. Concretely, each animation gets bound to a 1D, 2D, or 3D position inside the blend space. It also goes by *bspace*.

**bloom**
An effect that mimics an imaging artifact of real-world cameras. It shows up as fringes or feathers of light bleeding out from the edge of a bright region in an image, giving the impression that a bright light is overwhelming the camera.

**boids**
Entities that imitate living animals, with simulated group behavior and obstacle avoidance.

**brush**
A simple 3D shape bound to an entity that lends it a particular look. Brushes serve static objects.

**bspace**
See blend space.

**bump map**
A grayscale image that makes an object render more realistically by adding small displacements to its surface without altering its geometry. It does this by perturbing a rendered object's surface normals during lighting; the bump map's values set how much perturbation occurs.

**Cloud Canvas**
A tool for building connected gameplay using Lumberyard together with AWS services such as Amazon Cognito, Amazon DynamoDB, AWS Lambda, Amazon S3, Amazon SNS, and Amazon SQS.

**collision proxy**
A simplified geometric shape standing in for a more complex piece of geometry to support a fast first-pass collision detection.

**cooking**
A pre-processing step that turns data such as mesh geometry into formats PhysX can use. Cooking also builds data structures and works out intermediate results offline, sparing computation at runtime.

**cubemap**
A set of six squares representing reflections from the environment. The six squares make up the faces of an imaginary cube wrapped around an object.

**cutscene**
A noninteractive cinematic game sequence, usually employed to advance the plot during gameplay.

**damping**
The gradual easing-off of movement, vibration, or intensity.

**DCC**
Digital content creation; associated with third-party tools for building digital assets, among them Autodesk 3ds Max and Autodesk Maya.

**decal**
A 2D texture laid onto a piece of flat geometry.

**detail map**
An image that layers fine, close-range surface detail onto an object.

**diffuse map**
An image that establishes an object surface's underlying color and pattern.

**displacement map**
A kind of heightmap that shifts a surface's vertex positions by a specified amount.

**DOF**
Depth of field. The extent to which distant objects stay in focus relative to nearer ones.

**EBus**
A modular message-dispatch system through which components, entities, and other object types communicate while carrying little or no dependency on one another. That decoupling makes it easier to assemble modular, high-performing game systems. It also goes by *event bus*.

**emitter**
An entity that marks the location from which particles are emitted.

**entity**
A game object that holds one or more components delivering some behavior or functionality. Each entity comes down to a container paired with a unique ID.

**environment probe**
A technique that uses cube maps to give a game level or location realistic ambient lighting.

**experimental**
A label for a Lumberyard tool we suggest you keep out of production for now, since it's still early in development and we have no current plans to support it. Even so, it means the feature is stable and functional enough for particular use cases. You may find an experimental feature useful as a guide for implementing your own game-specific features. Its API operations may change.

**gem**
A package holding code and assets that delivers a single feature or several tightly scoped functions.

**gloss map**
An image representing the microscale roughness of a surface. The gloss map sits in the alpha channel of the normal map.

## lumberyard-0913

**heightmap**
A grayscale picture whose tones drive the vertex heights of a surface. In Lumberyard, heightmaps hold the elevation data for terrain, with brighter pixels mapping to raised ground and darker pixels to low-lying ground.

**HDR tone mapping**
Compressing an image's tonal range from high dynamic range (HDR) down into a narrower range.

**helper**
Icons displayed on objects within Lumberyard Editor that expose functionality specific to each object.

**IK**
Inverse kinematics. Solving kinematics equations to derive where a character skeleton's joints sit and how they are oriented, so that a chosen skeletal part (the end effector) lands on a target point.

**IBL**
Image-based lighting. A rendering approach that records lighting data, keeps it in an environment probe, and casts that data back onto a scene.

**imposter**
Sprites generated procedurally in 2D that are drawn so they resemble 3D geometry. Effectively, imposters act as 2.5D objects.

**k-means clustering**
A way of splitting a collection of data points into k distinct groups. A mean is computed for each group from the average of its members, and every point joins whichever group whose mean sits nearest to it. Typically this runs in repeated passes, switching between reassigning points and recomputing means until the grouping settles.

**keyframe**
An animation frame that pins down precise positions and orientations for the geometry the animation drives. The frames falling between keyframes are filled in through interpolation along animation curves.

**legacy**
A label for Lumberyard tools that have stopped receiving development and are slated for eventual removal.

**level**
A map or world describing the area a player can traverse while pursuing a single, contained game goal. Games are commonly built from several levels.

**locomotion locator**
The Y vector taken from the character root joint's quaternion, generally pointing where the character faces. This locator matters for motions whose translation is uneven, like start or stop transitions where acceleration shifts.

**LOD**
Level of detail. A way to boost performance and cut draw calls by swapping in progressively coarser objects as their distance from the camera grows.

**look pose**
One of a set of parametric-blended poses used to direct a character's gaze toward chosen points in the game.

**mesh**
A set of vertices that lay out the surface of an object.

**minimap**
A small map shown in a corner of the screen during play to help players keep their bearings in the world.

**mip map**
A precomputed, optimized series of textures, where each successive one is a lower-resolution version of the same picture. Works together with [LOD](#lod) processing.

**morph target**
A captured set of vertex positions for a particular mesh after it has been deformed somehow.

**morph target animation**
See [blend shape](#blend_shape).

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
See [blend shape](#blend_shape).

**POM**
Parallax occlusion mapping. POM stores surface-detail data inside a texture by way of a displacement map. That lets an object self-occlude and self-shadow without altering the underlying geometry.

**prebaked**
See [baked](#baked).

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

**skybox**
A cube missing its bottom face that holds the surroundings of a scene. It is normally seen from within the cube.

**slices**
A cascaded system for managing entity data. Like prefabs in capability, slices are reusable component-entity templates you can update with ease.

**socket**
A point on a character that serves as a pivot for connecting attachments. Those attachments sway or shift in line with the socket's properties.

**specular map**
A picture that sets how shiny each region of a surface is.

**SPOM**
Silhouette parallax occlusion mapping. SPOM resembles [POM](#pom) but, like tessellation, alters a mesh's silhouette without the object truly being tessellated.

**sprite**
A bitmap image in 2D. Several sprites can be bundled into one image called a sprite sheet.

**SSDO**
Screen Space Directional Occlusion, a technique for approximating real-time global illumination (GI).

**SSS index**
Subsurface scattering index. SSS models how light diffuses and scatters as it passes through translucent objects.

**tessellation**
Reshaping a surface with one or more geometric pieces that neither overlap nor leave gaps. Tessellation raises a mesh's geometry count by breaking polygons into smaller ones ahead of displacement.

**texture mapping**
Putting an image onto a surface.

**TOD**
The time of day within a level. TOD drives the simulation of lighting changes as the sun travels across the sky.

**UV mapping**
Projecting texture coordinates onto a 3D surface.

**vertex color**
A technique for introducing variety, depth, and color shifts across an object surface.

**virtual reality**
Technology that recreates the game environment and gives a user the sense of being present in it, so the player feels they inhabit the game world while interacting with its surroundings, characters, and objects.

**voxel**
A point of volume within 3D space, comparable to how a pixel works in 2D space.

**Waf**
A build system for games that compiles a game across every supported platform automatically.

**white point**
The baseline value chosen to mark true white in an image or level.

**z-fighting**
A 3D-rendering artifact arising when two or more primitives hold near-identical or identical z-buffer values. It is also known as stitching.

## Working with Blend Layers

### Working with Blend Layers

Picture a blend layer as a material stacked in layers. From a single material you can add a second set of per-pixel functions, among them texture maps, UV tiling and offset, rotation and oscillation animation, a second UV set, diffuse and specular color tinting, smoothness, and blend masking.

Blend layers fold into the Illum and Vegetation shaders, and you switch them on through the blend layer shader generation parameters.

![[Image NOT FOUND]]

**Topics**
+ [Shader Generation Parameters](#mat-maps-blend-shader-generation-parameters)
+ [Blend Layer Textures](#mat-maps-blend-layer-textures)
+ [Blend Layer Parameters](#mat-maps-blend-layer-parameters)

### Shader Generation Parameters

The parameters below are available for generating shaders.

**Blend layer**
Switches on the texture inputs and parameters belonging to the blend layer.

**Use UV set 2 for blend layers maps**
Draws on a second UV channel, when one exists, for the second layer.

### Blend Layer Textures

The parameters below apply to your blend layer textures.

**Second Height Map**
The blend layer's displacement map (grayscale)

**Second Diffuse Map**
The blend layer's diffuse map (RGB)

**Second Normal Map**
The blend layer's normal map, with the second layer's gloss map held in the alpha (RGBA)

**Second Specular Map**
The blend layer's specular map (RGB)

**Blend Map**
The map that blends the first and second layers together (grayscale)

### Blend Layer Parameters

The parameters below apply to your blend layer.

**Blend Factor**
Control visibility of the blend layer, with a bias toward black or white
Valid values: 0 – 16

**Blend Falloff**
Control the fall off of the blend range
Valid values: 0.1 – 128

**Blend Layer 2 Tiling**
Control tiling of the second blend layer
Valid values: 0 – 20
Default: 1

**Blend Layer 2 Diffuse (Tint)**
Base color tint for the second layer (RGB)
Valid values: 0 – 255

**Blend Layer 2 Smoothness**
Sharpness of specular reflection for the second layer
Valid values: 0 – 255
Default: 10

**Blend Layer 2 Specular**
Reflective brightness and color for the second layer (RGB)
Valid values: 0 – 255

**Blend Mask Tiling**
Control tiling of the blend map
Valid values: 0.05 – 20
Default: 1
