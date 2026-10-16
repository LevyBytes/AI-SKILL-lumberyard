# Decal Projection Types

<a id="source-decal-projection-types"></a> <a id="source-decal-projection-types-1"></a> <a id="source-planar-projection"></a> <a id="source-deferred-projection"></a> <a id="source-projectonterrain-projection"></a> <a id="source-projectonstaticobjects-projection"></a> <a id="source-projectonterrainandstaticobjects-projection"></a>

Several projection types exist for decals. Switch type by selecting the decal and altering its **ProjectionType** value.

### Planar Projection

Of all the types, planar projection costs the least in performance. The decal shows at the same spot as the object's center. Reserve planar projection for flat surfaces, or the decal can look like it's floating.

### Deferred Projection

Deferred projection is an easy way to make decals follow object contours; it resembles planar projection but runs slower. For that reason, prefer planar projection whenever you can.

You switch deferred projection on by ticking the **Decal Params, Deferred** check box.

### ProjectOnTerrain Projection

Here the decal projects straight onto the terrain, skipping any objects that would otherwise catch the projection.

### ProjectOnStaticObjects Projection

The decal projects onto an object's geometry along the direction opposite the blue z-axis. This runs automatically as a deferred pass.

### ProjectOnTerrainAndStaticObjects Projection

Blending ProjectOnStaticObjects with ProjectOnTerrain, this type shows the decal on the terrain and on objects alike. It too runs automatically as a deferred pass.
