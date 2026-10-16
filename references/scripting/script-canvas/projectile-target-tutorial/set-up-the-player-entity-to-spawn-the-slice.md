# Script Canvas Tutorial

<a id="source-step-4-set-up-the-player-entity-to-spawn-the-slice"></a> <a id="source-step-5-set-up-the-input-binding-for-the-projectile"></a>

With the slice created, configure your **Player** entity so it spawns that slice.

**To set up the player entity to spawn the slice**

1. In Lumberyard Editor's **Entity Outliner**, right-click the **Player** entity and choose **Create child entity**.

1. Give the child entity a name such as *spawner*.

1. On the **Transform** component, set the **Translate Y** property to **1.0**. That places the spawn point one meter ahead of the parent entity.

1. With the child entity selected, click **Add Component** in the **Entity Inspector** and pick the **[Spawner](../../../components/spawner/component-properties.md)** component.

1. On the **Spawner** component, beside **Dynamic slice**, click the browse (**...**) icon, choose the `projectile.slice` file, and click **OK**.

1. Confirm the **spawner** entity matches what's shown below.

### Step 5: Set Up the Input Binding for the Projectile

Now that the **Spawner** component is on, set up the input binding so pressing the **Spacebar** fires the projectile.

**To set up the projectile input binding**

1. In Lumberyard Editor's **Entity Outliner**, select the **Player** entity.

1. In the **Entity Inspector**, under **Input**, click the **Input Bindings Editor** icon.

1. Inside the **Edit Asset** window, do the following:

1. Beside **Input Event Groups**, click **+** to create a new input event group.

1. Open the input event group and set **Event Name** to **shoot**.

1. Beside **Event Generators**, click **+** to add an event generator.

1. In the **Class to create** dialog box, click **OK** to add an input class.

1. Open **shoot**, **Event Generators**, **gamepad_button_a**. For **Input Device Type**, pick **keyboard**.

1. For **Input Name**, pick **keyboard_key_edit_space**.

1. Confirm your settings match what's shown below.

1. In the **Edit Asset** window, choose **File**, **Save**.


Prerequisites: [owning section or bus context](prerequisites.md).
