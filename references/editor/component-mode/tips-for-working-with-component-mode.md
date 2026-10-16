# Tips for Working with Component Mode: Tips for Working with Component Mode, Additional Input Handling, Additional Drawing

<a id="source-tips-for-working-with-component-mode"></a> <a id="source-tips-for-working-with-component-mode-1"></a> <a id="source-additional-input-handling"></a> <a id="source-additional-drawing"></a>

What follows are a few pointers on wiring a Component Mode into a component of yours.

### Additional Input Handling

Should you want mouse events handled in some particular way (beyond what manipulators give you, say), override `HandleMouseInteraction` — it lives on the `EditorBaseComponentMode` class, which the `ComponentModeRequestBus` declares.

Each time a mouse event occurs, the `HandleMouseInteraction` function fires. Passed in as its argument, the `MouseInteractionEvent` holds details like the mouse pick ray, the screen-space position, and which buttons and modifier keys are down.

```
// EditorBaseComponentMode
void Refresh() override;
bool HandleMouseInteraction(
    const AzToolsFramework::ViewportInteraction::MouseInteractionEvent& mouseInteraction) override;
```

### Additional Drawing

To add extra debug drawing during Component Mode, implement `AzFramework::EntityDebugDisplayEventBus` and then override `DisplayEntityViewport`. Don't forget to connect the `EntityDebugDisplayEventBus` in the Component Mode constructor and to disconnect it in the destructor.

That's useful whenever you need supplementary drawing for an entity and its components.

**Note**
Since `EntityId` is the only thing the `EntityDebugDisplayEventBus` is addressed by, you may run into trouble when a single entity hosts several components of the same type.

Here's an example of the `.h` file.

```
// EditorPointLightComponentMode.h
// AzFramework::EntityDebugDisplayEventBus
void DisplayEntityViewport(
    const AzFramework::ViewportInfo& viewportInfo,
    AzFramework::DebugDisplayRequests& debugDisplay) override;
```

And here's an example of the implementation `.cpp` file.

```
// EditorPointLightComponentMode.cpp
EditorPointLightComponentMode::EditorPointLightComponentMode(
    const AZ::EntityComponentIdPair& entityComponentIdPair, AZ::Uuid componentType)
    : EditorBaseComponentMode(entityComponentIdPair, componentType)
{
    ...
    AzFramework::EntityDebugDisplayEventBus::Handler::BusConnect(GetEntityId());
}

    EditorPointLightComponentMode::~EditorPointLightComponentMode()
{
    AzFramework::EntityDebugDisplayEventBus::Handler::BusDisconnect();
    ...
}

void EditorPointLightComponentMode::DisplayEntityViewport(
    const AzFramework::ViewportInfo& /*viewportInfo*/,
    AzFramework::DebugDisplayRequests& debugDisplay)
{
    ...
}
```
