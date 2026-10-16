# Setting Up Actor Entities: Setting Up Actor Entities

<a id="source-setting-up-actor-entities"></a> <a id="source-setting-up-actor-entities-1"></a>

Once your skinned meshes are set up as actors, you can build your actor entities. From there you parent the attachments onto the main entity and align them with the primary actor.

**To create actor entities**

1. From the **Asset Browser**, drag the main actor file along with its attachment actor files into the viewport.

Lumberyard automatically turns each file into its own actor component entity.

1. Within the **Entity Outliner**, drag the attachment entities onto the main entity; doing so parents the attachment actor entities to the main actor entity.
**Note**
The attachment entities might not align with the main entity. The next step takes care of that.
**Example**

1. To line up a child with its parent, select a child (attachment) entity and then, in the **Entity Inspector**, set the **Translate** values to `0`. Do the same for any remaining child entities.

The attachments now align with the main actor entities.

1. For each child entity, do the following:

1. In the **Actor** component, set **Attachment type** to **Skin attachment**.

1. For **Target entity**, click the picker icon and then pick the primary actor that the skinned mesh attaches to (for example, the **cowboyactor**).

Your component entity setup is now finished. As your primary actor animates, the extra skinned mesh attachments move along with the primary actor skeleton.
