# Using AZStd::any: Using AZStd::any

<a id="source-using-azstdany"></a>

Any Lua primitive other than tables can be handed to a bus or function that accepts `AZStd::any` as a parameter (`GameplayNotificationBus::OnEventBegin`, for example). Types reflected from C++ are fair game too (vectors or `EntityId` values, for instance). Passing a value as an `any` requires no special syntax—just call the bus or function.

The following example shows the use of `AZStd::any`.

```
GameplayNotificationBus.Broadcast.OnEventBegin(self.eventId, "The value I'd like to pass to the handler")
```
