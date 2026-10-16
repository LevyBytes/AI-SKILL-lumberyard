# Lumberyard glossary

<a id="source-lumberyard-0913"></a>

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


Prerequisites: [owning Lumberyard glossary context](actor.md).
