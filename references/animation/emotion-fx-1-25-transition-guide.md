# EMotion FX transition guide version 1\.25

<a id="source-emotion-fx-transition-guide-version-1-25-enable-volumetric-scattering-fbx-settings-actor-export-customize-fbx-asset-export-with-fbx-settings-"></a> <a id="source-overview"></a> <a id="source-emotion-fx-transition-guide-version-125"></a> <a id="source-emotion-fx-transition-guide-version-125-1"></a> <a id="source-changes-and-using-unique-datas-in-custom-nodes"></a> <a id="source-accessing-unique-datas-from-within-a-custom-node"></a> <a id="source-port-an-existing-custom-node-to-version-125"></a>

With Lumberyard 1.25, anim graphs gain deferred initialization of their unique datas. Instead of allocating every unique data for the entire anim graph up front, the engine holds off until each object is first used. So, on a transition into some state, the target transition's unique data gets allocated and initialized just before that transition begins to blend. The result is shorter instantiation time and quicker spawning of new characters running an anim graph, with the gain scaling up alongside the size of the anim graph.

### Changes and using unique datas in custom nodes
+ The whole anim graph no longer has its unique datas pre-allocated.
+ A unique data is now created on demand, requested through `AnimGraphInstance::FindOrCreateUniqueData()`.
+ Anything shared between characters that run the same anim graph should live as a member of the anim graph node — the name of the joint a look-at node targets, for instance.
+ Per-instance data belongs in the node's unique data class. An example is the concrete joint index derived from the joint name on the node, since anim graphs can be reused across characters whose skeletons differ.
+ `UniqueData::Update()` is where shared data gets read and arranged for efficient use on the character instance. For instance, this is where the joint index for a particular character instance would be resolved from the shared joint name.
+ `Update()` runs whenever the unique data is invalidated and then requested through `AnimGraphInstance::FindOrCreateUniqueData()`.
+ Picking a new joint name in the UI invalidates the unique datas across every active anim graph instance and triggers `Update()` so all the joint indices refresh.
+ A freshly created unique data starts out invalidated and refreshes itself automatically ahead of its first use.

### Accessing unique datas from within a custom node

Unique datas can be reached two ways:
+ `AnimGraphInstance::FindOrCreateUniqueData():`

Call `AnimGraphInstance::FindOrCreateUniqueData():` from your node's `Update()`, `TopDownUpdate()`, `PostUpdate()` or `Output()` functions. Doing so guarantees current unique data: if none exists yet it is created and initialized, and if one already exists you get its pointer. Should the unique data be invalidated at request time, `UniqueData::Update()` fires on its own. The object you get back is valid and up to date in every respect.
+ `AnimGraphInstance::GetUniqueObjectData():`

Call `AnimGraphInstance::GetUniqueObjectData():` to reach a node's unique data directly. A `nullptr` comes back when the unique data isn't there. The unique data could also be stale or invalidated. Because creating or refreshing the unique data isn't needed when the node hasn't run yet, `AnimGraphInstance::GetUniqueObjectData():` is suited to the `Rewind()` method.

### Port an existing custom node to version 1.25

1. Drop the `mMustUpdate` flag from the unique data if you relied on it to skip expensive work when shared data changed (a picked joint in the LookAtNode, for example).

1. Drop the `mIsValid` flag from the unique data and rely instead on the `m_hasError` error flag from the base `AnimGraphObjectData`.
**Note**
When the error flag needs to propagate up or down the hierarchy, avoid checking and setting it inside `UniqueData::Update()`. Call `AnimGraphNode::SetHasError()` within the node instead, which populates the update flag for you.

1. If you call `AnimGraphNode::SetHasError()`, note that its first parameter is now a unique data pointer rather than an anim graph instance, done for performance.

1. Provide an override of `AnimGraphObject::CreateUniqueData()` on your custom node that returns a freshly allocated node-specific unique data. Without exception, this method must always hand back a newly allocated unique data.

```
   AnimGraphObjectData* CreateUniqueData(AnimGraphInstance* animGraphInstance) override { return aznew UniqueData(this, animGraphInstance); }
```

1. Delete `YourCustomNode::UpdateUniqueData()` and relocate whatever it did into `UniqueData::Update()`.
**Note**
Checking for `mMustUpdate` is no longer necessary, since that flag went away back in step 1.
You also don't have to call `UniqueData::Update()` by hand inside any runtime method — `Update()`, `PostUpdate()`, `Output()`. The unique data is current every time you fetch it with `AnimGraphInstance::FindOrCreateUniqueData()`.
Should you need the node itself, reach it with this code inside your unique data's `Update()` method:

```
     YourCustomNode* customNode = azdynamic_cast<YourCustomNode*>(mObject);
     AZ_Assert(customNode, "Unique data linked to incorrect node type.");
```


1. Be sure to invoke `YourCustomNode::Reinit` whenever a UI element change ought to invalidate the unique datas. The way to wire this is: `->Attribute(AZ::Edit::Attributes::ChangeNotify, &YourCustomNode::Reinit)`

1. By default, `AnimGraphObject::Reinit()` invalidates the unique datas of every existing anim graph object for the object it's called on. Only override `Reinit()` when you have extra work to do, and remember to call the base class `Reinit()`. If invalidating the node's own unique data is all you need, just remove `Reinit()` from your custom node.
