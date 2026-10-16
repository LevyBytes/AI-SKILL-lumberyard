# Properties Table: Reflected Classes, Arrays, Grouping Properties, Attributes

<a id="source-reflected-classes"></a> <a id="source-arrays"></a> <a id="source-grouping-properties"></a> <a id="source-attributes"></a>

Any class reflected to both the `BehaviorContext` and the `EditContext` works as a property. The `EntityId` type, which points at other entities, makes a fine example.

```
-- Entity Examples
ParentEntity = { default = EntityId(), description = "The Entity that this one will follow"},
Target = EntityId()
```

Whatever editor the reflected type defaults to becomes its editor representation. For `EntityId`, for instance, that is the entity reference picker. For the majority of reflected types, it is a tree showing the type's properties.

### Arrays

A property can hold resizable arrays of any of the types above. Build a simple array by declaring the default value as a keyless table of values. The property definitions in the code below, for example, generate the properties pictured afterward.

```
local ExampleScript = {
      Properties = {
          Speed = 4,
          ExampleArray = { default = { 1, 2, 3, 4 } },
      }
}
return ExampleScript
```

Inside the Entity Inspector, the green **+** and red **X** icons let you add and drop entries on the fly. You can likewise call `EntityId()` to turn the array elements into entity references, as the following example from the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Scripts\LyShineExamples\Image\ImageFillTypes.lua` file shows.

```
local ImageFillTypes = 
{
	Properties = 
	{
		FilledImages = { default = { EntityId(), EntityId(), EntityId(), EntityId() } },
		Dropdowns = { default = { EntityId(), EntityId(), EntityId(), EntityId() } },
		RadialStartAngleSlider = { default = EntityId() },
		SpriteRadioButtonGroup = { default = EntityId() },
	},
}
...
```

### Grouping Properties

The code example below demonstrates using variables within the `Properties` table to expose named groupings of properties.

```
local Test = {
	Properties = {
		Movement = {	
			TopSpeed = 4,
			Acceleration = 2,
			TurnSpeed = 12,
			
		},
		Combat = {
			ProjectileDamage = 50,
			RateOfFire = 3,
			AmmoCapacity = 12,
		},
	}
}
return Test
```

Once rendered in the UI, both the property groupings and the properties land in alphabetical order, no matter how they sit in the code.

### Attributes

Attach attributes to a property by setting them next to the default value within a property table. The keys of these attributes ignore case. The common attributes below can be attached to any property.

**Common Attributes**

| Attribute | Description |
| --- | --- |
| Description | A string holding the tool tip text shown for the property. |
| UI | Names (overrides) the UI handler the property relies on. |

Prerequisites: [owning Properties Table context](supported-types.md).
