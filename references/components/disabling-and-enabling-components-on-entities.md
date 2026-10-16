# Disabling and Enabling Components on Entities: Disabling and Enabling Components on Entities

<a id="source-disabling-and-enabling-components-on-entities"></a> <a id="source-disabling-and-enabling-components-on-entities-1"></a>

Once components have been added to entities, you're free to switch them off and on whenever it suits you. That makes it easier to observe how different components interact with the entity. Say you build an entity and give it the **Area Light**, **Environment Probe**, and **Point Light** components — you can then watch how those various light components play against the entity.

Turn off whichever components you don't need and bring them back later. A disabled component is read only: it neither activates, raises warnings, nor ships with game data.

**To disable and enable components**

1. From the **Entity Outliner**, pick the entity you want.

1. Over in the **Entity Inspector**, beneath **Add Component**, right-click the component tied to the entity.

1. Pick **Disable component** to switch the component off.
(Figure: You can disable a component on an entity.)

A disabled component shows up dimmed and striped.
(Figure: component disabled)

1. Bring a disabled component back by right-clicking it and picking **Enable component**.
(Figure: You can re-enable a disabled component.)
