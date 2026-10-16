# Creating the River Entity: Creating the River Entity

<a id="source-creating-the-river-entity"></a> <a id="source-creating-the-river-entity-1"></a>

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

With the riverbed ready, the next move is to create and position the River entity.

As you go through this, you might see stretches of the river vanishing into the terrain. The **Align Height Map** step fixes that, stretching the terrain height to follow the river's path based on its shape and the **BorderWidth** parameter. For details on **BorderWidth** and the settings around it, see [River Entity].

**To create and place the River entity**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **River**.

1. Beginning at the head of the riverbed in your level, click out a chain of points that lay down the river's path.

1. Once you're finished, double-click at the riverbed's end.

1. Within the **Rollup Bar**, beneath **River Parameters**, choose **Align Height Map** to bring the terrain height in line with the river's path.
