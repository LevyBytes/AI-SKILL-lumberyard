# Inspector Pane: Inspector Pane

<a id="source-inspector-pane"></a> <a id="source-inspector-pane-1"></a>

The **Inspector** pane is where the properties of the control you highlighted back in the **ATL Controls** pane become editable. From here you can rename the control's **Name**, choose a **Scope**, and revise its **Connected Controls**.

Illustration: Modify controls in the Inspector pane of the Audio Controls Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-atl-editor-inspector.md)).

Each property you're able to edit from the **Inspector** pane is described in the table that follows.

**Inspector Properties**

| Property | Description |
| --- | --- |
| Name | The control's name; renaming happens over in the **ATL Controls** pane. |
| Scope | A control can be scoped either globally or to a single level. Give it a global scope and it persists for the whole game session, used in the current level or not. Pin the scope to one specific level instead, and the control lives only while that level is loaded. The latter eases pressure on low-memory hardware, since controls load solely in the levels that call for them. |
| Auto Load | Preloads only. Switch on **Auto Load** and whatever this control preloads becomes reference counted, so a single shared copy covers every user instead of one apiece. |
| Preloaded Soundbanks | Preloads only. A preload's soundbanks can differ from one platform to the next. Sort soundbanks into separate groups, then over in the **Platforms** field pick which group loads for each platform you target. |
| Platforms | Preloads only. This is where you nominate which soundbank group loads per platform, and one group can serve several platforms at once. |
| Connected Controls | Houses the middleware controls that are wired to your control. |

**Note**
The **Auto Load**, **Preloaded Soundbanks**, and **Platforms** properties show up only for a control that happens to be a **Preload**.
