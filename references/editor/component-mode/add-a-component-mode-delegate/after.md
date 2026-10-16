# Step 2: Add a ComponentModeDelegate: [ After ]

<a id="source--after-"></a>

The code changes are below.

```
   #pragma once
     
   #include "EditorLightComponent.h"
     
   // BEGIN ADD
   #include <AzToolsFramework/ComponentMode/ComponentModeDelegate.h>
   // END ADD
     
   namespace LmbrCentral
   {
       /**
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
           // BEGIN ADD
           void Activate() override;
           void Deactivate() override;
           // END ADD
     
       protected:
           const char* GetLightTypeText() const override
           {
               return "Point Light";
           }
     
           // BEGIN ADD
           using ComponentModeDelegate = AzToolsFramework::ComponentModeFramework::ComponentModeDelegate;            
           ComponentModeDelegate m_componentModeDelegate; ///< Responsible for detecting ComponentMode activation
                                                          ///< and creating a concrete ComponentMode(s).
           /// END ADD
       };
   } // namespace LmbrCentral
```

------

Here, an `#include` brings in `ComponentModeDelegate.h`, and that's where you add the file as a member. The `using` declaration trims down how long the `m_componentDelegate` definition has to be. The revised file also gives the component `Activate` and `Deactivate` member functions.

1. Save the file.

With the `EditorPointLightComponent.h` file updated, your next task is to edit the `EditorPointLightComponent.cpp` implementation file.


Prerequisites: [owning Step 2: Add a ComponentModeDelegate context](before.md), [complete Component Mode workflow setup](before.md).
