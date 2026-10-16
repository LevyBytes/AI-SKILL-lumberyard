# Customizing EMotion FX Objects

<a id="source-customizing-emotion-fx-objects-customizing-state-machine-routing-with-sparse-motion-sets-simple-jacklocomotion-sample-using-math-nodes-"></a> <a id="source-overview"></a> <a id="source-customizing-emotion-fx-objects"></a> <a id="source-customizing-emotion-fx-objects-1"></a> <a id="source-registering-custom-objects"></a> <a id="source-implementing-animgraphobject-subclasses"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Registering object types of your own is supported through the EMotion FX API, including state machine nodes, blend tree nodes, transitions, and conditions. Those custom object types can live in your game code or in a custom gem. This hands you granular control over the Lumberyard animation system.

### Registering Custom Objects

Ahead of registering custom objects, activate the EMotion FX `SystemComponent` so the EMotion FX runtime initializes correctly. Then issue an EBus call to the `EMotionFXRequestBus::Events::RegisterAnimGraphObjectType` method. One way to be sure the EMotion FX runtime is up is to register your custom node from a component that declares a dependency on `EmotionFXAnimationService`. There's no need to instantiate the EMotion FX `SystemComponent` yourself or call `Activate` by hand; component dependencies handle those for you.

**To register your custom node**

1. In your custom gem or game project code, define your subclass of `EMotionFX::AnimGraphObject`.

1. Create a subclass of `AZ::Component`.

1. In your component's `GetDependentServices()` method, add the dependency to `EmotionFXAnimationService`:

```
   dependent.push_back(AZ_CRC("EmotionFXAnimationService", 0x3f8a6369));
```

1. In your component's `Activate()` method, register your node type:

```
   EmotionFXAnimation::EMotionFXRequestBus::Broadcast(
     &EmotionFXAnimation::EMotionFXRequestBus::Events::RegisterAnimGraphNodeType,
       MyCustomNode::Create(nullptr)
   );
```

### Implementing AnimGraphObject Subclasses

For every object in the animation graph, `AnimGraphObject` is the base class. Its base-class constructor is protected; rather than constructing objects directly, you instantiate them with the `Create()` method. To spin up further instances, the Lumberyard animation system (EMotion FX) takes an existing `AnimGraphObject` and invokes its `Clone()` method.

Every `AnimGraphObject` subclass owns a unique type ID, which handles serializing an object to and unserializing it from an `.animgraph` file. To declare an object's type ID, you use a public anonymous enum carrying a `TYPE_ID` member.

In implementing an `AnimGraphObject` subclass, you must define the following methods:

| Method | Description |
| --- | --- |
| uint32 GetBaseType() const | Names the object's base type. There are three base types: nodes, transitions, and conditions. |
| const char* GetTypeString() const | Supplies the object type name in string form. |
| const char* GetPaletteName() const | Supplies the name shown to the user in the UI. |
| AnimGraphObject::ECategory GetPaletteCategory() const | Names where in the UI palette or tab the object belongs. |
| AnimGraphObject* Clone(AnimGraph* animGraph) | Builds a new instance of the same object type, with the clone's animation graph set to animGraph. |
| AnimGraphObjectData* CreateObjectData() | Builds a new AnimGraphObjectData instance. This stands for the data unique to each type of node within an AnimGraphInstance. |
