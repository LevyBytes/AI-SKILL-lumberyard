# Creating Wind Areas: Creating Wind Areas

<a id="source-creating-wind-areas"></a> <a id="source-creating-wind-areas-1"></a>

****

| --- |
| This topic references tools and features that are legacy. If you want legacy tools available in Lumberyard Editor, switch off the CryEntity Removal gem through the Project Configurator or the command line. To read more about legacy features, consult the Lumberyard Legacy Reference. |

A wind area marks out a region in which objects feel wind. With no direction assigned, wind spreads in every direction outward from the area's center.

**To create a wind area**

1. In the **Rollup Bar**, under **Objects**, click **Entity**.

1. Under **Browser**, expand **Physics** and double-click **WindArea**.

1. Drag the entity into your level to drop it. A bounding box with direction areas appears.

1. Under **Entity Properties**, set values for these parameters:
   + **Active** – Switches wind inside the area on or off.
   + **AirDensity** – When above 0, slows down objects traveling through the air.
   + **AirResistance** – When above 0, gives lightweight objects buoyancy.
   + **Ellipsoidal** – Applies an ellipsoidal falloff to air speed.
   + **FalloffInner** – Marks the distance at which distance-based air speed starts dropping off.
   + **Speed** – Sets the wind speed.
   + **Dir** – Sets the wind direction.
   + **Size** – Sets the size of the wind area.
