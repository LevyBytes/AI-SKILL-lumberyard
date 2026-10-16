# Step 2

<a id="source-step-2-add-a-componentmodedelegate-editing-component-properties"></a> <a id="source-overview"></a> <a id="source-step-2-add-a-componentmodedelegate"></a> <a id="source-step-2-add-a-componentmodedelegate-1"></a> <a id="source--before-"></a>

To bring this capability to the **Point Light** component, you need to update the component so it can recognize when editing is meant to begin and take charge of creating a Component Mode. The way to do that is to add a new type, a `ComponentModeDelegate`, to the component you already have.

**To add a ComponentModeDelegate**

1. Browse to the `EditorPointLightComponent.h` file and open it in a text editor.

1. Add the `ComponentModeDelegate`.
**Example EditorPointLightComponent.h**

------
#### [ Before ]

```
   #pragma once
     
   #include "EditorLightComponent.h"
     
   namespace LmbrCentral
   {
       /*!
        * In-editor Point Light component.
        * Handles previewing and activating lights in the editor.
        */
       class EditorPointLightComponent
           : public EditorLightComponent
       {
       public:
           AZ_COMPONENT(EditorPointLightComponent, "{00818135-138D-42AD-8657-FF3FD38D9E7A}", AzToolsFramework::Components::EditorComponentBase);
     
           static void Reflect(AZ::ReflectContext* context);
     
           void Init() override;
     
       protected:
           const char* GetLightTypeText() const override
           {
               return "Point Light";
           }
       };
   } // namespace LmbrCentral
```

------
