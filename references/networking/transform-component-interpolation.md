# Transform Component Interpolation: Transform Component Interpolation, Network Optimization of the Transform Component

<a id="source-transform-component-interpolation"></a> <a id="source-transform-component-interpolation-1"></a> <a id="source-network-optimization-of-the-transform-component"></a>

When it's synchronized over the network, the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component can locally interpolate its position and rotation values.

Interpolating transform values lets you smooth out how your entities move and turn when a server application is driving them. Lumberyard handles networking with replicas, which are either primary or proxy replicas. A primary replica is usually a server application controller that sets values directly. A proxy replica, generally living on a client application, takes regular updates from the primary replicas. Because network conditions shift, those updates can arrive late or at uneven intervals. In such cases interpolation lets your clients smooth the motion of entities controlled across the network, easing transform values toward the most recent values received until they line up.

Within Lumberyard Editor, the Entity Inspector is where you adjust these settings, found in the Transform component's **Network Sync** section.

To synchronize your entity across the network, the entity needs the Network Binding component and you have to switch on **Sync to replicas**. Without the network binding component, the interpolation mode settings do nothing.

Position interpolation and rotation interpolation can be handled independently.

**Position interpolation** means smoothing position across network updates and interruptions. It comes in handy when your objects shift location and you spot visual jitter or abrupt orientation changes caused by network conditions.

**Rotation interpolation** means smoothing rotation across network updates and interruptions. It comes in handy when your objects turn and you spot visual jitter or abrupt orientation changes caused by network conditions.

For either setting you have two choices: no interpolation whatsoever, which is the default, or linear interpolation. So if an object never moves and thus has no position to smooth over time, you can leave **Position interpolation** mode on **None**. If an object rotates and you spot visual jitter or abrupt position changes under poor network conditions, set **Rotation Interpolation** to **Linear**. That choice can yield smoother rotation change over time.

**Note**
The Transform component does not support scale interpolation.

### Network Optimization of the Transform Component

Network bandwidth is something the Transform component is tuned for. When your entity is synchronized over the network but only its position changes, just the new position values travel across the network. That sidesteps the network cost of shipping the whole transform. Rotation or scale of the transform behave the same way. It all happens automatically — no settings to change to take advantage of it.

To learn about supplying your own interpolation logic for the Transform component, see [Providing Your Own Interpolation Logic for the Transform Component](custom-transform-interpolation/overview.md).
