# Managing Particle Libraries: Managing Particle Libraries

<a id="source-managing-particle-libraries"></a> <a id="source-managing-particle-libraries-1"></a>

A particle library is an `.xml` asset that stores the data for all of the library's effects. Those `.xml` files live under the `\game_project_name\libs\particles` directory.

Adding and managing particle libraries happens through the **Particle Editor**. To rename a library asset, duplicate and rename a library from within the **Particle Editor**. Leave the base `.xml` file's name alone — changing it can damage the entities across your levels.

**Multiple selection**
Hold **Ctrl** or **Shift** to pick several emitters at once. They can come from different libraries. You can then do any of the following:
**Copy** – Copies the chosen item. Copy several items and they become children of whatever item you paste them onto.
**Delete** – Removes every selected emitter.
**Group** – Bundles the selected items that share a parent. Pick the emitters you want grouped and press **Ctrl+G**. As an alternative, right-click the chosen emitters and pick **Group**.
While several items are selected, any hot keys you use apply to all of them.

**Drag and drop**
Move emitters out of any library into a chosen one by dropping them on the library name. Within a single library, you can likewise drop an emitter onto a different parent.

**Search**
Enter a query in the **Libraries** panel search box and results appear right away. The arrow icon on the left recalls your previous search results.

**Level library (Deprecated)**
Updates to the level library have stopped. Even so, you can still bring in particle data stored in level files made with Lumberyard 1.8 or older. To do it, open a level, and inside the **Particle Editor** pick **File**, **Import Level Library**. The data lands in a project particle library beneath the `\game_project_name\libs\particles` directory.
After that, we recommend repointing every entity that referenced the level library emitters at this freshly made library.

**Topics**
+ Adding Particle Libraries
+ Importing Particle Libraries
+ Saving Particle Libraries
+ Using Particle Libraries
