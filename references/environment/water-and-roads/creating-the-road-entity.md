# Creating the Road Entity: Creating the Road Entity

<a id="source-creating-the-road-entity"></a> <a id="source-creating-the-road-entity-1"></a>

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Roads can be built and positioned with the Road entity, as follows.

While doing this, you might notice portions of the road sinking into the terrain. The **Align Height Map** step corrects this by stretching the terrain height to follow the road's path according to its shape and the **BorderWidth** parameter. For details on **BorderWidth** and the related settings, see [Road Entity].

**To create and place the Road entity**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **Road**.

1. Starting where the road begins in your level, click out a series of points that trace the road's path.

1. Once you're finished, double-click at the spot where the road should end.

1. Within the **Rollup Bar**, beneath **Road Parameters**, choose **Align Height Map** to bring the terrain height in line with the road's path.
