# Actor: Actor, Actor Component Properties

<a id="source-actor"></a> <a id="source-actor-1"></a> <a id="source-actor-component-properties"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Actor** component is how you build characters for your game. Once your character files are imported from your DCC tool into Lumberyard, you can make an entity and attach the **Actor** component to it. A controllable game character, for instance, requires an **Actor** component.

So that the **Actor** component functions correctly, you must additionally include one of these:
+ **[Simple Motion](simple-motion.md)** component – Drives your actor with a single motion.
+ **[AnimGraph](anim-graph.md)** component – Drives your actor's behavior through an animation graph.

**Topics**
+ [Actor Component Properties](actor.md)
+ [Using Multiple Skin Attachments for an Actor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-actor-multiple-skin.md)
+ [Setting Up Actor Entities](setting-up-actor-entities.md)

### Actor Component Properties

The **Actor** component has the following properties.

****

| Property | Description |
| --- | --- |
| **Actor asset** | Names the actor file you want added to your entity. |
| **LOD Materials** | Names the material tied to your actor asset. |
| **Attachment type** | The **Actor** component has the following attachment types: **Actor Attachment** fastens this actor to the target entity; **Skin Attachment** fastens it to a target entity as a skin attachment. |
| Draw skeleton | Controls whether the character's joints show. |
| Draw character | Controls whether the character's mesh shows. |
| Skinning method | Names which skinning method the actor uses. You can choose the following options: **Dual quat skinning** blends vertex positions with dual quaternions, interpolating rotation instead of position, so deformation looks smoother, the mesh keeps its volume and twists hold up better than with linear skinning; **Linear skinning** moves each vertex with the skeleton's bones: a vertex in a flexing area such as an elbow or knee computes where every influencing bone would carry it and interpolates linearly between those positions. Linear skinning tends to collapse at joints with twists or wide blend angles. Geppetto can also turn it on (see Enabling Linear Skinning with Geppetto in the Amazon Lumberyard Legacy Reference). |
