# Step 4



```
static const AZ::Crc32 s_resetPointLight = AZ_CRC("com.amazon.action.pointlight.reset") ;
 
AZStd::vector<AzToolsFramework::ActionOverride> EditorPointLightComponentMode::PopulateActionsImpl()
{
   return AZStd::vector<AzToolsFramework::ActionOverride>
   {
       AzToolsFramework::ActionOverride()
        .SetUri(s_resetPointLight)
        .SetKeySequence(QKeySequence(Qt::Key_R))
        .SetTitle("Reset")
        .SetTip("Reset all Point Light State")
        .SetEntityComponentIdPair(AZ::EntityComponentIdPair(GetEntityId(), GetComponentId()))
        .SetCallback([this]()
        {
            const AZ::EntityId entityId = GetEntityId();
  
            // ensure we record undo command for reset
            AzToolsFramework::ScopedUndoBatch undoBatch("Reset Point Light");
            AzToolsFramework::ScopedUndoBatch::MarkEntityDirty(entityId);
  
            EditorLightComponentRequestBus::Event(
                entityId, &EditorLightComponentRequests::SetPointMaxDistance, 1.0f);
  
            /// other set functions to return state to default...
  
            // refresh manipulators
            Refresh();
  
            // ensure property grid values are refreshed
            AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
                &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
                AzToolsFramework::Refresh_Values);
        })
   };
}
```


Prerequisites: [owning section or bus context](overview.md), [complete section setup and conditions](overview.md).
