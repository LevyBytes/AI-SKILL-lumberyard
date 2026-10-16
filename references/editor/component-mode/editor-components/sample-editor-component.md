# Editor Components: Editor Components, Sample Editor Component, Editor Component and Runtime Component Differences, Base Classes

<a id="source-editor-components"></a> <a id="source-editor-components-1"></a> <a id="source-sample-editor-component"></a> <a id="source-editor-component-and-runtime-component-differences"></a> <a id="source-base-classes"></a>

A number of Lumberyard components come split into separate `editor` and `runtime` versions. It is the editor version that runs inside the editor. The runtime version takes over for level playback, whether in game or within the editor once you hit **Ctrl+G** or click the **AI/Physics** button under the viewport. By splitting them this way, Lumberyard keeps tools-specific code and data apart from the slimmer runtime component data. As a rule, runtime game components have no need of editor counterparts. Components only rarely have to be fully live during editing. The light and mesh components break this rule, since they have to act the same at edit time as they do at run time.

Runtime components fully support `EditContext` reflection. Only at edit time are editor components active. When Lumberyard handles a level or dynamic slice at run time, it substitutes the runtime equivalents of editor components. Pulling from the `EditContext` of a runtime component is normally enough to deliver a rich editing experience.

**Important**
Editor components are optional. You only need an editor component when one of these holds true:
Your component has to be fully live at edit time. Here, edit time means ordinary editing mode; the runtime components handle **AI/Physics** mode and gameplay (**Ctrl+G**).
You have to fold in special tools functionality for your component that you compile into your editor binaries alone.
Your component does its job purely in the editor and ships no runtime component (for example, a component that drives selection logic).

### Sample Editor Component

A sample editor component is shown in the code below.

```
/* Include the following headers:
 * EditorComponentBase.h - the editor component base class. Derive from
 * this class to create a component to use in the editor that is the 
 * counterpart of the version of the component that is used during runtime. 
 * EntityDebugDisplayBus.h - provides a debug draw API to be used by components. 
 * EditorVisibilityBus.h - controls whether an entity is shown or hidden in the editor 
 * MyComponent.h - header file for the runtime version of the component. 
*/
#include <AzToolsFramework/ToolsComponents/EditorComponentBase.h>
#include <AzToolsFramework/ToolsComponents/EditorVisibilityBus.h>
#include <AzFramework/Entity/EntityDebugDisplayBus.h>
#include <MyComponent.h>

class MyEditorComponent 
      : public AzToolsFramework::Components::EditorComponentBase
      , private AzFramework::EntityDebugDisplayEventBus::Handler
{
public:
      AZ_EDITOR_COMPONENT(MyEditorComponent, "{5034A7F3-63DB-4298-83AA-915AB23EFEA0}");
      
      // Perform reflection for this component. The context parameter is the reflection context.
      static void Reflect(AZ::ReflectContext* context);
 
      // AZ::Component interface implementation.
      void Init() override;
      void Activate() override;
      void Deactivate() override;

    
      // AzFramework::EntityDebugDisplayEventBus implementation.
      void DisplayEntityViewport(const AzFramework::ViewportInfo& viewportInfo, AzFramework::DebugDisplayRequests& debugDisplay) override;
 
      // Optional functions for defining provided and dependent services.
      static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided);
      static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent);
      static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required);
      static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible);
      
      // Faciliate the translation of an editor component into a runtime component.
      void BuildGameEntity(AZ::Entity* gameEntity) override;
      
};
```

### Editor Component and Runtime Component Differences

An editor component's code closely mirrors a runtime component's code. The sections that follow call out where they diverge. Treat editor component code as identical to runtime component code apart from the differences noted. For more information, see [Creating a Component](../../../components/creating-a-component/component-example.md).

### Base Classes

Somewhere up its inheritance chain, every editor component carries the `AzToolsFramework::Components::EditorComponentBase` class. A component that has to render edit-time visuals must act as a handler on the `AzFramework::EntityDebugDisplayEventBus::Handler` bus, as shown below.

```
#include <AzToolsFramework/ToolsComponents/EditorComponentBase.h>
#include <AzFramework/Entity/EntityDebugDisplayBus.h>
... 
class MyComponent 
      : public AzToolsFramework::Components::EditorComponentBase
      , private AzFramework::EntityDebugDisplayEventBus::Handler
```
