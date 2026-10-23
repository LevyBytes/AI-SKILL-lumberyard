# PhysX Character Controller

<a id="source-physx-character-controller"></a> <a id="source-physx-character-controller-1"></a> <a id="source-using-the-physx-character-controller-component"></a> <a id="source-physx-character-controller-properties"></a> <a id="source-maximum-slope-angle"></a> <a id="source-step-height"></a> <a id="source-contact-offset"></a> <a id="source-shape"></a>

The **PhysX Character Controller** component is what you use to give characters basic interaction with the physical world. For instance, you can keep characters from walking through walls or sinking into terrain. It also lets you govern how they handle slopes and steps and how they react to other characters.

The diagram below highlights a few of the **PhysX Character Controller** component's features. Since working from a character's foot position is usually handier, the entity position lines up with the base of the controller. For more on the contact offset, see [Contact Offset](using-the-phys-x-character-controller-component.md).

Illustration: Contact offset of a PhysX Character Controller component in the Lumberyard Editor viewport. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-character-controller.md)).

The **PhysX Character Controller** component depends on the [PhysX Characters](../phys-x-characters.md) gem, which you can [enable](../../rendering/lighting-and-shadows/lighting-arc/ebus-request-bus-interface.md) from the Project Configurator.

**Topics**
+ [Using the PhysX Character Controller Component](using-the-phys-x-character-controller-component.md)
+ [PhysX Character Controller Properties](using-the-phys-x-character-controller-component.md)
+ [Differences Between PhysX and Legacy Character Physics Components](physx-and-legacy-character-physics-differences.md)

### Using the PhysX Character Controller Component

To put the **PhysX Character Controller** component to work, [add it to an entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) that stands in for a character.

Driving the character's motion can be done through Script Canvas, the C++ API, or animation systems built on the C++ API.

### PhysX Character Controller Properties

Set up the properties for the **PhysX Character Controller** component within the **[Entity Inspector](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md)**.

Illustration: PhysX Character Controller component properties in the Entity Inspector. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-character-controller.md)).

These are the component properties on the **PhysX Character Controller**.

****

| Property | Description |
| --- | --- |
| **Collision Layer** | The collision layer given to the controller. Defaults to **Default**. |
| **Collides With** | Which collision layers the character controller registers collisions against. The choices come from whatever you set up under the collision groups portion of the PhysX configuration.  You can specify the following values: **All** or **None**.  Collision filters decide whether dynamic objects bump into the controller. A different filter set governs which objects can block the character's motion. For now those movement filters are hard-coded so that static objects always block character movement. |
| Material Library | The [PhysX material](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md) given to this character controller. The browse icon (**...**) opens the **Pick Physics Material** dialog box; the **Open in Asset Editor** icon opens the material in the **Asset Editor**; the **X** icon clears the asset. |
| Material Slot | Picks a material out of the material library. Open the drop-down list to choose one. Defaults to the first configured value.  When the material library holds nothing, this option is hidden and the fallback material values (`0.5` plus average across all parameters) apply. |
| **[Maximum Slope Angle](using-the-phys-x-character-controller-component.md)** | In degrees, the steepest slope the character controller is able to climb. |
| **[Step Height](using-the-phys-x-character-controller-component.md)** | In meters, the tallest step the character controller can step over. |
| **Minimum Movement Distance** | The meter threshold under which the controller won't bother moving. Helps prevent jittering. |
| **Collider Tag** | A tag string that names the collider tied to the character controller. |
| **Slope Behavior** | How the controller acts on surfaces steeper than the maximum slope.  You can specify the following values: **Prevent Climbing** or **Force Sliding**. Defaults to **Prevent Climbing**. |
| [Contact Offset](using-the-phys-x-character-controller-component.md) | Extra meters past the controller that get watched for upcoming contact. Helps resolve contact more smoothly. |
| Scale | Sizes the PhysX collider against the dimensions you gave the controller. Going just under `1` is the suggested choice.  Defaults to `0.8`. |
| [Shape](using-the-phys-x-character-controller-component.md#source-shape) | The character controller's shape.You can specify the following values: **Box** or **Capsule**. Defaults to Capsule. |
| Height (Capsule Only) | In meters, how tall the capsule is. |
| Radius (Capsule Only) | In meters, the capsule's radius. |
| Dimensions (Box Only) | In meters, the box's x, y, and z dimensions. |

### Maximum Slope Angle

The maximum slope angle marks the steepest incline the character controller is able to climb. A character can't head in directions steeper than this slope. Should the character end up standing on a slope past the maximum slope angle, what it does next is governed by the slope behavior setting. The **Entity Inspector** accepts values from `0` to `89` degrees.

### Step Height

How tall a step the controller can climb is tied to the maximum slope angle.

**Example**
Capsule controllers may manage steps a touch taller than the step height, because their rounded bottom can slip upward over the steps. See the image below:

Illustration: Step height determines the height of steps that the controller can climb. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-character-controller.md)).

### Contact Offset

The contact offset is the padding distance held between the collider shape and the surface it touches. That offset gives the simulation room to resolve collisions more smoothly.

**Note**
The foot position calculation takes the contact offset into account.

**Example**
Within the editor debug draw for the **PhysX Character Controller** component, the contact offset shows up as the wireframe wrapping the solid collider shape, as in the image below.

Illustration: Wireframe showing the contact offset for a PhysX Character Controller in the Lumberyard Editor viewport. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-character-controller.md)).

### Shape

The character controller collider supports these shapes:
+ Capsule
+ Box

Pick the shape you want with the **Shape** property in the **Entity Inspector**. Once you do, the matching dimensions appear so you can edit them. Those dimension settings line up with the capsule and box options of the **[PhysX Collider](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)** component.
