# Using the Audio Controls Editor: Using the Audio Controls Editor

<a id="source-using-the-audio-controls-editor"></a> <a id="source-using-the-audio-controls-editor-1"></a>

Whatever actions, events, and parameters your game has to hand off to the audio system are carried there by Audio Translation Layer (ATL) controls. Inside whichever middleware you picked (Wwise or Wwise LTX), each ATL control maps to one or more of that middleware's own controls. Authoring those controls, and forging the links that bind the ATL side to the middleware side, is what the **Audio Controls Editor** is for.

**To open the Audio Controls Editor**
+ From Lumberyard Editor, follow the **Tools**, **Other**, **Audio Controls Editor** menu path.

The **Audio Controls Editor** breaks down into three areas:

1. [ATL Controls Pane](atl-controls-pane.md) – A hierarchical listing of the controls that already exist in your project. Which kind each control is gets signalled by its icon.

1. [Inspector Pane](inspector-pane.md) – Surfaces the properties of whatever control you have highlighted over in the **ATL Controls** pane.

1. [Wwise Controls Pane](wwise-controls-pane.md) – The controls authored within the middleware application itself, such as Wwise or the Wwise LTX Authoring Tool.
