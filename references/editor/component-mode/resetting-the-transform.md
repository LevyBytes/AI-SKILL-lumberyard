# Resetting the Transform: Resetting the Transform

<a id="source-resetting-the-transform"></a> <a id="source-resetting-the-transform-1"></a>

Resetting an entity's transform sends that entity back to where it sat before.

**To reset the transform**
+ Within the viewport, pick an entity or group of entities and press **R**.

Bear in mind that what the reset does hinges on the active manipulator mode. In translation mode, for example, the reset clears the translation on the chosen entity or entities.

Holding the **Shift**, **Alt**, or **Ctrl** keys changes the reset into different sorts of resets. Every one of these reset operations is also available from the **Edit** menu. The table below describes each option.

| Reset type | Shortcut | Description |
| --- | --- | --- |
| Reset Entity Transform | **R** | Returns the transform to parent space. |
| Reset World Transform | **Shift + R** | Returns the transform to world space, whatever the hierarchy depth. No effect in translation or scale mode. |
| Reset Local Transform | **Alt + R** | Returns the transform to local space. No effect in translation mode. |
| Reset Manipulator | **Ctrl + R** | Returns the manipulator to its default parent space; the manipulator's scale is left as it is. |

**Example**

In the example that follows, you can reset the transform while the entity transforms are still shifting and bring them back to their original transform.
Illustration: Modify entities and reset their transform in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/reset-transform.md)).
