# Component Entity Lua Api Reference (part 4)

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

**Syntax**

```
void OnShapeChanged(ShapeChangeReasons changeReason)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| changeReason | ShapeChangeReasons | Tells listeners why the shape changed (a transform change, or the shape's dimensions being adjusted). |

### SphereShapeComponentRequestsBus

The services that the Sphere Shape Component supplies

### GetSphereConfiguration

Fetches the sphere configuration.

**Syntax**

```
SphereShapeConfiguration GetSphereConfiguration()
```

**Returns:** The sphere configuration.

**Return Type:** `SphereShapeConfiguration`

**Default Return:** `SphereShapeConfiguration`()

### SetRadius

Applies the given radius to the sphere shape component.

**Syntax**

```
void SetRadius(float newRadius)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newRadius | float | The radius for the sphere shape. |

### EntityBus

Sends out the events particular to a single entity.

### OnEntityActivated

Signals that the entity has finished activating. Should the entity already be active when a handler connects to the bus, the `OnEntityActivated` event is delivered right away.

**Syntax**

```
void OnEntityActivated(const AZ::EntityId&)
```

### OnEntityDeactivated

Signals that the entity is on the verge of being deactivated.

**Syntax**

```
void OnEntityDeactivated(const AZ::EntityId&)
```

### TickBus

Tick events run on the primary game thread or the component thread.

**Note**
Warning: In most situations, adding a mutex to the tick bus hurts performance.

### OnTick

Reports the delta time, where the delta from the prior tick (in seconds) and the time point is given as its absolute value.

**Syntax**

```
void OnTick(float deltaTime, ScriptTimePoint time)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| deltaTime | float | The most recent span between ticks. |
| time | ScriptTimePoint | The moment of the current tick. |

### TickRequestBus

Use this bus to request the frame time or to read the current time in seconds.

### GetTickDeltaTime

Fetches the most recent span between ticks.

**Syntax**

```
float GetTickDeltaTime()
```

**Returns:** The most recent span between ticks.

**Return Type:** `float`

**Default Return:** `0.f`

### GetTimeAtCurrentTick

Fetches the current tick's time in seconds.

**Syntax**

```
ScriptTimePoint GetTimeAtCurrentTick()
```

**Returns:** The current tick's time in seconds.

**Return Type:** `ScriptTimePoint`

**Default Return:** `ScriptTimePoint`()

### TransformNotificationBus

This EBus listens for changes to a transform.

### OnTransformChanged

Signals that the entity's local transform has changed. Any update to the local transform necessarily means the world transform changes too.

**Syntax**

```
void OnTransformChanged(const Transform& local, const Transform& world)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| local | Transform | The entity's local transform. |
| world | Transform | The world transform. |

### OnParentChanged

Signals that an entity's parent has changed. If either the prior or the new parent is invalid, that invalid `EntityId` equals `InvalidEntityId`.

**Syntax**

