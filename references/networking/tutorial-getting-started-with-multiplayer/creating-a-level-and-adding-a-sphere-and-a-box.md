# Tutorial

<a id="source-step-1-creating-a-level-and-adding-a-sphere-and-a-box"></a> <a id="source-step-2-binding-sphere-transform-components-to-the-network"></a>

To begin, you'll create a level and set up a simple sphere and box so you have something to exercise Lumberyard's networking features against.

**To create a level, sphere, and box**

1. In the Lumberyard Project Configurator, pick a project with the Multiplayer gem turned on, then click **Set as default**.

1. Launch Lumberyard Editor, make a level, and give it a name.

1. Right-click in the Lumberyard Editor viewport and choose **Create entity**.

1. Keep the entity selected and click **Tools**, **Entity Inspector**. From the **Entity Inspector**, give the entity the name **CameraEntity**.

1. Click **Add Component**.

1. Pick the **Camera** component so it attaches to the entity.

1. Right-click in the Lumberyard Editor viewport and choose **Create entity**.

1. Keep the entity selected and use the **Entity Inspector** to name it **SphereEntity**.

1. From the **Entity Inspector**, click **Add Component**, **Rendering**, **Mesh**, which attaches a **Mesh** component to the **SphereEntity**.

1. Within the **Mesh** component, click the (**…**) icon beside **Mesh asset**.

1. In the **Pick Static Mesh** window, open **Engine**, **Objects**, **default**, and pick **`primitive_sphere.cgf`**.

1. Click **OK**.

1. Right-click in the viewport and choose **Create entity**.

1. Keep the entity selected and use the **Entity Inspector** to name it **BoxEntity**.

1. From the **Entity Inspector**, click **Add Component**, **Rendering**, **Mesh** so a **Mesh** component attaches to the **BoxEntity**.

1. Within the **Mesh** component, click the (**…**) icon beside **Mesh asset**.

1. In the **Pick Static Mesh** window, under **Engine**, **Objects**, **default**, choose **`primitive_cube.cgf`**.

1. Click **OK**.

1. Back in the viewport, select the **SphereEntity**. From the **Entity Inspector**, click **Add Component**, **Physics**, **Rigid Body Physics**.

1. Select the **BoxEntity**. From the **Entity Inspector**, click **Add Component**, **Physics**, **Rigid Body Physics**.

1. Select the **SphereEntity**. From the **Entity Inspector**, click **Add Component**, **Physics**, **Mesh Collider**.

1. Select the **BoxEntity**. From the **Entity Inspector**, click **Add Component**, **Physics**, **Mesh Collider**.

1. In the viewport, lift the sphere and box entities up above the plane so they have space to drop.

**To move the sphere and box entities above the plane**

1. In the viewport, select the entity.

1. On the **EditMode** toolbar, choose the **Move** icon.

1. On the **EditMode** toolbar, choose the **Constrain to Z Axis** icon.

1. Drag the item straight up in the viewport.

1. Within the **Entity Inspector**, in the **Rigid Body Physics** component, confirm that **At rest initially** is cleared. With it cleared, the sphere and box start simulating once the level loads.

You've now got two simple component entities with rigid body physics sitting in the level you built.

### Step 2: Binding Sphere Transform Components to the Network

With the starting level holding the sphere and the box in place, your next move is to bind the sphere's **Transform** component to the network. That lets the sphere's changes replicate over the network out to clients.

**To bind the sphere's transform to the network**

1. Select the sphere entity.

1. From the **Entity Inspector**, click **Add Component**, **Networking**, **Network Binding**. Putting the **NetBinding** component on the entity lets the host replicate the sphere's **Transform** component to every client.

1. With the sphere entity still selected, confirm in the **Transform** component that the **Network Sync**, **Sync to replicas** property is turned on.

You've now produced a server-authoritative sphere entity whose changes replicate across the network. The box, though, was never bound to the network, so any changes to it stay unreplicated.


Prerequisites: [owning Tutorial: Getting Started with Multiplayer context](prerequisites.md).
