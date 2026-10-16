# Creating a Vegetation Layer: Creating a Vegetation Layer

<a id="source-creating-a-vegetation-layer"></a> <a id="source-creating-a-vegetation-layer-1"></a>

Building a vegetation layer is the foundational first step for dynamic vegetation. The walkthrough that follows relies on a straightforward workflow plus assets drawn from the Starter Game project.

**To create a vegetation layer**

1. [Create an entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) and name it.

Here the entity carries the name *BasicCoverage*.

1. [Add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) the **Vegetation Layer Spawner** component to your entity.

The **Vegetation Layer Spawner** component is the central piece that starts up the engine responsible for spawning vegetation.

1. Click **Add Required Component** and choose **Vegetation Reference Shape**.

By itself the **Vegetation Reference Shape** carries no shape. Your next move is to make a child entity, attach a **Shape** component to it, and then point the **Vegetation Reference Shape** at that.

1. Right-click **BasicCoverage**, select **Create Child Entity**, and name it **TestBox**.

1. Select **TextBox**, click **Add Component**, and select the **Box Shape** component.

1. Resize and reposition the shape until it's big enough for what you need and overlaps the ground.

1. Select **BasicCoverage** and, in the **Vegetation Reference Shape** component, click the target symbol and select the **TestBox** entity.

1. Click **Add Required Component** and choose **Vegetation Asset List**.

The **Vegetation Asset List** component is where you declare what gets planted, naming the vegetation assets to use.

1. In the **Vegetation Asset List** component, next to **Mesh Asset**, click **Browse (...)**.

1. In the **Search** bar, enter **grass** and select one of the grass assets in the results.

The outcome should be an even grassy field whose blades sit in a grid formation.
