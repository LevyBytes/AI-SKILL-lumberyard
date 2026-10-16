# Sky Cloud: Setting Up Cloud Generation Areas

<a id="source-setting-up-cloud-generation-areas"></a>

Cloud generation areas let you shape your cloud however you like. To mark out these areas, attach **Box Shape** components to child entities beneath the main parent entity.

Illustration: Create child entities and add Box Shape components to define the size and shape of the cloud. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

**To define cloud generation areas**

1. [Create an entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) and give it a descriptive name, for example **CloudGenerator**.

This becomes the parent entity for your cloud generation areas.

1. Attach the **Sky Cloud** and **Box Shape** components to the entity.

1. In the **Entity Inspector**, for the **Sky Cloud** component, clear the **Fill by Loopbox** check box.

Clearing it makes the clouds render within the child entities instead of inside the current entity's box shape.
Illustration: Clear the Fill By Loopbox option. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

1. Create one more entity with a descriptive name, for example **CloudVolume1**, and then attach the **Box Shape** component.

1. Adjust the dimensions and position of that **Box Shape** component to fit a cloud you want to build.

1. Run through the previous two steps again, adding more entities until your clouds are laid out the way you want.
Illustration: Position the box shapes to form the cloud's shape and volume ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

1. To parent every entity to the **CloudGenerator** entity, select them all and drag them onto the parent entity.
Illustration: Parent the CloudVolume entities by selecting and dragging them to the CloudGenerator entity. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

1. Select the parent entity, and in the **Entity Inspector**, for the **Sky Cloud** component, click **Generate**.
Illustration: Click Generate to create the clouds. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).


Prerequisites: [owning Sky Cloud context](creating-a-cloud-with-the-sky-cloud-component.md).
