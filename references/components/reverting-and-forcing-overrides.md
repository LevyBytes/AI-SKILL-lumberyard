# Reverting and Forcing Overrides: Reverting and Forcing Overrides, Forcing a Property Override

<a id="source-reverting-and-forcing-overrides"></a> <a id="source-reverting-and-forcing-overrides-1"></a> <a id="source-forcing-a-property-override"></a>

Altering any part of a slice instance — adding a component, removing one, or changing a component property — produces an override. Property overrides stand out in the **Entity Inspector** as bold orange text. Reverting an override clears it so the property goes back to inheriting from the source slice.

**To revert property overrides**

1. In the **Entity Inspector**, right-click the property, component, or entity you changed.

1. Choose **Revert overrides**, then pick one of these:
   + **Property** – Reverts the change to the property you picked.
   + **Component** – Reverts every change to the component you picked.
   + **Entity** – Reverts every change to the entity you picked, including added or removed components and changed properties.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-override.md)

### 

**Note**
In the **Entity Inspector**, reverting a parent entity's overrides leaves its children's overrides intact. Only the changes you made directly to the parent entity are affected.
If you instead revert the parent entity's overrides in the **Entity Outliner**, that also reverts its children's overrides.

### 

### Forcing a Property Override

Properties you haven't modified pick up changes from the source slice. To keep a property from inheriting those changes, force an override on it.

**To force a property override**

1. In the **Entity Inspector**, right-click a component property you haven't changed.

1. Choose **Force property override**.
Illustration: Override changes for a property on a component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-override.md)).

The property override turns orange to show it no longer picks up changes from the slice.
