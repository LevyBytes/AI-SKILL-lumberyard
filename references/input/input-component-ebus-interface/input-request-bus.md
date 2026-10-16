# Input Component EBus Interface: Input Request Bus

<a id="source-input-request-bus"></a>

Reach for the functions below on the input request bus interface to talk to the other components in your game.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| PushContext | Pushes a fresh context onto the stack, where it becomes the active one. | String | None | Yes |
| PopContext | Takes the top context off the input context stack. | None | None | Yes |
| PopAllContexts | Empties the context stack, leaving the active context as the empty string: `""` | None | Empty string | Yes |
| GetCurrentContext | Hands back the context sitting at the top of the stack. When the stack is empty, hands back: `""` | None | String | Yes |

**Example Input Contexts**
The **Input contexts** parameter lets you set which context asset binding is on hand. As an example, you can flip contexts so that an underwater character receives input events distinct from those on the ground.
For instance, on the **Input** component you might set **Input contexts** like an empty string, `"under water`", and `"run"`. Once you add a **Lua** component to the entity, you can name the various **Input contexts**, `"under water"`, and `"run"` within your Lua script.
What this means is that as your Lua script runs, it informs the **Input** component which context to apply.

```
local foo =
{
    Properties =
    {
        Context = {default = "", description = "A context to push onto the input stack. Like console, or UI, or turret, under water, etc."},
    }
}
  
function foo:OnActivate()
    -- by default the context is blank ""
    InputRequestBus.Broadcast.PushContext(self.Properties.Context) -- context stack is now 1)user defined property
    InputRequestBus.Broadcast.PushContext("under water") -- context stack is now 1)user defined property, 2) "under water"
    Debug.Log(InputRequestBus.Broadcast.GetCurrentContext()) -- prints "under water"
    InputRequestBus.Broadcast.PushContext("run") -- context stack is now 1)use defined property, 2) "under water", 3) "run"
    InputRequestBus.Broadcast.PopContext() -- context stack is now 1)user defined property, 2) "under water"
    InputRequestBus.Broadcast.PopAllContexts() -- context stack is now empty
end
  
return foo
```


Prerequisites: [owning section or bus context](input-event-notification-bus.md).
