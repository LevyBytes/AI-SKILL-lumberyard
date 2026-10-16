# Sky Cloud: Creating a Loop Box, Setting Fade Distance, Changing the Cloud Display

<a id="source-creating-a-loop-box"></a> <a id="source-setting-fade-distance"></a> <a id="source-changing-the-cloud-display"></a>

Adding a **Sky Cloud** component to an entity also brings along a **Box Shape** component that serves as the loop box. That loop box marks the limits within which the cloud can travel. As soon as the cloud hits one side of the loop box, it snaps to the opposite side so its motion keeps looping.

**To set up the loop box**

1. From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, edit the **[Box Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md#adding-loop-box)** component. Set its **Dimensions** values to the loop box size you want.

As an example, **X** = **500.00** m, **Y** = **500.00** m, **Z** = **200.00** m.
Illustration: Modify the Box Shape component's Dimension property to specify the size of the cloud's loop box ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

1. To watch the cloud move inside the loop box, enable **AutoMove** in the **Sky Cloud** component properties.
Illustration: In the Sky Cloud component's properties, under Movement, select AutoMove to enable cloud movement. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

### Setting Fade Distance

**Fade Distance** sets where the cloud starts fading as it nears the loop box edge. That keeps the cloud from popping in and out at the box's edges.

Smaller values make the cloud fade only right at the loop box edge. Larger values start the fade nearer the loop box center.

**Example**
The images below show two clouds.
Cloud (1) sits near the loop box edge yet still looks solid thanks to a small fade value. Cloud (2) sits just as close to the edge but looks faded because of a larger fade value.

Illustration: Example Setting Fade Distance parameter for the Sky Cloud component to make clouds fade as they closer to the loop box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

**To set the fade distance**

1.  From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, within the **Sky Cloud** component properties, move the **FadeDistance** slider or type a value into the **FadeDistance** box.
**Note**
This value, in meters, shouldn't go beyond half the loop box's length along the axis the cloud is traveling.

### Changing the Cloud Display

The **Display** parameters on the **Sky Cloud** component alter how the cloud appears in the viewport. Use them to visualize different aspects of the cloud.

Illustration: The Sky Cloud component's available Display parameters include Display Spheres, Display Volumes, and Display Bounds. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

With **Display Spheres** selected, the viewport draws a sphere for each cloud particle.

**To display the cloud as spheres**

1. From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, within the **Sky Cloud** component properties, select **Display Spheres**.
**Example**
Illustration: Example Sky Cloud component with the Display Spheres parameter which displays a sphere for each cloud particle. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

With **Display Volumes** selected, the viewport draws the boxes that form each part of the cloud volume. For more information, see [Setting Up Cloud Generation Areas](setting-up-cloud-generation-areas.md).

**To display the cloud as volumes**

1. From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, within the **Sky Cloud** component properties, select **Display Volumes**.
**Example**
Illustration: Example Sky Cloud component with the Display Volumes which displays the box for each volume that is part of the cloud. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

With **Display Bounds** selected, the viewport draws a box covering every area of the cloud.

**To display the cloud's bounds**

1. From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, within the **Sky Cloud** component properties, select **Display Bounds**.
**Example**
Illustration: Example Sky Cloud component with the Display Bounds which displays a box that contains all areas of the cloud. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).


Prerequisites: [owning Sky Cloud context](creating-a-cloud-with-the-sky-cloud-component.md).
