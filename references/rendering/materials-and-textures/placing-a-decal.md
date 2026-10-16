# Placing a Decal: Placing a Decal

<a id="source-placing-a-decal"></a> <a id="source-placing-a-decal-1"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Follow the steps below to drop a decal into your level.

**Note**
A decal applied to an object a player can move will not travel along with that object.

**To place a decal**

1. In Lumberyard Editor, click the top **Follow Terrain** button.

1. Within the Rollup Bar, click **Objects, Misc, Decal**.

1. Drag the detail into the level, then click to set it down.

1. Through the **Edit** menu, move, rotate, or scale the decal however you need.

1. For manual placement, tick the **Reorientate** check box and position the decal using the mouse shortcuts below. This can speed up placement enormously.

1. `Ctrl+Click `: Move the decals to the desired position

1. `Alt+Click `: Scales the decal along the X, Y axes

1. `Ctrl+Alt+Click `: Rotates the decal around the z-axis

**To place a decal on vegetation**

1. Switch on deferred projection so the decal hugs the vegetation's contours:

1. In Lumberyard Editor, in the **Rollup Bar**, under **Objects**, click **Misc**, **Decal**.

1. Under **Decal Params**, tick the **Deferred** check box. For details on projection types, see [Decal Projection Types](decal-projection-types.md).

1. Turn on the `r_deferredDecalsOnDynamicObjects` console variable so the decal shows on the vegetation:

1. In Lumberyard Editor, click the **X** icon in the **Console** section.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-decal-placing.md)

1. Within the **Console Variables** window, search for `r_deferredDecalsOnDynamicObjects`

1. Give the value any positive number, such as 1.

1. Close the **Console Variables** window to keep the new value.

1. Follow the placement instructions above for the decal.
