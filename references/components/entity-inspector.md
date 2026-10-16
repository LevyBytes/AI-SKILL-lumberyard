# Entity Inspector: Entity Inspector

<a id="source-entity-inspector"></a> <a id="source-entity-inspector-1"></a>

Every component on every entity is managed through the **Entity Inspector**. Pick an entity in the **Entity Outliner** or the viewport and its attached components show up in the **Entity Inspector**.

**To open the Entity Inspector**

1. From Lumberyard Editor, choose **Tools**, **Entity Inspector**.

1. In the viewport or the **Entity Outliner**, select an entity.

1. The **Entity Inspector** then surfaces the following:
   + **Name** – The entity's name. You're free to type a different one.
   + **Entity Icon** – A customizable icon that makes the entity easy to spot in the viewport.
   + **Status** – The entity's active state. At level start the entity can run active, sit inactive, or be active in editor mode only.
   + **Entity ID** – Whenever this entity ID turns up in a message, error, or assert, you can track the entity down by searching for the ID in the **Entity Outliner**.
   + The entity's attached components are listed below.

Put the **Entity Inspector** to work for the following:
+ Add components to entities
+ Modify component properties
+ Remove, copy, cut, and paste components
+ Set the entity status
+ Customize the entity icon
+ Pin an entity's inspector
+ Create your own help topic for your custom component

**Note**
For the full list of available components and what they do, see Component Reference. Each component header also carries a **Help** icon you can click to open that component's help topic.
