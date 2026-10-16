# Expanding Vegetation Coverage: Expanding Vegetation Coverage

<a id="source-expanding-vegetation-coverage"></a> <a id="source-expanding-vegetation-coverage-1"></a>

Once a vegetation patch exists, you can grow it until the vegetation spans the whole level.

**To expand vegetation coverage**

1. Create an entity and name it *WorldBox*.

1. Click **Add Component** and select the Box Shape component.

1. In the **Box Shape** component, set x-, y-, and z-axis values that fit your level. As an example, a level built with a 512 x 512 texture dimension would take comparable figures such as `512.0`, `512.0`, and `64.0`.

1. Select the **BasicCoverage** entity.

1. On the **Vegetation Reference Shape** component, for **Shape Entity Id**, select the **WorldBox** entity.
**Example**

Vegetation now covers the whole level, appearing dynamically as you travel across it.
