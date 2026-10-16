# Step 3: Write a New Component Mode: Manipulator views and complete setup example



1. Set up the `ManipulatorView`.

A manipulator's behavior is kept separate from its viewport appearance. As a result, one `LinearManipulator` might render as a line, a cone, a cube, or a screen-aligned quad. Multiple views are supported by `LinearManipulator`, which pairs well with the classic `TranslationManipulator`. For each axis, you can draw a line plus a cone (an arrow) to depict the `LinearManipulator`.

1. Build an `AZStd::vector` holding the views along with a `QuadBillboardView` that defines the shape's color and dimensions.

1. Attach the new `views` onto the manipulator itself by calling `SetViews`.
**Example**

```
   const AZ::Color manipulatorColor(0.3f, 0.3f, 0.3f, 1.0f);
   const float manipulatorSize = 0.05f;
   
   AzToolsFramework::ManipulatorViews views;
   views.emplace_back(AzToolsFramework::CreateManipulatorViewQuadBillboard(manipulatorColor, manipulatorSize));
   m_pointMaxDistanceManipulator->SetViews(AZStd::move(views));
```

1. Save the file.
**Example**

So far your code should look like this.

```
   // EditorPointLightComponentMode::EditorPointLightComponentMode()
   AZ::Transform worldFromLocal = AZ::Transform::CreateIdentity();
   AZ::TransformBus::EventResult(
       worldFromLocal, GetEntityId(), &AZ::TransformInterface::GetWorldTM);
   
   m_pointMaxDistanceManipulator = AzToolsFramework::LinearManipulator::MakeShared>(worldFromLocal);
   m_pointMaxDistanceManipulator->AddEntityId(GetEntityId());
   m_pointMaxDistanceManipulator->SetAxis(AZ::Vector3::CreateAxisX());
   
   // Refresh(); inlined/expanded
   float currentMaxDistance = 0.0f;
   EditorLightComponentRequestBus::EventResult(
       currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);
   
   m_pointMaxDistanceManipulator->SetLocalTransform(
       AZ::Transform::CreateTranslation(AZ::Vector3::CreateAxisX() * currentMaxDistance));
   
   const AZ::Color manipulatorColor(0.3f, 0.3f, 0.3f, 1.0f);
   const float manipulatorSize = 0.05f;
   
   AzToolsFramework::ManipulatorViews views;
   views.emplace_back(AzToolsFramework::CreateManipulatorViewQuadBillboard(manipulatorColor, manipulatorSize));
   m_pointMaxDistanceManipulator->SetViews(AZStd::move(views));
```


Prerequisites: [owning Step 3: Write a New Component Mode context](overview.md), [complete Component Mode workflow setup](overview.md).
