# CryEntity Removal Gem: CryEntity Removal Gem

<a id="source-cryentity-removal-gem"></a> <a id="source-cryentity-removal-gem-1"></a>

The CryEntity Removal gem lets you switch off every legacy feature inside Lumberyard Editor. Such features carry a *legacy* label in the editor and are slated for eventual removal. The set includes:
+ [Database View](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-database-view.md) (Legacy)
+ [Object Selector] (Legacy)
+ [Layer Editor] (Legacy)
+ Rollup Bar(Legacy)
+ Asset Browser (Legacy)

With the gem on, Lumberyard Editor surfaces only the features and tools tied to the new component entity system. For more, see [Working with component entities](working-with-component-entities.md).

The gem ships off by default. For details on turning gems on, see [Add modular features and assets with Gems](../gems/add-modular-features-and-assets-with-gems.md).

![The CryEntity Removal gem disables all legacy features and tools in Lumberyard Editor.]

**Note**
Turning the gem on and opening Lumberyard Editor prompts you to migrate your legacy entities (CryEntities) over to the new component entity system. Once an entity has been converted, there's no path back to a legacy entity. For details on converting, see [Converting Entities with the Legacy Converter](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-data-converter.md).
To bring the legacy features back, head to the Project Configurator and switch off the CryEntity Removal gem; reloading Lumberyard Editor restores them.
Projects made with Lumberyard 1.12 or later have the CryEntity Removal gem on by default. Switch it off if you want the legacy features.
