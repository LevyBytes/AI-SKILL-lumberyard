# Adding Lua Scripts to Component Entities: Adding Lua Scripts to Component Entities

<a id="source-adding-lua-scripts-to-component-entities"></a> <a id="source-adding-lua-scripts-to-component-entities-1"></a>

With the **Lua Script** component, Lumberyard gives you a straightforward way to attach scripting behavior to your game entities. Here is how to do that from Lumberyard Editor.

**To add a Lua script to a component entity in Lumberyard Editor**

1. Bring up the **Entity Inspector** view pane, then pick the entity out in the viewport.

1. Choose **Add Component**, then go to **Scripting**, **Lua Script**.
Illustration: Click Add Component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-intro-add-script-to-component.md)).

1. Move down to the **Scripting** section and choose **Lua Script**.
Illustration: Click Lua Script ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-intro-add-script-to-component.md)).

1. The inspector now shows a **Lua Script** component. With the file selection button (**...**), browse the file hierarchy and pick the Lua script you intend to use.
Illustration: Lua Script component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-intro-add-script-to-component.md)).

Point this at either a `.lua` file, which is the original in plain text, or a `.luac` file, a precompiled build of the script; behavior should match either way. Favor the precompiled form, since it loads quicker and tends to be smaller. That said, fall back to `.lua` files whenever you hit trouble.

1. With the script loaded, click **Edit Script** (**{}**) to open the Lua IDE and edit your script.