```
void OnParentChanged(EntityId oldParent, EntityId newParent)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| oldParent | EntityId | The entity ID belonging to the prior parent. |
| newParent | EntityId | The entity ID belonging to the new parent. |

### GameEntityContextRequestBus

This EBus interface issues requests to the game entity context component.

### DestroyGameEntity

Removes an entity. It is deactivated at once and removed on the following tick.

**Syntax**

```
void DestroyGameEntity(const AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId | The ID of the entity to remove. |

### DestroyGameEntityAndDescendants

Removes an entity together with all of its descendants; the entity and its descendants deactivate at once and are removed on the following tick.

**Syntax**

```
void DestroyGameEntityAndDescendants(AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId | The ID of the entity to remove. Its descendants are removed as well. |

### ActivateGameEntity

Activates the entity identified by the given ID.

**Syntax**

```
void ActivateGameEntity(AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId | The ID of the entity to activate. |

### DeactivateGameEntity

Deactivates the entity identified by the given ID.

**Syntax**

```
void DeactivateGameEntity(AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId | The ID of the entity to deactivate. |

### DestroySliceByEntity

Removes the slice instance holding the entity with the given ID.

**Syntax**

```
bool DestroySliceByEntity(AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId |  |

**Returns**: `true` when the slice instance was removed successfully.

**Return Type:** `bool`

**Default Return:** `false`

### RandomManagerBus

Supplies routines for generating random numbers.

### RandomFloat

Produces a random float.

**Syntax**

```
float RandomFloat()
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | AZStd::string | The tag. |

**Returns:** A random value drawn from [0.0f, 1.0f).

**Return Type:** `float`

**Default Return:** `0.0f`

### RandomBool

Produces a random Boolean.

**Syntax**

```
bool RandomBool(const AZStd::string& tag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | AZStd::string | The tag. |

**Returns:** A random Boolean.

**Return Type:** `bool`

**Default Return:** `false`

### RandomInt

Produces a random unsigned integer.

**Syntax**

```
unsigned int RandomInt(const AZStd::string& tag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | AZStd::string | The tag. |

**Returns:** A random unsigned integer.

**Return Type:** `unsigned int`

**Default Return:** `0`

### RandomInRange

Produces a random unsigned integer that falls inside a given range.

**Syntax**

```
unsigned int RandomInRange(const AZStd::string& tag, unsigned int min, unsigned int max)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | AZStd::string | The tag. |
| min | unsigned int | The smallest value that may come back. |
| max | unsigned int | The largest value that may come back. |

**Returns:** A random unsigned integer that falls inside the given range.

**Return Type:** `unsigned int`

**Default Return:** `0`

### CameraRequestBus

Exposes camera properties and services for use.

### GetFov

Fetches the camera's field of view, expressed in degrees

**Syntax**

```
float GetFOV()
```

**Returns:** The camera's field of view, given as a float.

**Return Type:** `float`

**Default Return:** `s_defaultFoV`

### GetNearClipDistance

Fetches, in meters, how far the camera sits from the near clip plane.

**Syntax**

```
float GetNearClipDistance()
```

**Returns:** How far the camera sits from the near clip plane, given as a float in meters.

**Return Type:** `float`

**Default Return:** s_`defaultNearPlaneDistance`

### GetFarClipDistance

Fetches, in meters, how far the camera sits from the far clip plane.

**Syntax**

```
float GetFarClipDistance()
```

**Returns:** How far the camera sits from the far clip plane, given as a float in meters.

**Return Type:** `float`

**Default Return:** s_`defaultFarClipPlaneDistance`

### GetFrustumWidth

Fetches the width of the camera frustum.

**Syntax**

```
float GetFrustumWidth()
```

**Returns:** The camera frustum's width, given as a float.

**Return Type:** `float`

**Default Return:** s_`defaultFrustumDimension`

### GetFrustumHeight

Fetches the height of the camera frustum.

**Syntax**

```
float GetFrustumHeight()
```

**Returns:** The camera frustum's height, given as a float.

**Return Type:** `float`

**Default Return:** s_`defaultFrustumDimension`

### SetFov

Sets the camera's field of view, expressed in degrees.

**Syntax**

```
void SetFov(float fov)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| fov | float | The field of view in degrees. Valid values satisfy 0 < fov < 180. |

### SetNearClipDistance

Places the near clip plane at the given distance, in meters, away from the camera.

**Syntax**

```
void SetNearClipDistance(float nearClipDistance)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| nearClipDistance | float | The distance, in meters, away from the camera. Keep it small, yet above 0. |

### SetFarClipDistance

Places the far clip plane at the given distance, in meters, away from the camera.

**Syntax**

```
void SetFarClipDistance(float farClipDistance)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| farClipDistance | float | The distance, in meters, away from the camera. |

### SetFrustumWidth

Sets the width of the camera frustum.

**Syntax**

```
void SetFrustumWidth(float width)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| width | float | The camera frustum's width. |

### SetFrustumHeight

Sets the height of the camera frustum.

**Syntax**

```
void SetFrustumHeight(float height)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| height | float | The camera frustum's height. |

### MakeActiveView

Switches the active view to this camera.

**Syntax**

```
void MakeActiveView()
```

### HttpClientComponentNotificationBus

Handles the events for Http requests.

### OnHttpRequestSuccess

Signals that an HTTP request went through successfully.

**Syntax**

```
void OnHttpRequestSuccess(int responseCode, AZStd::string responseBody)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| responseCode | int | The response code. |
| responseBody | AZStd::string | The response's body. |

### OnHttpRequestFailure

Dispatched whenever an HTTP request did not succeed.

**Syntax**

```
void OnHttpRequestFailure(int responseCode)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| responseCode | int | The response code. |

### HttpClientComponentRequestBus

Supplies the services for issuing HTTP requests.

### MakeHttpRequest

Issues an HTTP request.

**Syntax**

```
void MakeHttpRequest(AZStd::string url, AZStd::string method, AZStd::string jsonBody)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| url | AZStd::string | The URL being requested. |
| method | AZStd::string | Which HTTP method the request uses. |
| jsonBody | AZStd::string | The request's JSON body. |

### HMDDeviceRequestBus

The HMD device bus that talks to the rest of the engine. Each device the engine supports resides in its own Gem and backs this bus. A device folds the underlying SDK into one object so the rest of the system can use it easily. Every device that gets created should register itself with the EBus, by way of the EBus function `BusConnect`(), so that it is recognized as a usable device during initialization.

### GetTrackingState

Fetches the HMD's latest tracking state.

**Syntax**

```
TrackingState* GetTrackingState()
```

**Returns:** The tracking state.

**Return Type:** `TrackingState*`

**Default Return:** `nullptr`

### RecenterPose

Re-centers the HMD's current pose around wherever the viewer is presently looking.

**Syntax**

```
void RecenterPose()
```

### SetTrackingLevel

Chooses the HMD's current tracking level. The supported levels are listed in struct `TrackingLevel`.

**Syntax**

```
void SetTrackingLevel(const AZ::VR::HMDTrackingLevel level)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| level | AZ::VR::HMDTrackingLevel | Which tracking level to apply to the current HMD. Valid values: `kHead` - the sensor behaves as though the player is standing. `kFloor` - the sensor behaves as though the player is seated or on the floor. |

### OutputHMDInfo

Writes the details of the HMD that is presently connected (held in the [struct HMDDeviceInfo](lua-scripting-ref-vr.md#lua-scripting-ref-vr-struct-hmddeviceinfo) object) out to the console and the log file.

**Syntax**

```
void OutputHMDInfo()
```

### GetDeviceInfo

Fetches the device info object belonging to this specific HMD.

**Syntax**

```
HMDDeviceInfo* GetDeviceInfo()
```

**Returns:** A pointer to the current HMD's [struct HMDDeviceInfo](lua-scripting-ref-vr.md#lua-scripting-ref-vr-struct-hmddeviceinfo).

**Return Type:** `HMDDeviceInfo*`

**Default Return:** `nullptr`

### IsInitialized

Reports whether the HMD has finished initializing. Initialization is complete once the HMD has fully connected to its required SDK and is ready for use.

**Syntax**

```
bool IsInitialized()
```

**Returns:** `true` if the device is initialized and usable; otherwise it returns `false`.

**Return Type:** `bool`

**Default Return:** `false`

### ControllerRequestBus

Exposes details about the controllers of an HMD device.

### GetTrackingState

Hands back a `TrackingState` object holding tracking details for a connected controller. See [struct TrackingState](lua-scripting-ref-vr.md#lua-scripting-ref-vr-struct-trackingstate) for more.

**Syntax**

```
TrackingState* GetTrackingState(ControllerIndex controllerIndex)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| controllerIndex | int | Pass 0 for the left controller; 1 for the right one. |

**Returns:** A pointer to the connected controller's `TrackingState` object.

**Return Type:** `TrackingState*`

**Default Return:** `nullptr`

### IsConnected

Reports whether the given controller is connected.

**Syntax**

```
bool IsConnected(ControllerIndex controllerIndex)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| controllerIndex | int | Pass 0 for the left controller; 1 for the right one. |

**Returns:** A Boolean reporting whether the given controller is connected.

**Return Type:** `bool`

**Default Return:** `false`

### VideoPlaybackRequestBus

Exposes the video playback services for use.

### Play

Begins or resumes a movie attached to the current entity.

**Syntax**

```
void Play()
```

### Pause

Holds a movie attached to the current entity.

**Syntax**

```
void Pause()
```

### Stop

Halts a movie attached to the current entity.

**Syntax**

```
void Stop()
```

### EnableLooping

Chooses whether the movie attached to the current entity repeats.

**Syntax**

```
void EnableLooping(bool enable)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| enable | bool | Pass true to repeat; false to play once. |

### IsPlaying

Reports whether the video is playing at the moment

**Syntax**

```
bool IsPlaying()
```

**Returns:** `true` when the video is playing right now; `false` when it is paused or halted.

**Return Type:** `bool`

**Default Return:** `false`

### SetPlaybackSpeed

Adjusts playback speed by a multiple of the present speed.

**Syntax**

```
void SetPlaybackSpeed(float speedFactor)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| speedFactor | float | The factor applied to the playback speed. As examples, pass 0.5f for half speed or 2.0f for double speed. |

### VideoPlaybackNotificationBus

This bus holds the event handlers for the video playback services.

### OnPlaybackStarted

Fires the moment the movie begins playing.

**Syntax**

```
void OnPlaybackStarted()
```

### OnPlaybackPaused

Fires the moment the movie is held.

**Syntax**

```
void OnPlaybackPaused()
```

### OnPlaybackStopped

Fires the moment the movie is halted.

**Syntax**

```
void OnPlaybackStopped()
```

### OnPlaybackFinished

Fires the moment the movie reaches its end.

**Syntax**

```
void OnPlaybackFinished()
```
