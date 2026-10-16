# Create global or localized wind forces with PhysX: Create global or localized wind forces with PhysX

<a id="source-create-global-or-localized-wind-forces-with-physx"></a> <a id="source-create-global-or-localized-wind-forces-with-physx-1"></a>

The **PhysX Force Region** component lets you produce wind forces that are either global or confined to a collider volume. These wind forces push on PhysX entities, such as **Cloth**, that can respond to wind.

1. Make an entity to serve as the wind provider.

1. Attach a **Tag** component to that entity. The **Tag** component is what marks the wind force as global or as localized to a collider volume.

1. Decide whether the wind provider should be global or localized. To find the value to use for the tag component, open the **File** menu and choose **PhysX Configuration**. Near the bottom of the **Global Configuration** tab is a section called **Wind Configuration**.

The **Wind Configuration** section carries a **Global wind tag** property and a **Local wind tag** property. Keep the defaults or change them however you like. The PhysX wind system uses these tags to spot entities that supply wind data.

For this example, use the **Global wind tag** property value. Within the entity's **Tag** component, add a tag element and set its value to **global_wind**.
**Note**
If you go with the **Local wind tag**, only entities sitting inside the volume of the **PhysX Collider** you build in the next step are affected by the wind.

1. Add a **PhysX Collider** component. With the **Local wind tag**, this collider sets the volume of the wind force. With the **Global wind tag**, the collider's size and position are irrelevant since the wind is global, though the collider still gives a handy visualization of the global wind force.

1. Set the **Shape** property of the **PhysX Collider** component to **Box**.

1. Scale and place the **PhysX Collider** component. Use the move tool to position the entity in the level, then set the **Box Dimensions** property on the **PhysX Collider** component as you wish.

1. Attach a **PhysX Force Region** component to the entity. The **PhysX Force Region** component is what generates the wind force.

1. On the **PhysX Force Region** component, enter **10.0** in the **Y** field of the **Direction** property to aim the wind force.

1. On the **PhysX Force Region** component, enter **50.0** in the **Magnitude** property to give the wind force its magnitude.

In **Perspective**, the PhysX collider box shows cones and vectors that indicate the direction of the wind force.

1. To try out the wind provider, add an entity that has a **Cloth** mesh. A sample slice asset is available to drag into **Perspective** from the **Asset Browser**. In **Asset Browser**, browse to `Gems\NvCloth\Assets\slices`. Find `cloth_locked_corners_two.slice` and drag it into **Perspective**.

1. With the **Move** tool, position the cloth entity. When using the **Local wind tag**, the cloth asset has to be placed within the **PhysX Collider** volume.

1. Press **Control + G** to run the wind simulation.
