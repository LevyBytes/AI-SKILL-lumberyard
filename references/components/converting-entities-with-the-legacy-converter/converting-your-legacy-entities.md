# Converting Entities With The Legacy Converter

<a id="source-converting-entities-with-the-legacy-converter"></a> <a id="source-converting-entities-with-the-legacy-converter-1"></a> <a id="source-converting-your-legacy-entities"></a> <a id="source-list-of-legacy-entity-conversions"></a> <a id="source-area-box-entity"></a> <a id="source-area-sphere-entity"></a>

This feature ships as a preview release and may still change.

The Legacy Converter takes your legacy entities (CryEntities) and rebuilds them as new component entities. Lumberyard Editor is on track to drop legacy features down the road. Running the Legacy Converter sweeps every legacy entity in the level at once; there's no way to pick which ones to convert or leave alone. And once an entity has been converted, there's no path back to a legacy entity.

**Topics**
+ Converting Your Legacy Entities
+ List of Legacy Entity Conversions

### Converting Your Legacy Entities

Whenever a level holds legacy entities, Lumberyard Editor spots them and asks you to convert.

**To convert your legacy entities**

1. To bring up the Legacy Converter, do any one of these:
   + With the CryEntity Removal gem turned on, loading a level that holds legacy entities opens the Legacy Converter automatically.
   + From Lumberyard Editor, choose **File**, **Upgrade Legacy Entities**.
**Note**
Turning on the CryEntity Removal gem shuts off every legacy feature in Lumberyard Editor. See the CryEntity Removal Gem for more.

1. A dialog box tells you how many legacy entities the level holds. Choose **Convert Entities**.

A progress bar comes up tracking how many entities the Legacy Converter is working through. Expect the conversion to run for several seconds.

1. When the run finishes, the dialog box reports how many entities converted and how many didn't. Check the **Status** and **Message** columns for the details. Choose **OK**.
**Note**
Should the Legacy Converter fail on an entity, a **Conversion Error** dialog box pops up listing how many entities went unconverted. With the CryEntity Removal gem turned on, those unconverted entities stay in the level but can't be edited. Choose **View Log** for more, or choose **Export Log** to write the conversion log out as a `.csv` file.

### List of Legacy Entity Conversions

Each legacy entity is remapped by the Legacy Converter to its matching component entity. For the full roster of legacy entities, see the Entity Reference in the *Amazon Lumberyard Legacy Reference*.

A converted entity holds the same spot in the viewport as before. See Using the Viewport for more.

**Note**
A few legacy entities can't be converted yet.

The tables that follow show what each one converts into.

**Contents**
+ Area Box Entity
+ Area Sphere Entity
+ Brush, Geom, and Simple Entities
+ Camera Entity
+ Camera Target Entity
+ Comment Entity
+ Environment Probe Entity
+ Decal Entity
+ Designer Objects
+ Groups and Layers
+ Light Entity
+ Light Entity with Lens Flare
+ Particle Effect Entity
+ Proximity Trigger Entity
+ Tag Point Entity

### Area Box Entity

An area box entity becomes a component entity carrying a **Box Shape** component.

| Settings in Area Box Entity | Converted Settings in Box Shape Component |
| --- | --- |
| Width | Dimensions : x |
| Length | Dimensions : y |
| Height | Dimensions : z |

### Area Sphere Entity

An area sphere entity becomes a component entity carrying a **Sphere Shape** component.

| Settings in Area Sphere Entity | Converted Settings in Sphere Shape Component |
| --- | --- |
| Radius | Radius |
