# Step 3: Write a New Component Mode: Step 3: Write a New Component Mode

<a id="source-step-3-write-a-new-component-mode"></a> <a id="source-step-3-write-a-new-component-mode-1"></a>

With the header and implementation files already revised, the next walkthrough covers authoring a fresh Component Mode. The entry point for that work is a `EditorPointLightComponentMode.h` file, which serves as the Component Mode interface.

**To write a new Component Mode**

1. Open the `lumberyard_version\dev\Gems\LmbrCentral\Code\Source\Rendering` directory.

1. Using any text editor, add a new file named `EditorPointLightComponentMode.h`.

1. Paste in the code below. Pulling in `EditorBaseComponentMode.h` is what lets your class derive from `EditorBaseComponentMode`.

```
   #include <AzToolsFramework/ComponentMode/EditorBaseComponentMode.h>
```

1. Every Component Mode is required to derive from `EditorBaseComponentMode`, so confirm that inheritance.

```
   : public AzToolsFramework::ComponentModeFramework::EditorBaseComponentMode
```

1. Add the following to override the `Refresh` function on `EditorBaseComponentMode`.

```
   // EditorBaseComponentMode
   void Refresh() override;
```

Whenever an undo or redo occurs, `Refresh` runs so the Component Mode mirrors the component's present state. As an illustration, manipulator placement has to be recomputed once an action is undone or redone.
**Note**
Keep the `EditorBaseComponentMode` interface deliberately minimal. Take on only the pieces your code actually requires.

1. Declare a manipulator that edits a particular property on the component. Because this example relies on `LinearManipulator`, you can drag a point along one chosen axis.

```
   AZStd::shared_ptr<AzToolsFramework::LinearManipulator> m_pointMaxDistanceManipulator; ///< Manipulator for point max distance property.
```
**Note**
The `ManipulatorManager` expects an `AZStd::shared_ptr` to own the lifetime of the `LinearManipulator` property, so use one.
While this walkthrough sticks to the `LinearManipulator` property alone, other choices exist. Two-axis editing comes from the `PlanarManipulator`, and the `AngularManipulator` handles rotation of a value. Aggregate options such as `TranslationManipulators` and `RotationManipulators` are also available. Deriving from `BaseManipulator` lets you author and extend custom manipulators, though that route is advanced and generally discouraged, since tailoring the callbacks on the stock manipulators usually covers what you need.

1. Save your file.
**Example EditorPointLightComponentMode.h**

The result should resemble the listing below. Notice the light interface.

```
   #pragma once
    
   #include <AzToolsFramework/ComponentMode/EditorBaseComponentMode.h>
    
   namespace AzToolsFramework
   {
       class LinearManipulator;
   }
    
   namespace LmbrCentral
   {
       class EditorPointLightComponentMode
           : public AzToolsFramework::ComponentModeFramework::EditorBaseComponentMode
       {
       public:
           EditorPointLightComponentMode(
               const AZ::EntityComponentIdPair& entityComponentIdPair, AZ::Uuid componentType);
           ~EditorPointLightComponentMode();
    
           // EditorBaseComponentMode
           void Refresh() override;
       private:
           AZStd::shared_ptr<AzToolsFramework::LinearManipulator> m_pointMaxDistanceManipulator; /// Manipulator for point max distance property.
       };
   } // namespace LmbrCentral
```
