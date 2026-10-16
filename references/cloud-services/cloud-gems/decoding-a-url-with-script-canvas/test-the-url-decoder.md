# Decoding a URL with Script Canvas: Step 3: Test the URL Decoder

<a id="source-step-3-test-the-url-decoder"></a>

With the graph built, attach it to an entity and run a test.

**To test the URL decoder**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](../../../scripting/script-canvas/script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built — for instance, **myurldecoder (Script Canvas)** — and then click **OK**.

1. Should the Lumberyard console window not yet be open, press **`** or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The decoded URL turns up in the console, as in the example below, where the relevant line is shown in bold.

```
   general.enter_game_mode
   Returned:
   (Found resource management based identity pool %s.) - us-east-1:guid
   (Found resource management based identity pool %s for authenticated access.) - us-east-1:guid
   (CloudCanvas) - Anonymous Credentials pulled successfully for identity pool us-east-1:guid.
   Disable Accelerators
   (Script Canvas) - http://www.example.com/page.html
   SetGlobalState 11->2 'LEVEL_LOAD_TEXTURES'->'RUNNING' 69.1 seconds
   general.exit_game_mode
```


Prerequisites: [owning section or bus context](add-nodes-to-decode-a-url.md).
