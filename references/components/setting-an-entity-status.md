# Setting an Entity Status: Setting an Entity Status

<a id="source-setting-an-entity-status"></a> <a id="source-setting-an-entity-status-1"></a>

Out of the box, an entity comes up active in a level. While building a game, you can instead have an entity stay inactive until something — a script, a player action, or similar — switches it on. There's also an editor-only setting, handy when you want an entity disabled during gameplay or you're making test entities or visual notes for whoever is working in your game.

**To set an entity's status**

1. From the **Entity Outliner** or the viewport, select an entity.

1. In the **Entity Inspector**, open the **Status** drop-down menu and pick one of these:
   + **Start active** – the entity runs from the moment the level loads.
   + **Start inactive** – the entity sits idle as the level loads.
   + **Editor only** – the entity comes alive solely in editor mode.

1. After you mark an entity **Start Inactive** or **Editor only**, select it to read its status in the **Entity Outliner** and the viewport.
**Example Start Inactive**

An inactive entity carries a strikethrough icon, and inactive text shows up in the viewport.
**Example Editor only**

An editor-only entity has an unshaded icon, and editor-only text shows up in the viewport.
